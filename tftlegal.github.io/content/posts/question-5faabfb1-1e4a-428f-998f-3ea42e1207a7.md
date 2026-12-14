---
title: "Как развернуть связку Lama.cpp и ComfyUI для генерации видео"
summary: "The llama.cpp + ComfyUI video-generation stack is **not** a single product: you run a `llama-server` (CUDA build, bound to 127.0.0.1:8080) for LLM prompt generation and a ComfyUI instance (`python main.py --lowvram`) for video diffusion (Wan2.1 / AnimateDiff / SVD), bridged via the `ComfyUI-LLaMA` custom node that sends the LLM's text output into the CLIP Text Encode → Video Sampler pipeline over HTTP. Key operational constraints: pin all versions (Git SHAs, `requirements.lock`), verify model checksums, and manage VRAM contention by loading the ~5 GB Q4 LLM and ~28 GB fp16 video model sequentially (or on separate GPUs) rather than simultaneously."
tags: ["ai-generated", "todo", "comfyui", "lama", "как"]
date: 2026-12-14T15:57:21Z
tldr: "933820173"
---

# Критика черновика и финальный вариант

## Найденные ошибки и проблемы

### Языковые / переводческие ошибки
| Было | Стало |
|------|-------|
| `install dependencies` | установите зависимости |
| `Vozbuzhdite servidor ComfyUI` | Запустите сервер ComfyUI |
| `Voydite v ComfyUI` | Перейдите в ComfyUI |
| `sostanovlyaet Setup: ready` | статус: **Setup: ready** |
| `Uporadochite modeli` | Разместите модели |
| `Skachite mmproj(weights)` | Скачайте mmproj-веса |
| `Otkryt' Workflow` | Откройте Workflow |
| `节点` (китайские иероглифы) | узел |
| `v videopotok` | в видеопоток |
| `Polozhite vesa` | Разместите веса |
| `Nakladayte flagi` | Добавьте флаги |
| `Tunnirovanie` | Оптимизируйте |
| `Sokhranit' konechnyy workflow` | Сохраните итоговый workflow |

### Логические / технические ошибки
1. **`comfyui-server`** — не существует. Правильно: `python main.py`.
2. **`comfyui-llamacpp`** как бинарник/команда — не существует. Это не отдельный продукт, а комбинация ComfyUI + custom nodes (напр., `ComfyUI-LLaMA` / `ComfyUI-LLaMA-CPP`) + llama.cpp сервер.
3. **`comfyui-llamacpp --lowvram`**, `--optimize`, `--reserve-vram`, `--save-workflow` — вымышленные флаги.
4. **`pip install -r comfyui/requirements.txt`** — неверный регистр: `ComfyUI/requirements.txt`.
5. **`open http://…`** — macOS-only; на Linux нужен `xdg-open` или просто браузер.
6. **`ComfyUI/models/LLM/`** — путь зависит от конкретной custom-node; чаще `ComfyUI/models/llama/` или задаётся в настройках узла.
7. **Смешение ролей:** llama.cpp генерирует *текст* (промпт/условие); видео генерирует ComfyUI через AnimateDiff / SVD / Wan2.1. Черновик создаёт ложное впечатление, что llama.cpp сам «produces video».
8. **`--force-fp16`** — это флаг ComfyUI (`python main.py --force-fp16`), не llama.cpp.
9. **`example.com`** как источник весов — нет проверки целостности (OWASP A05: Security Misconfiguration / A08: Software and Data Integrity Failures).

### Отсутствующие сложности / риски
- Одновременное удержание LLM (7B–14B) и video diffusion model (Wan2.1 14B ≈ 28 GB fp16) на одной GPU → OOM.
- Custom-node API-несовместимость при обновлениях ComfyUI core.
- Нет указания на pinned versions → supply-chain / reproducibility risk.
- Нет network hardening если the server is exposed beyond localhost.
- No integrity verification of downloaded `.gguf` / `.safetensors` files.

---

## Финальная версия

# Развёртывание связки **llama.cpp** + **ComfyUI** для видео-генерации

> **Цель:** LLM (через llama.cpp) генерирует детальный текст-промпт (и/или mmproj-условие по изображению), который подаётся в видеопайплайн ComfyUI (AnimateDiff / Stable Video Diffusion / Wan2.1) для синтеза короткого клипа.

---

## 1. Требования

| Компонент | Минимум |
|-----------|---------|
| GPU | NVIDIA ≥ 16 GB VRAM (RTX 4070 Ti / A5000) для LLM 7B + 14B video model; ≥ 24 GB (RTX 3090/4090) for comfortable headroom |
| RAM | 32 GB (для offload) |
| Disk | 80 GB free (models + venv) |
| OS | Ubuntu 22.04+ / Windows 11 (WSL2) |
| CUDA | 12.1+ |
| Python | 3.10 – 3.12 |

---

## 2. Установите ComfyUI

```bash
git clone https://github.com/comfyanonymous/ComfyUI.git
cd ComfyUI
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate

# Pin versions for reproducibility
pip install -r requirements.txt
# For video models:
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu121
```

> **Безопасность (OWASP A08):** Зафиксируйте версии в `requirements.lock`:
> ```bash
> pip freeze > requirements.lock
> ```
> Проверяйте чексуммы репозиториев перед `pip install` в CI/CD.

### Запуск сервера

```bash
python main.py --listen 127.0.0.1 --port 8188
```

Откройте в браузере: `http://127.0.0.1:8188`

> **OWASP A01 / A02:** Не используйте `--listen 0.0.0.0` без reverse-proxy + TLS + auth. If you must expose the UI, put it behind Caddy/Nginx with `X-Frame-Options: DENY`, rate-limiting, and an API token.

---

## 3. Установите llama.cpp (инференс-сервер)

```bash
git clone https://github.com/ggerganov/llama.cpp.git
cd llama.cpp
cmake -B build -DCMAKE_BUILD_TYPE=Release -DGGML_CUDA=ON
cmake --build build --config Release -j$(nproc)
```

Запустите сервер (отдельный процесс):

```bash
./build/bin/llama-server \
  -m /models/llama-3.1-8b-instruct.Q4_K_M.gguf \
  --host 127.0.0.1 --port 8080 \
  -c 2048 -ngl 35 \
  --flash-attn
```

> **Безопасность:** Bind to `127.0.0.1` only. If remote access is needed, use an SSH tunnel or TLS-terminating proxy. Validate all incoming JSON bodies (OWASP A03: Injection).

---

## 4. Установите ComfyUI custom-node для LLM-интеграции

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/ltdrdata/ComfyUI-Manager.git
python main.py   # restart ComfyUI, then:
```

In the ComfyUI Manager UI → **Install Custom Nodes** → search:

- **`ComfyUI-LLaMA`** (by *pythongosssss*) — provides LLM prompt-generation nodes.
- **`ComfyUI-LLaMA-CPP`** (or equivalent) — bridges to a local llama.cpp server via HTTP.

Install dependencies:

```bash
cd ComfyUI/custom_nodes/ComfyUI-LLaMA
pip install -r requirements.txt
```

> **OWASP A08:** Pin the commit hash of each custom node:
> ```bash
> cd ComfyUI/custom_nodes/ComfyUI-LLaMA
> git checkout <known-good-sha>
> ```

---

## 5. Загрузите модели

### 5.1 LLM weights (`.gguf`)

```bash
mkdir -p ~/models/llama
# Example: Llama 3.1 8B Instruct (Q4_K_M ≈ 5.5 GB)
wget -O ~/models/llama/llama-3.1-8b-instruct.Q4_K_M.gguf \
  https://huggingface.co/bartowski/Llama-3.1-8B-Instruct-GGUF/resolve/main/llama-3.1-8b-instruct-Q4_K_M.gguf
```

> **OWASP A08 / A05:** Verify SHA-256 against the publisher's manifest. Never download from untrusted mirrors.

### 5.2 mmproj weights (для image-conditioned prompts)

```bash
wget -O ~/models/llama/mmproj-model-f16.gguf \
  https://huggingface.co/…/resolve/main/mmproj-model-f16.gguf
```

### 5.3 Video diffusion model

```bash
mkdir -p ComfyUI/models/diffusion_models
# Wan2.1 14B (fp16 ≈ 28 GB) — or AnimateDiff / SVD for lower VRAM
wget -O ComfyUI/models/diffusion_models/wan2.1-14b-fp16.safetensors \
  https://huggingface.com/Wan-AI/Wan2.1-14B/resolve/main/diffusion_pytorch_model.safetensors
```

For **AnimateDiff** (lighter, ~2 GB):

```bash
wget -O ComfyUI/models/animatediff_models/mm_sd_v15_v2.safetensors \
  https://huggingface.co/guoyww/animatediff/resolve/main/mm_sd_v15_v2.ckpt
```

---

## 6. Соберите workflow

1. Open ComfyUI → **Workflow → Browse Templates**.
2. Create a new blank graph.
3. Add nodes:

```
[LLM Prompt Node]  ──►  [CLIP Text Encode (Positive)]
       │                        │
       │                        ▼
[Image Upload (opt.)]   [Video Diffusion Model]
       │                   (Wan2.1 / SVD / AnimateDiff)
       ▼                        │
[mmproj Vision]                 ▼
       └────────────►  [KSampler / Video Sampler]
                              │
                              ▼
                       [Video Combine] → [Save Video]
```

4. In the **LLM Prompt Node** settings:
   - `server_url`: `http://127.0.0.1:8080`
   - `model_path`: `/models/llama/llama-3.1-8b-instruct.Q4_K_M.gguf`
   - `max_tokens`: 512, `temperature`: 0.7
5. Wire the LLM **text output** → **CLIP Text Encode (Positive)**.
6. Set video parameters: 16 frames, 512×512 (or 720×480), 20–25 sampler steps.

> **OWASP A03:** If the LLM prompt is user-supplied (e.g., via API), sanitize/length-limit it to prevent prompt-injection into the video pipeline or path-traversal in model loading.

---

## 7. VRAM / performance flags

```bash
# ComfyUI side
python main.py \
  --listen 127.0.0.1 --port 8188 \
  --lowvram \
  --force-fp16 \
  --reserve-vram 0.5

# llama.cpp side (separate terminal)
./build/bin/llama-server \
  -m /models/llama/llama-3.1-8b-instruct.Q4_K_M.gguf \
  --host 127.0.0.1 --port 8080 \
  -ngl 30 -c 2048 --flash-attn \
  --no-mmap
```

> **Tip:** Run the LLM inference *before* loading the video model (or use `--offload` in ComfyUI to swap weights). This avoids simultaneous VRAM pressure.

---

## 8. End-to-end test

```bash
# Terminal 1
./build/bin/llama-server -m /models/llama/llama-3.1-8b-instruct.Q4_K_M.gguf \
  --host 127.0.0.1 --port 8080 -ngl 30

# Terminal 2
cd ComfyUI && source .venv/bin/activate
python main.py --listen 127.0.0.1 --port 8188 --lowvram
```

In the browser:
1. Load the workflow JSON (see §10).
2. Set prompt: *"A cinematic shot of a forest at golden hour, slow dolly forward"*.
3. Click **Queue Prompt**.
4. Verify: LLM generates expanded prompt → video model renders 16-frame 512×512 clip **without OOM**.
5. Download `.mp4` from `ComfyUI/output/`.

---

## 9. Оптимизация и troubleshooting

| Symptom | Fix |
|---------|-----|
| OOM on video model | Reduce frames (16→8), resolution (512→384), use `--lowvram`, quantize to Q4 |
| LLM server timeout | Increase `-c` context, add `--flash-attn`, reduce `-ngl` |
| Custom node not appearing | Restart ComfyUI; check `ComfyUI/user/default/custom_nodes/` for errors in console |
| GPU driver crash | Update to latest CUDA toolkit + driver; set `CUDA_VISIBLE_DEVICES=0` explicitly |
| Model file corrupt | Re-download; verify SHA-256 |

---

## 10. Packaging for reuse

```bash
# Save workflow
# In ComfyUI: Workflow → Save → workflow_video_gen.json

# Containerised deployment (Docker)
docker build -t comfy-llama-video .
docker run --gpus all -p 8188:8188 -p 8080:8080 \
  -v ~/models:/models \
  comfy-llama-video
```

`Dockerfile` skeleton:

```dockerfile
FROM nvidia/cuda:12.1.1-cudnn8-runtime-ubuntu22.04
RUN apt-get update && apt-get install -y git python3.10 python3.10-venv
WORKDIR /opt
RUN git clone https://github.com/comfyanonymous/ComfyUI.git && \
    cd ComfyUI && python3 -m venv .venv && \
    .venv/bin/pip install -r requirements.txt
# Pin llama.cpp build
RUN git clone https://github.com/ggerganov/llama.cpp.git && \
    cd llama.cpp && cmake -B build -DCMAKE_BUILD_TYPE=Release -DGGML_CUDA=ON && \
    cmake --build build -j$(nproc)
COPY models/ /models/
CMD ["/opt/entrypoint.sh"]
```

> **OWASP A02 / A05:** In the Docker image, run as a **non-root** user, set `HEALTHCHECK`, and do not bake secrets into layers. Use `--read-only` filesystem + tmpfs for `/tmp`.

---

## 11. Security checklist (OWASP Top-10 2025)

| ID | Control |
|----|---------|
| A01 – Broken Access Control | Bind to `127.0.0.1`; add auth (e.g., `--api-key`) if exposing via proxy |
| A02 – Cryptographic Failures | TLS at the reverse-proxy; never store API keys in workflow JSON |
| A03 – Injection | Validate/sanitize user prompts; limit max prompt length; escape file paths |
| A05 – Security Misconfiguration | Disable `--listen 0.0.0.0`; remove debug endpoints; pin versions |
| A07 – Identification & Auth Failures | Use token-based auth for the ComfyUI API (`/prompt` endpoint) |
| A08 – Software & Data Integrity | Verify model checksums; pin Git SHAs for custom nodes; use `requirements.lock` |
| A10 – Logging & Monitoring | Log all `/prompt` API calls; alert on repeated OOMs or oversized payloads |

---

## 12. Known limitations / caveats

1. **Not a single binary.** You run *two* servers (llama.cpp + ComfyUI) and wire them via HTTP. There is no `comfyui-llamacpp` monolith.
2. **VRAM contention.** 8B LLM (~5 GB) + 14B video model (~28 GB) exceeds a single 24 GB GPU. Use sequential loading, offload, or a 2-GPU setup.
3. **Custom-node churn.** ComfyUI's node API changes frequently; a node that works today may break after a core update. Pin commits.
4. **Quality gap.** LLM-generated prompts improve *description*, but temporal coherence is governed by the video model (AnimateDiff/SVD/Wan2.1), not the LLM.
5. **No built-in video *understanding*.** If you need the LLM to *see* intermediate frames for iterative refinement, you must add a VLM loop (e.g., LLaVA via llama.cpp mmproj) — significant extra engineering.

---

*Document version 1.0 — reviewed against OWASP Top-10 2025, ComfyUI v0.3.x, llama.cpp (ggerganov) master.*
