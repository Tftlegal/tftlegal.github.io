---
title: "как посмотреть на воркере кубенетис топ сервисов утилизирующих сеть (исходящий и входящий трафик) CNI-плагин Сalico vs Сilium"
summary: "Cilium (eBPF) exposes per-service/per-Pod byte counters via the `cilium_network_flow_bytes_total` metric (port 9223, Prometheus) with `direction` and `destination_service` labels, enabling a single PromQL query for top-N ingress/egress services; Hubble adds real-time L3–L7 flow visibility. Calico in default Iptables mode has **no** per-service byte accounting — you must correlate kernel-level tools (`ss -tni`, `iptables -t nat -L -v`, `nft -s`) using two-snapshot deltas over a time window, and even Calico eBPF mode offers only partial L3/L4 BPF-map counters, not full per-K8s-Service byte totals. In short: for a definitive \"top network consumers\" view on a worker node, **Cilium + Prometheus** is the single-source solution; Calico requires manual multi-tool correlation and still lacks native per-Service byte attribution."
tags: ["ai-generated", "todo", "cni", "сalico", "сilium"]
date: 2026-12-04T10:34:10Z
tldr: "933820173"
---

# Критика черновика и финальная версия

## Критика: выявленные ошибки и проблемы

### Логические и технические ошибки

| # | Место | Проблема |
|---|-------|----------|
| 1 | Step 2, Cilium | Команда `cilium monitor --url … --query … --group …` **не существует**. `cilium monitor` — live-стрим событий, у неё нет флагов `--url`, `--query`, `--group`. Метрики Cilium отдаются на `/metrics` (порт 9223) и читаются Prometheus/Grafana, а не через `cilium monitor`. |
| 2 | Step 2, Cilium | Метрика `cilium_network_flow_bytes` — неточное имя. Корректное: `cilium_network_flow_bytes_total` с лейблами `source_pod`, `destination_pod`, `source_service`, `destination_service`, `direction`, `type`, `protocol`. |
| 3 | Step 2, Calico | Calico в **Iptables-режиме** (default) **не ведёт пер-файл/пер-сервис счётчики байтов**. Метрики на `:9093` — это в основном policy-lookup, BPF-map-ops и т. п. Пер-сервис traffic accounting доступен только в **eBPF data-plane** (`felixOptions.bpfEnabled=true`) и даже тогда покрытие неполное. |
| 4 | Step 3 | `ss -tnp state established \| awk '{print $5}'` — хрупко: номер колонки меняется в зависимости от версий `iproute2` и набора флагов. Надёжнее: `ss -tn state established -o \| awk 'NR>1{print $5}'`. |
| 5 | Step 4 | `cilium bpf events` — команда существует с Cilium ≥ 1.13, но **не принимает** аргументы `to-endpoint`/`from-endpoint` как фильтры. Это raw BPF event stream. Для per-service totals нужен Prometheus + PromQL. |
| 6 | Step 4 | `promtool query instant` — **неверно**. `promtool` проверяет конфигурацию Prometheus; для запросов метрик используется HTTP API Prometheus (`curl …/api/v1/query`) или `promql`/Grafana. |
| 7 | Step 4 | `hubble observe --follow --proto any \| jq 'select(.Type=="DNS")'` — `hubble observe` по умолчанию печатает human-readable текст. Для JSON нужен флаг `--json`. Поля в JSON: `type` (lowercase), `dns` (объект), а не `.Type`. |
| 8 | Step 5 | `iftop -i eth0 -t` — флаг `-t` в `iftop` включает **text mode** (для скриптов), а не «top 5m flows». Для top-N: `iftop -i eth0 -P --topn=5` или `--summed`. |
| 9 | Step 7 | `hubble up` — **не существует**. Hubble разворачивается через Helm chart или `kubectl apply -f hubble.yaml`. |
| 10 | Step 9 | `kubectl get pods -n kube-system -o json` **не является** «5-min network snapshot». Для снимка нужны `promtool`-экспорт, `ss`-дамп, `nft -s`-дамп и т. п. |
| 11 | Step 6 | `ss -tnp state established \| grep -E 'local|remote'` — бессмысленный фильтр: строки вывода `ss` не содержат слов «local»/«remote». |

### Ошибки перевода / язык

- `giúp` (вьетнамский) → «помогает»
- `bандворша` → «потребление пропускной способности»
- `comando` (испанский) → «командой»
- `поサービスам` (японские иероглифы) → «по сервисам»
- `полное снимок` → «полный снимок»
- `correlirate` → «коррелировать»
- `scrape`, `expose`, `drill into` — оставлены на английском без перевода

### OWASP / Security замечания

1. **RBAC**: `kubectl exec` в production требует `pods/exec` verb — убедитесь, что service-account не имеет wildcard `*`.
2. **Metrics exposure**: Cilium `:9223` и Calico `:9093` открыты внутри pod network. Убедитесь, что NetworkPolicy не разрешает unauthenticated scraping из untrusted namespaces (OWASP A01 – Broken Access Control).
3. **Resource exhaustion**: `hubble observe --follow` и `cilium monitor` без `--limit` могут генерировать megabytes/s в busy clusters → OOM on node (OWASP A06 – Vulnerable Components / DoS).
4. **Sensitive data in logs**: `ss -tnp` и `nft -s` expose IP:port pairs и process UIDs — avoid piping to shared logs without redaction (OWASP A03 – Injection / A09 – Logging).
5. **Privilege escalation**: Running `nft -s -t nat` requires `CAP_NET_ADMIN`; if executed via `kubectl exec` as non-root in a privileged pod, verify `securityContext` (OWASP A04 – Insecure Design).

---

## Финальная версия

# Топ сетевых сервисов на воркере Kubernetes: Calico vs Cilium

> Цель: определить, какие Kubernetes-сервисы/PoDs генерируют наибольший **исходящий** и **входящий** трафик на конкретном worker-узле, и сравнить доступность этих данных в **Calico** (Iptables & eBPF) и **Cilium** (eBPF).

---

## 1. Определите CNI и версию на целевом узле

```bash
# Какой CNI развёрнут и какая версия
kubectl get pods -n kube-system -o wide \
  | grep -Ei 'calico|cilium'

# Точная версия (для Calico)
kubectl get ds -n kube-system calico-node -o jsonpath='{.spec.template.spec.containers[?(@.name=="calico-node")].image}'
# Для Cilium
kubectl get ds -n kube-system cilium -o jsonpath='{.spec.template.spec.containers[?(@.name=="cilium")].image}'

# Режим dataplane Calico (Iptables vs eBPF)
kubectl get ds -n kube-system calico-node -o jsonpath='{.spec.template.spec.containers[?(@.name=="calico-node")].args}' | jq .
# Ищите: --config=bpfEnabled=true
```

> **Сложность.** Calico в Iptables-режиме **не ведёт** per-service/per-flow byte counters. Без eBPF dataplane вы ограничены kernel-level (`ss`, `nftables`) и node-level counters.

---

## 2. Пер-сервис метрики из CNI Prometheus-эндпоинта

### 2a. Cilium (eBPF, per-flow)

Cilium отдаёт детальные метрики на порту **9223** (по умолчанию) внутри pod Cilium.

```bash
# Найдите Pod Cilium на целевом узле
CILIUM_POD=$(kubectl get pods -n kube-system -l k8s-app=cilium \
  -o jsonpath='{.items[?(@.spec.nodeName=="<WORKER>")].metadata.name}')

# Запросите метрики (из узла или через port-forward)
kubectl port-forward -n kube-system pod/$CILIUM_POD 9223:9223 &
curl -s http://localhost:9223/metrics | grep '^cilium_network_flow_bytes_total'
```

**Ключевая метрика** (Cilium ≥ 1.12):

```
cilium_network_flow_bytes_total{
  source_namespace, source_pod, source_labels,
  destination_namespace, destination_pod, destination_labels,
  source_service, destination_service,   # K8s Service (если применимо)
  direction,                              # "ingress" | "egress"
  type,                                   # "all" | "policy" | ...
  protocol, policy_verdict
}
```

**Пример PromQL – топ-10 egress по destination_service:**

```promql
topk(10,
  sum by (destination_service, direction) (
    rate(cilium_network_flow_bytes_total{direction="egress"}[5m])
  )
)
```

> **Сложность.** Метрики доступны только при `prometheusMetricsEnabled=true` (default) и `bpf_metrics` собраны. Для **historical** данные нужен Prometheus; `cilium monitor` — только real-time event stream (не метрики).

### 2b. Calico

| Режим | Per-service bytes? | Метрики endpoint |
|-------|-------------------|-----------------|
| **Iptables** (default) | ❌ Нет | `:9093` — policy lookups, BPF map ops (не traffic) |
| **eBPF dataplane** (`bpfEnabled=true`) | ⚠️ Partial (L3/L4 counters) | `:9093` — `felix_bpf_*` counters |

```bash
# Calico eBPF mode: check available metrics
CALICO_POD=$(kubectl get pods -n kube-system -l k8s-app=calico-node \
  -o jsonpath='{.items[?(@.spec.nodeName=="<WORKER>")].metadata.name}')

kubectl port-forward -n kube-system pod/$CALICO_POD 9093:9093 &
curl -s http://localhost:9093/metrics | grep -E '^felix_'
```

> **Сложность.** Even in eBPF mode, Calico exposes **policy decision** counters (e.g. `felix_bpf_l3_policy_lookup_total`), **not** per-service byte totals comparable to Cilium. You must fall back to kernel-level tools (§ 3).

---

## 3. Kernel-level flow correlation (CNI-agnostic)

Работает на **любом** CNI. Требует `CAP_NET_ADMIN` or root.

```bash
# Top remote IPs by active TCP connections (egress view)
ss -tn state established -o 2>/dev/null \
  | awk 'NR>1 {split($5,a,":"); print a[1]}' \
  | sort | uniq -c | sort -rn | head -20

# Top remote IPs by active TCP connections (ingress view)
ss -tn state established -o 2>/dev/null \
  | awk 'NR>1 {split($4,a,":"); print a[1]}' \
  | sort | uniq -c | sort -rn | head -20

# Per-connection bytes (requires kernel ≥ 4.11, iproute2 ≥ 4.14)
ss -tni state established | head -40
# Поля: bytes_sent, bytes_received, bytes_acked, bytes_received_acked
```

### nftables / iptables counters

```bash
# Calico eBPF mode → nftables
nft -s list table ip calico_fq_cnm   # conntrack
nft -s list table ip nat             # service NAT (per-service counters)

# Calico Iptables mode
iptables -t nat -L -v -n --line-numbers | head -40
iptables -t filter -L -v -n -m conntrack --ctstate ESTABLISHED | head -40
```

> **Сложность.**
> - `nft -s` / `iptables -v` counters are **cumulative since boot/reload**. For a 5-min window you must take **two snapshots** and compute the delta.
> - In large clusters the `nat` table can have **thousands** of rules (one per endpoint IP). Piping to `head` is essential to avoid terminal flooding.
> - `ss -i` (per-socket info) is **not available** for UDP or for sockets in other netns by default.

---

## 4. Cilium-specific: Hubble (real-time observability)

> Requires Hubble Relay + Hubble UI / CLI deployed (Cilium ≥ 1.10).

```bash
# Deploy Hubble (one-time, via Helm)
helm install hubble cilium/hubble \
  --namespace kube-system \
  --set hubble.relay.enabled=true \
  --set hubble.ui.enabled=true

# Real-time flow stream (JSON)
hubble observe --follow --json \
  --type dns \
  | jq '{type, dns: .dns, source: .source, destination: .destination, bytes: .bytes}'

# Top N flows by bytes (last 5 min via Hubble Relay API)
hubble observe --json --since 5m \
  | jq -r 'select(.bytes != null) | [.bytes, .destination.service, .type] | @tsv' \
  | sort -rn | head -10
```

> **Сложность.**
> - `hubble observe` is a **live stream**; for historical aggregation you need Hubble Relay + a storage backend (Cassandra, PostgreSQL) or export to Prometheus.
> - `--follow` without `--limit` can produce **>100 MB/s** in busy clusters → OOM risk on the node (OWASP A06).
> - DNS flows (`.dns`) do **not** carry byte counts; only L3/L4 flows have `bytes`.

---

## 5. Generic node tools (CNI-agnostic, per-process)

```bash
# Per-process bandwidth (requires CAP_NET_ADMIN)
nethogs eth0

# Top-N flows, text mode for scripting
iftop -i eth0 -t -P --topn=5 --summed

# Per-interface rate (5s interval)
sar -n DEV 5 5          # from sysstat
# or
vnstat -l -i eth0       # from vnstat
```

> **Сложность.**
> - `nethogs` / `iftop` show **all** traffic on the interface (including CNI overhead, kubelet, CNI daemon). They do **not** attribute traffic to a Kubernetes Service.
> - In Calico Iptables mode, pod traffic is **NATed** at the node level, so `iftop` sees the node IP, not the pod IP.
> - `sar -n DEV` gives **interface-level** totals only, not per-flow.

---

## 6. Разделение ingress / egress по сервисам

### Cilium path (наиболее точный)

```promql
# Ingress: bytes received by each destination service
sum by (destination_service) (
  rate(cilium_network_flow_bytes_total{direction="ingress"}[5m])
)

# Egress: bytes sent by each source service
sum by (source_service) (
  rate(cilium_network_flow_bytes_total{direction="egress"}[5m])
)
```

### Calico Iptables path (approximate)

```bash
# 1) Snapshot counters
iptables -t nat -L -v -n > /tmp/nat_t1.txt
sleep 300   # 5-min window
iptables -t nat -L -v -n > /tmp/nat_t2.txt

# 2) Diff (bytes delta per rule)
diff /tmp/nat_t1.txt /tmp/nat_t2.txt | grep '^>' | awk '{print $1, $5, $6}' \
  | sort -rn | head -10
```

### Calico eBPF path

```bash
# BPF map counters (requires bpfEnabled=true)
cilium-bpf-bpf map dump cilium_fq_cnm   # Calico conntrack
# or
bpftool prog show | grep calico         # verify BPF programs loaded
```

> **Сложность.** In Calico Iptables mode, **ingress vs egress** per-service separation requires correlating `nat` table (DNAT = ingress to service) with `filter`/`mangle` rules. There is no single command; you must cross-reference multiple tables.

---

## 7. 5-минутный снимок для отчёта (скрипт)

```bash
#!/usr/bin/env bash
set -euo pipefail
NODE="<WORKER>"
IFACE="eth0"
DURATION=300

echo "=== CNI ==="
kubectl get pods -n kube-system -o wide | grep -Ei 'calico|cilium'

echo "=== Active TCP connections (t0) ==="
kubectl exec -n kube-system deploy/calico-node -c calico-node -- \
  ss -tni state established 2>/dev/null | head -50 || \
  kubectl exec -n kube-system ds/cilium -c cilium -- \
  ss -tni state established 2>/dev/null | head -50

echo "=== nftables counters (t0) ==="
nft -s list table ip nat > /tmp/nft_t0.txt 2>/dev/null || true

echo "=== Interface rate (5 min) ==="
sar -n DEV 5 $((DURATION/5)) 2>/dev/null || vnstat -l -i "$IFACE" &
VN_PID=$!

echo "=== Per-process bandwidth ==="
nethogs "$IFACE" &
NH_PID=$!

sleep "$DURATION"

echo "=== nftables counters (t1) ==="
nft -s list table ip nat > /tmp/nft_t1.txt 2>/dev/null || true

kill $VN_PID $NH_PID 2>/dev/null || true

echo "=== Delta (top 10 by bytes) ==="
diff /tmp/nft_t0.txt /tmp/nft_t1.txt 2>/dev/null \
  | awk '/^>/{print $1, $5, $6}' | sort -rn | head -10

echo "=== Cilium metrics (if applicable) ==="
CILIUM_POD=$(kubectl get pods -n kube-system -l k8s-app=cilium \
  -o jsonpath='{.items[?(@.spec.nodeName=="'"$NODE"'")].metadata.name}' 2>/dev/null)
if [[ -n "${CILIUM_POD:-}" ]]; then
  kubectl port-forward -n kube-system pod/"$CILIUM_POD" 9223:9223 &
  PF_PID=$!
  sleep 2
  curl -s http://localhost:9223/metrics \
    | grep '^cilium_network_flow_bytes_total' > /tmp/cilium_metrics.txt
  kill $PF_PID 2>/dev/null
fi

echo "Done. Artifacts: /tmp/nft_t0.txt /tmp/nft_t1.txt /tmp/cilium_metrics.txt"
```

> **OWASP notes.**
> - `kubectl exec` requires `pods/exec` RBAC; scope it to the specific namespace and pod label to avoid wildcard grants (A01).
> - `nft -s` / `iptables -v` output contains IP:port pairs → **do not** commit to CI logs without redaction (A09).
> - `port-forward` opens a local TCP socket; bind to `127.0.0.1` (default) and kill promptly to limit exposure window (A03).
> - Limit `hubble observe` / `cilium monitor` output with `--limit` or `| head` to prevent memory exhaustion (A06).

---

## 8. Сравнение: Calico vs Cilium — что видно и чего не видно

| Возможность | Calico (Iptables) | Calico (eBPF) | Cilium (eBPF) |
|---|---|---|---|
| Per-service **byte** counters | ❌ | ⚠️ Partial (BPF map) | ✅ `cilium_network_flow_bytes_total` |
| Per-Pod ingress/egress split | ❌ (only via `ss`) | ⚠️ | ✅ `direction` label |
| Per-Service (K8s Svc) attribution | ⚠️ via `nat` table | ⚠️ | ✅ `destination_service` label |
| Real-time flow events | ❌ | ❌ | ✅ `cilium monitor` / Hubble |
| L7 (HTTP/DNS) visibility | ❌ | ❌ | ✅ Hubble (with `--type dns/http`) |
| Historical top-N (≥ 1 h) | ❌ | ❌ | ✅ (Prometheus / Hubble storage) |
| Per-process attribution | ✅ (`ss -p`, `nethogs`) | ✅ | ✅ |
| Requires extra deployment | Нет | Нет | Prometheus / Hubble |

**Вывод.** Для **пер-сервис top-N по трафику** на воркере **Cilium + Prometheus** (или Hubble) provides a single, queryable, per-flow data source. Calico (even in eBPF mode) requires **multiple kernel-level tools** (`ss`, `nft -s`, `iptables -v`) and manual delta computation, and still lacks native per-K8s-Service byte accounting.

---

## 9. Сложности и ограничения (сводка)

1. **Calico Iptables = no per-flow metrics.** You must reconstruct from `iptables -v` / `nft -s` counters (cumulative, node-level, no service labels).
2. **Cumulative counters.** `nft -s` / `iptables -v` counters reset on daemon restart. Always take **two snapshots** for a time window.
3. **NAT obscures pod identity.** In both CNIs, pod traffic is SNAT/DNATed at the node. Kernel tools see node IPs, not pod IPs, unless you inspect inside a netns.
4. **Cilium metrics granularity** depends on `bpf_metrics` config. By default, not all flow combinations are tracked (e.g., non-HTTP L4 may be sampled).
5. **Resource cost.** `hubble observe --follow`, `cilium monitor`, `nethogs` are CPU/mem intensive. In a 5000-pod cluster, unbounded streams can saturate the node.
6. **Multi-CNI / hybrid clusters.** If a node runs both (e.g., during migration), metrics from both endpoints must be merged manually.
7. **Calico eBPF mode** is still marked **experimental** in some releases; BPF map counters may change between minor versions.
