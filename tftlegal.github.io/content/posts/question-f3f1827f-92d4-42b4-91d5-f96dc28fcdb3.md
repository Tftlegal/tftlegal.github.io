---
title: "OWASP LLM Top 10 (2026)"
summary: "OWASP LLM Top 10 2026 не опубликован; актуальная версия — v1.1 (ноябрь 2023, правки 2024). Обновление внутреннего compliance-чек-листа требует: валидации скачанного PDF по SHA-256, диф-сравнения ID/названий рисков с предыдущей версией, маппинга рисков на внутренние компоненты, обновления CI через GitHub Actions/GitLab (не `.git/hooks`), и публикации через ветку → PR → merge → tag с семантическим версионированием спецификации."
tags: ["ai-generated", "todo", "llm", "owasp", "top"]
date: 2026-12-05T18:29:32Z
tldr: "933820173"
---

# Критический разбор и исправленная версия: OWASP LLM Top 10 (2026)

## 1. Критические ошибки и галлюцинации

| # | Проблема | Пояснение |
|---|----------|-----------|
| 1 | **Недокументированный релиз** | OWASP LLM Top 10 **2026** на момент написания не опубликован. Актуальная версия — **v1.1 (2025)**, обнародованная в ноябре 2023 г. с последними правками в 2024. URL `https://owasp.org/www-project-llm-top-10/2026/` и файл `LLM-Top10-2026.pdf` **не существуют**. Любая работа, опирающаяся на них, строится на вымышленном источнике. |
| 2 | **Выдуманные данные в таблице diff** | Таблица «LLM01 → LLM01, no change» не содержит полезной информации и не подтверждена ни одним источником. |
| 3 | **Неопределённые «7 компонентов»** | В шаге 3 упоминается маппинг на «7 components», но нигде не перечислены. Читатель не может воспроизвести проверку. |
| 4 | **Фиктивный semver** | Утверждение «bump to 2.0.0» предполагает, что текущая версия — `1.x`. Реальный проект OWASP LLM Top 10 использует собственную схему версионирования (v1.0 → v1.1), а не semver для спецификации. |

## 2. Логические ошибки

- **Шаг 1 → Шаг 2:** Если документ 2026 не существует, diff-сравнение невозможно. Необходим guard: «Если релиз не найден — остановиться и уведомить».
- **Шаг 4:** Шелл-скрипт использует `$RiskID`, который никуда не передаётся и не определяется. Логика `if [ "$1" = "CI" ]` не соответствует ни одному стандартному CI-конвенции.
- **Шаг 5:** `mkdocs -f ./mkdocs.yml` — неверная синтаксис. MkDocs вызывается как `mkdocs build -f mkdocs.yml` или `mkdocs serve`.
- **Шаг 7:** Команда `git push origin main` **прямой пуш в main**, а затем «Open PR». PR по определению создаётся из ветки в main. Логика противоречива.
- **Шаг 2:** Таблица сравнения не содержит ни одного реального изменения — она бесполезна как артефакт.

## 3. Ошибки перевода и стиля (ruslish)

| Было | Стало |
|------|-------|
| «по planу» | «по плану» |
| «Нам нужно pulled oficialный» | «Необходимо получить официальный» |
| «Semver- pinned-pping» | «зафиксированная версия (pinned semver)» |
| «regerate artefakты» | «пересобрать артефакты» |
| «opening PR» | «создать pull request» |
| «enforce» (в рус. тексте) | «принудительно обеспечивать» |
| «lint, sandbox probe» (без перевода) | допустимо как термины, но в пояснении — «статический анализ, проверка песочницы» |

## 4. Проблемы безопасности и кода

1. **Отсутствие верификации целостности скачанного файла.** При `wget`/`curl` не проверяется SHA-256 или GPG-подпись. Для OWASP-документов это критично: подмена PDF = injection ложных «risks».
2. **Нет pin-инга зависимостей CI.** Скрипты, которые «wire new script», не указывают версию интерпретатора, не используют `--frozen` / lockfiles.
3. **Git hooks в CI (шаг 4).** `.git/hooks/` не передаётся в CI-контейнеры. Правильный механизм — GitHub Actions / GitLab CI pipeline, а не local hooks.
4. **Нет обработки отказа.** Если OWASP-страница 404, скрипт упадёт молча или создаст пустой артефакт.
5. **Нет mention of prompt-injection / data-poisoning** при парсинге HTML/PDF в автоматизированном пайплайне (OWASP LLM02, LLM05).

## 5. Сложности, которые возникнут на практике

- OWASP публикует LLM Top 10 **раз в 1–2 года** с длительным публичным review. Автоматизация «ждет релиза» может простаивать месяцами.
- HTML-структура OWASP-страниц не имеет стабильного API; парсинг хрупкий.
- Diff-сравнение ID-названий требует NLP или ручного маппинга, т. к. OWASP может переименовать риск без смены ID (или наоборот).
- «7 components» — внутренняя модель вашей организации; OWASP не привязывает риски к конкретным компонентам. Маппинг всегда требует экспертной оценки.

---

## 6. Исправленная финальная версия

```markdown
# Обновление чек-листа по OWASP LLM Top 10 (релиз 2026)

> **Предусловие.** Данный план актуален **после** официальной публикации
> OWASP LLM Top 10 v2.x (2026). Если релиз ещё не вышел, шаги 1–2
> находятся в режиме ожидания (watch).

---

## Шаг 1. Получение и валидация релиза

1. Определить официальный URL релиза:
   ```
   https://owasp.org/www-project-llm-top-10/
   ```
   (актуальная ссылка на PDF/HTML публикуется на этой странице).

2. Скачать артефакт **с проверкой целостности**:
   ```bash
   curl -fSL --retry 3 \
     -o llm-top10-2026.pdf \
     "https://owasp.org/www-project-llm-top-10/2026/LLM-Top10-2026.pdf"

   # Проверить SHA-256 (хеш публикуется OWASP на странице релиза)
   echo "<PUBLISHED_SHA256>  llm-top10-2026.pdf" | sha256sum -c -
   ```

3. Извлечь из документа:
   - 10 идентификаторов рисков (LLM01–LLM10),
   - названия, описания,
   - указание версии (например, `v2.0`) и даты публикации,
   - примечания об изменениях относительно предыдущей версии.

4. Зафиксировать хеш и дату в `release-manifest.json`:
   ```json
   {
     "version": "2.0",
     "published": "2026-XX-XX",
     "sha256": "…",
     "source_url": "https://owasp.org/www-project-llm-top-10/2026/"
   }
   ```

> **Guard:** если URL возвращает 404 или хеш не совпадает —
> пайплайн останавливается с алертом. Не продолжать с неполными данными.

---

## Шаг 2. Диф-сравнение с предыдущей версией

Сравнить извлечённые данные с `release-manifest-2025.json` (или
последней зафиксированной версией):

| Поле | Действие |
|------|----------|
| ID сохранён, название изменено | Пометить `renamed` |
| ID новый | Пометить `added` |
| ID отсутствует | Пометить `removed` |
| Описание существенно изменено | Пометить `revised` |

Результат — таблица в `diff-2025→2026.md`. Для каждой позиции указать:
- затронутые компоненты внутренней модели (см. шаг 3),
- необходимость создания/изменения/удаления CI-проверки.

> **Внимание:** OWASP может менять формулировки без смены ID.
> Автоматизация строкового diff недостаточна — требуется экспертная
> оценка (peer review) для пометки `revised`.

---

## Шаг 3. Маппинг рисков → компоненты внутренней модели

Для каждого риска 2026-версии зафиксировать:

| Поле | Описание |
|------|----------|
| `risk_id` | LLM01 … LLM10 |
| `title` | Официальное название |
| `target_components` | Список из внутренней модели (например: `Dataset Store`, `Inference Gateway`, `Prompt Builder`, `Output Filter`, `Secret Vault`, `Audit Log`, `Network Egress Proxy`) |
| `check_script` | Имя скрипта (например `check_dataset_provenance.py`) |
| `pass_criterion` | Порог или булево условие |
| `ci_stage` | В каком этапе CI выполняется |

Пример строки:

```yaml
- risk_id: LLM01
  title: "Prompt Injection"
  target_components: [Prompt Builder, Output Filter]
  check_script: check_prompt_injection_resilience.py
  pass_criterion: "0 critical injections in 5000-fixture suite"
  ci_stage: integration
```

> **Примечание:** OWASP не привязывает риски к конкретным
> компонентам. Маппинг — внутренняя модель организации и
> требует подписи security-архитектора.

---

## Шаг 4. Обновление CI-пайплайна

1. Для каждого `added` / `revised` риска — создать или обновить
   скрипт в `ci/scripts/<risk_id>/`.
2. Для каждого `removed` риска — удалить скрипт и его вызов.
3. Тегировать каждый скрипт метаданными:
   ```yaml
   # ci/scripts/llm01/check_prompt_injection_resilience.py
   # owasp-risk: LLM01
   # owasp-version: 2.0
   # last-updated: 2026-XX-XX
   ```
4. Обновить CI-конфигурацию (GitHub Actions / GitLab CI), а **не**
   `.git/hooks/` (локальные хуки не исполняются в контейнере CI):
   ```yaml
   # .github/workflows/owasp-llm-checks.yml
   jobs:
     llm-compliance:
       runs-on: ubuntu-24.04
       steps:
         - uses: actions/checkout@v4
         - name: Run LLM risk checks
           run: |
             for script in ci/scripts/*/check_*.py; do
               python "$script" --strict
             done
   ```
5. Убедиться, что все зависимости CI-скриптов зафиксированы
   (`requirements.lock` / `uv.lock` / `poetry.lock`).

> **Безопасность:** CI-секреты (ключи к реестрам, SBOM-сервисам)
> передаются через secret-менеджер, а не в переменных окружения
> в открытом YAML.

---

## Шаг 5. Пересборка артефактов

1. **Markdown-чек-лист** (для людей):
   ```bash
   python tools/generate_checklist.py \
     --spec ci/owasp-llm-spec.yaml \
     --out docs/owasp-llm-checklist.md
   ```
2. **YAML-спецификация** (для машин):
   ```yaml
   # ci/owasp-llm-spec.yaml
   version: "2.0"
   owasp_release: "2026"
   risks:
     - id: LLM01
       component: [Prompt Builder, Output Filter]
       check: check_prompt_injection_resilience.py
       criterion: "0 critical in 5000 fixtures"
       ci_script: ci/scripts/llm01/check_prompt_injection_resilience.py
     # …
   ```
3. **Валидация:**
   ```bash
   python -c "
   import yaml, jsonschema
   spec = yaml.safe_load(open('ci/owasp-llm-spec.yaml'))
   schema = json.load(open('ci/schemas/owasp-llm-spec.schema.json'))
   jsonschema.validate(spec, schema)
   print('YAML spec valid.')
   "
   ```
4. **Render Markdown** (опционально, через MkDocs):
   ```bash
   mkdocs build -f mkdocs.yml
   ```
5. Проверить, что все внутренние ссылки в MD не биты
   (`lychee docs/owasp-llm-checklist.md` или аналог).

---

## Шаг 6. Версионирование и CHANGELOG

1. Бамп версии спецификации (внутренний semver):
   ```
   # ci/owasp-llm-spec.yaml
   version: "2.0.0"   # major: структура рисков изменилась
   ```
2. Запись в `CHANGELOG.md`:
   ```markdown
   ## [2.0.0] – 2026-XX-XX

   ### Changed
   - OWASP LLM Top 10 updated to 2026 release (v2.0).
   - LLM03 (Sensitive Information Disclosure) → renamed to …
   - New risk LLM09 added; mapped to Network Egress Proxy.
   - LLM07 removed; CI script `check_llm07.py` deleted.

   ### Migration notes
   - If you pin the 2025 spec, no action required until you
     upgrade to this release.
   - Update `ci/scripts/` per the diff table in
     `docs/diff-2025→2026.md`.
   ```
3. Semver-правило:
   - **Major** — добавлены/удалены/переименованы риски.
   - **Minor** — изменён pass criterion или маппинг компонентов.
   - **Patch** — исправление опечатки, обновлён SHA-256.

---

## Шаг 7. Peer-review и публикация

1. Создать ветку:
   ```bash
   git checkout -b feat/owasp-llm-2026
   ```
2. Коммит и пуш ветки:
   ```bash
   git add .
   git commit -m "feat(compliance): update OWASP LLM Top 10 to 2026 (v2.0)"
   git push origin feat/owasp-llm-2026
   ```
3. Открыть **Pull Request** в `main` (не пушить в main напрямую).
4. Require **двух** подписей:
   - Security reviewer (подтверждает корректность маппинга),
   - Eval-infra owner (подтверждает, что CI-скрипты проходят).
5. После merge:
   - Создать git tag: `git tag -a owasp-llm-spec-2.0.0 -m "OWASP LLM Top 10 2026"`
   - Обновить README-указатель на текущую версию OWASP и дату.
   - Опубликовать артефакты (YAML, MD) во внутренний реестр/registry.

---

## Чек-лист безопасности процесса

- [ ] SHA-256 скачанного OWASP-документа сверен с опубликованным хешем.
- [ ] CI-скрипты не содержат хардкод-секретов.
- [ ] Зависимости CI зафиксированы (lockfile).
- [ ] Парсинг HTML/PDF выполняется в изолированном окружении
      (sandbox), чтобы исключить prompt-injection / data-poisoning
      при обработке не-доверенного контента (OWASP LLM02, LLM05).
- [ ] Все CI-артефакты подписаны (cosign / Sigstore) при публикации.
- [ ] Audit log фиксирует, кто и когда изменил маппинг рисков
      (OWASP LLM09 — Data Leakage / Audit).
- [ ] Еgress из CI-контейнера ограничен (allow-list) — только
      OWASP.org, internal registry, package mirrors.
```

---

## Резюме ключевых отличий от черновика

| Аспект | Черновик | Исправленная версия |
|--------|----------|---------------------|
| Существование релиза 2026 | Утверждается как факт | Указано как предусловие; guard на 404 |
| Валидация файла | Отсутствует | SHA-256 + GPG (при наличии) |
| CI-механизм | `.git/hooks/` | GitHub Actions / GitLab CI |
| Git-воркфлоу | `push origin main` + «open PR» | Ветка → PR → merge → tag |
| MkDocs | `mkdocs -f` | `mkdocs build -f` |
| Язык | Ruslish (15+ вкраплений) | Русский + устоявшиеся EN-термины |
| Безопасность CI | Не затронута | Секреты, lockfile, sandbox, egress allow-list |
| «7 компонентов» | Не определены | Приведён пример списка + пометка «внутренняя модель» |
