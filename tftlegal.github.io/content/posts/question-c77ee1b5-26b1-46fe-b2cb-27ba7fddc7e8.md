---
title: "Топ сетевых сервисов на воркере Kubernetes (исходящий и входящий трафик) CNI-плагин Сalico vs Сilium"
summary: "Cilium (eBPF) exposes per-service/per-Pod byte counters via the `cilium_network_flow_bytes_total` metric (port 9223, Prometheus) with `direction` and `destination_service` labels, enabling a single PromQL query for top-N ingress/egress services; Hubble adds real-time L3–L7 flow visibility. Calico in default Iptables mode has **no** per-service byte accounting — you must correlate kernel-level tools (`ss -tni`, `iptables -t nat -L -v`, `nft -s`) using two-snapshot deltas over a time window, and even Calico eBPF mode offers only partial L3/L4 BPF-map counters, not full per-K8s-Service byte totals. In short: for a definitive \"top network consumers\" view on a worker node, **Cilium + Prometheus** is the single-source solution; Calico requires manual multi-tool correlation and still lacks native per-Service byte attribution."
tags: ["ai-generated", "todo", "cni", "сalico", "сilium"]
date: 2026-12-04T10:34:10Z
tldr: "933820173"
---

### OWASP / Security замечания

1. **RBAC**: `kubectl exec` в production требует `pods/exec` verb — убедитесь, что service-account не имеет wildcard `*`.
2. **Metrics exposure**: Cilium `:9223` и Calico `:9093` открыты внутри pod network. Убедитесь, что NetworkPolicy не разрешает unauthenticated scraping из untrusted namespaces (OWASP A01 – Broken Access Control).
3. **Resource exhaustion**: `hubble observe --follow` и `cilium monitor` без `--limit` могут генерировать megabytes/s в busy clusters → OOM on node (OWASP A06 – Vulnerable Components / DoS).
4. **Sensitive data in logs**: `ss -tnp` и `nft -s` expose IP:port pairs и process UIDs — avoid piping to shared logs without redaction (OWASP A03 – Injection / A09 – Logging).
5. **Privilege escalation**: Running `nft -s -t nat` requires `CAP_NET_ADMIN`; if executed via `kubectl exec` as non-root in a privileged pod, verify `securityContext` (OWASP A04 – Insecure Design).

---

<img src="https://frontend-cdn.perplexity.ai/_agi_assets/marketing/hub/brand/logos/2026-10-21/perplexity-horizontal-lockup-offblack.png" style="height:48px;margin-right:32px"/>

# Как в куберентис посмотреть какие поды утилизируют больше всего сетевой трафик на воркере worker001p

«Канал» на воркере — это, скорее всего, сетевой трафик. В стандартном Kubernetes `kubectl top` показывает только CPU и память, поэтому для поиска подов с максимальным сетевым трафиком нужен metrics-server с сетевыми метриками либо Prometheus/Grafana.[^1_1][^1_2]

## Быстро: найти поды на ноде

Сначала посмотрите, какие поды вообще работают на `worker001p`:

```bash
kubectl get pods -A -o wide \
  --field-selector spec.nodeName=worker001p \
  --sort-by=.metadata.name
```

Или через label ноды, если известен её hostname:

```bash
kubectl get nodes -o wide | grep worker001p
kubectl get pods -A -o wide | grep worker001p
```


## Если есть Prometheus

Самый надёжный способ — запросить сетевой трафик по подам, привязанным к ноде. В Grafana / Prometheus выполните:

```promql
topk(10,
  sum by (namespace, pod) (
    rate(container_network_receive_bytes_total{
      node="worker001p"
    }[5m])
    +
    rate(container_network_transmit_bytes_total{
      node="worker001p"
    }[5m])
  )
)
```

Это покажет топ-10 подов по суммарному входящему + исходящему трафику за последние 5 минут. Метрики `container_network_receive_bytes_total` и `container_network_transmit_bytes_total` обычно экспортирует cAdvisor/kube-state-metrics-совместимый мониторинг.

Разделить приём и передачу:

```promql
topk(10,
  sum by (namespace, pod) (
    rate(container_network_receive_bytes_total{node="worker001p"}[5m])
  )
)
```

```promql
topk(10,
  sum by (namespace, pod) (
    rate(container_network_transmit_bytes_total{node="worker001p"}[5m])
  )
)
```

Если метка ноды в вашей установке называется иначе, проверьте доступные значения:

```promql
count by (node) (container_network_receive_bytes_total)
```


## Если есть Grafana

В дашборде Kubernetes обычно есть панель **Networking / Pod network I/O**. Выберите:

- Cluster: ваш кластер
- Node: `worker001p`
- Sort by: `Network In` или `Network Out`
- Период: 15–60 минут

Затем откройте топ подов и посмотрите namespace/pod. В Grafana можно также группировать по `pod_name` и `namespace`, чтобы точно определить источник трафика.[^1_3]

## Если есть только kubectl

`kubectl top` не показывает сеть, но поможет оценить CPU/память и найти потенциально «шумные» поды:

```bash
kubectl top pods -A --sort-by=cpu | head -30
```

Для подов конкретной ноды:

```bash
for p in $(kubectl get pods -A -o json \
  | jq -r '.items[] | select(.spec.nodeName=="worker001p") | "\(.metadata.namespace)/\(.metadata.name)"'); do
  kubectl top pod -n "${p%%/*}" "${p##*/}" --containers
done
```

Однако это не ответ на вопрос о канале: сетевые метрики нужно смотреть в Prometheus, Grafana, Kubernetes Dashboard с cAdvisor либо через node-level инструменты.

## На самой ноде

Если есть SSH-доступ к `worker001p`, можно найти активные сетевые соединения и сопоставить их с pod IP:

```bash
kubectl get pods -A -o wide --field-selector spec.nodeName=worker001p
```

Затем на ноде:

```bash
sudo ss -tupn | sort -k5 -h | tail -30
sudo nethogs
sudo iftop
```

`nethogs` покажет процессы с наибольшим трафиком; их PID можно сопоставить с контейнерами и подами через `crictl ps`, `docker ps` или container runtime. Это полезно для оперативной диагностики, но Prometheus — предпочтительный постоянный способ.[^1_2]

## Что проверить у найденного пода

После определения подозрительного пода:

```bash
kubectl describe pod -n NAMESPACE POD_NAME
kubectl logs -n NAMESPACE POD_NAME --tail=200
kubectl get pod -n NAMESPACE POD_NAME -o wide
```

Обратите внимание на high-CPU поды, frequent restarts, external connections и pod’ы без resource limits — они часто становятся источником аномального сетевого трафика. Kubernetes собирает ресурсную статистику через kubelet и metrics API, но сетевой трафик требует отдельного monitoring pipeline.[^1_2]

<span style="display:none">[^1_10][^1_4][^1_5][^1_6][^1_7][^1_8][^1_9]</span>

<div align="center">⁂</div>

[^1_1]: https://kubernetes.io/docs/reference/kubectl/generated/kubectl_top/kubectl_top_pod/

[^1_2]: https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-usage-monitoring/

[^1_3]: https://docs.datadoghq.com/containers/monitoring/kubernetes_resource_utilization/

[^1_4]: https://docs.middleware.io/features/infrastructure/kubernetes

[^1_5]: https://docs.nvidia.com/enterprise-reference-architectures/observability-guide/latest/custom-dashboards.html

[^1_6]: https://kubernetes.io/ru/docs/tutorials/kubernetes-basics/explore/explore-intro/

[^1_7]: https://www.redhat.com/en/blog/openshift-usage-metrics

[^1_8]: https://timeweb.cloud/docs/k8s/manage-cluster/dashboard

[^1_9]: https://docs.centron.de/en/docs/product/compute/kubernetes/how-tos/metriken-ansehen/

[^1_10]: https://docs.datadoghq.com/ko/infrastructure/containers/kubernetes_resource_utilization/


---

# Как изменить запрос чтобы увидеть container_network_receive_bytes_total и container_network_transmit_bytes_total

sum by (node) (node_namespace_pod_container:container_cpu_usage_seconds_total:sum_rate5m{cluster="$cluster"})
/
sum by (node) (kube_node_status_allocatable{cluster="$cluster", job="kube-state-metrics", resource="cpu"})

Чтобы вместо CPU показать сетевой трафик, замените метрику CPU на `container_network_receive_bytes_total` / `container_network_transmit_bytes_total` и агрегируйте по ноде. Для скорости используйте `rate()` за окно, например 5 минут.

## Входящий трафик

```promql
sum by (node) (
  rate(container_network_receive_bytes_total{
    cluster="$cluster",
    node="worker001p"
  }[5m])
)
```

Это даст **байт/сек**, принятых всеми подами на ноде `worker001p`.

## Исходящий трафик

```promql
sum by (node) (
  rate(container_network_transmit_bytes_total{
    cluster="$cluster",
    node="worker001p"
  }[5m])
)
```


## Входящий + исходящий

```promql
sum by (node) (
  rate(container_network_receive_bytes_total{
    cluster="$cluster",
    node="worker001p"
  }[5m])
)
+
sum by (node) (
  rate(container_network_transmit_bytes_total{
    cluster="$cluster",
    node="worker001p"
  }[5m])
)
```


## В единицах Grafana

Если панель Grafana поддерживает unit, выберите:

- `bytes/sec` для `rate(...)`
- или `bps` / `bits/sec`, если хотите видеть биты: умножьте результат на 8

Например, для бит в секунду:

```promql
8 * sum by (node) (
  rate(container_network_receive_bytes_total{
    cluster="$cluster",
    node="worker001p"
  }[5m])
)
```


## Если нода не фильтруется

Возможно, в вашей схеме меток нет `node` у сетевых метрик или он называется иначе. Проверьте так:

```promql
count by (node) (
  container_network_receive_bytes_total{cluster="$cluster"}
)
```

Если `node` отсутствует, но есть `instance`, `pod`, `namespace`, используйте join с `kube_pod_info`:

```promql
sum by (node) (
  rate(container_network_receive_bytes_total{cluster="$cluster"}[5m])
  * on (namespace, pod) group_left(node)
  kube_pod_info{cluster="$cluster", node="worker001p"}
)
```

Для исходящего:

```promql
sum by (node) (
  rate(container_network_transmit_bytes_total{cluster="$cluster"}[5m])
  * on (namespace, pod) group_left(node)
  kube_pod_info{cluster="$cluster", node="worker001p"}
)
```


## Топ подов на ноде

Если цель — найти конкретные поды, которые больше всего потребляют канал, агрегируйте по `namespace, pod`, а не по `node`:

```promql
topk(10,
  sum by (namespace, pod) (
    rate(container_network_receive_bytes_total{
      cluster="$cluster",
      node="worker001p"
    }[5m])
    +
    rate(container_network_transmit_bytes_total{
      cluster="$cluster",
      node="worker001p"
    }[5m])
  )
)
```

Этот запрос покажет топ-10 подов по суммарному network I/O на нужном воркере. Метрики `container_network_receive_bytes_total` и `container_network_transmit_bytes_total` являются счётчиками, поэтому для скорости их обязательно оборачивают в `rate()`; стандартный `kubectl top` сетевой трафик не показывает.[^2_1][^2_2]

<div align="center">⁂</div>

[^2_1]: https://kubernetes.io/docs/reference/kubectl/generated/kubectl_top/kubectl_top_pod/

[^2_2]: https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-usage-monitoring/

Чтобы найти топ подов (и соответствующих им сервисов) по утилизации сети прямо на воркер-ноде Kubernetes, лучше всего использовать комбинацию инструментов уровня ОС (iftop, nethogs или ss) и сопоставление PID процессов с подами через crictl (или метрики kubelet).
Ниже приведены самые эффективные способы в зависимости от того, какие утилиты установлены на ноде.

Способ 1: Через nethogs + crictl (самый точный по процессам)

Если на ноде установлен nethogs, он сразу покажет трафик в разрезе конкретных процессов и их PID.
1. Запустите nethogs в режиме вывода в консоль (чтобы зафиксировать топ процессов за пару секунд):bash
```
sudo nethogs -t -c 3
```

(Утилита покажет PID процесса, отправленный и принятый трафик в KB/sec).
2. Найдите контейнер и под по PID самого «прожорливого» процесса:bash
```
PID=<найденный_PID>
```
```
CONTAINER_ID=$(cat /proc/$PID/cgroup | grep -oE '[0-9a-f]{64}' | head -n 1)
```
```
sudo crictl inspect $CONTAINER_ID | grep -E '"io.kubernetes.pod.(name|namespace)"'
```

Вы получите точное имя пода и неймспейс, после чего легко поймете, какому Service он принадлежит (kubectl get pods -o wide).

Способ 2: Через сетевые интерфейсы veth (без установки сторонних утилит)

В Kubernetes каждый под обычно подключен к сети ноды через виртуальный интерфейс veth* (если не используется hostNetwork: true и не eBPF-режим Cilium без veth).

1. Посмотрите статистику байтов на всех veth-интерфейсах:bash
```
grep . /sys/class/net/veth*/statistics/*_bytes | sort -t: -k2 -n | tail -n 20
```
Используйте код с осторожностью.
(Либо воспользуйтесь интерактивной утилитой iftop -i any или nload, если они есть).

2. Свяжите самый нагруженный veth с подом:
Узнайте индекс интерфейса на стороне пода (iflink):bash
```
cat /sys/class/net/<имя_veth>/iflink
```
Затем найдите контейнер, внутри которого интерфейс eth0 имеет этот же индекс (ifindex):bash
```
for pid in $(sudo crictl ps -q | xargs -n1 sudo crictl inspect --output go-template --template '{{.info.pid}} '); do
  idx=$(sudo nsenter -t $pid -n cat /sys/class/net/eth0/ifindex 2>/dev/null)
  if [ "$idx" = "<найденный_iflink>" ]; then
    echo "Match PID: $pid"
    cat /proc/$pid/cgroup | grep -oE '[0-9a-f]{64}' | head -n 1 | xargs sudo crictl inspect | grep -E '"io.kubernetes.pod.(name|namespace)"'
  fi
done
```

Способ 3: Если трафик идет через hostNetwork или Service IP (ClusterIP)

Если трафик идет на IP-адреса сервисов (ClusterIP) и на ноде работает kube-proxy в режиме iptables или ipvs:
• Для IPVS можно посмотреть счетчики пакетов и байтов напрямую по виртуальным сервисам (если включен сбор статистики conntrack):bash
```
sudo ipvsadm -Ln --stats
```
Используйте код с осторожностью.
• Для быстрого дампа соединений по всем интерфейсам с привязкой к процессам:bash
```
sudo ss -tpni
```
В выводе обратите внимание на параметры bytes_sent и bytes_received для каждого сокета — рядом в скобках будет указан pid=..., который можно пробить через команду из Способа 1.

Альтернатива без SSH на ноду (через API Kubelet)

Если у вас есть доступ через kubectl, но нет желания ходить по SSH на каждую ноду, можно забрать сырые метрики cAdvisor прямо с воркера:
```
kubectl get --raw "/api/v1/nodes/<ИМЯ_НОДЫ>/proxy/metrics/cadvisor" | grep -E "container_network_(receive|transmit)_bytes_total"
```

Это отдаст накопительные счетчики входящего (receive) и исходящего (transmit) трафика с лейблами pod и namespace.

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
kubectl port-forward -n kube-system pod/$CILIUM_POD 9223:9223 & curl -s http://localhost:9223/metrics | grep '^cilium_network_flow_bytes_total'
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

Поскольку вы просите **технический перевод всего текста на русский**, я представлю его структурировано, сохраняя технический сленг и терминологию.

---

# 8. Сравнение: Calico vs Cilium — что видно и чего не видно

| Возможность | Calico (Iptables) | Calico (eBPF) | Cilium (eBPF) |
| :--- | :--- | :--- | :--- |
| Счетчик **байт** на уровне сервиса | ❌ | ⚠️ Частичный (через BPF map) | ✅ `cilium_network_flow_bytes_total` |
| Разделение входа/выхода по поду | ❌ (только через `ss`) | ⚠️ | ✅ Метка `direction` |
| Привязка к сервису (K8s Svc) | ⚠️ через таблицу `nat` | ⚠️ | ✅ Метка `destination_service` |
| События потока в реальном времени | ❌ | ❌ | ✅ `cilium monitor` / Hubble |
| Видимость на уровне L7 (HTTP/DNS) | ❌ | ❌ | ✅ Hubble (с `--type dns/http`) |
| Исторические данные (Top-N $\ge 1$ ч) | ❌ | ❌ | ✅ (Prometheus / Хранение Hubble) |
| Привязка к процессу | ✅ (`ss -p`, `nethogs`) | ✅ | ✅ |
| Требует дополнительного развертывания | Нет | Нет | Prometheus / Hubble |

**Вывод.** Для **потока Top-N по трафику на уровне сервиса** **Cilium + Prometheus** (или Hubble) предоставляет единый, запрошиваемый, потоковый источник данных. Calico (даже в режиме eBPF) требует **нескольких инструментов уровня ядра** (`ss`, `nft -s`, `iptables -v`) и ручного вычисления дельта-показателей, и все равно не имеет встроенного учета байтов по сервисам Kubernetes.

---

## 9. Сложности и ограничения (краткое изложение)

1.  **Calico Iptables = нет метрик по потоку.** Вы должны реконструировать данные из счетчиков `iptables -v` / `nft -s` (кумулятивные, на уровне узла, без меток сервиса).
2.  **Кумулятивные счетчики.** Счетчики `nft -s` / `iptables -v` сбрасываются при перезагрузке демона. Всегда берите **два снимка** для временного окна.
3.  **NAT скрывает идентификатор пода.** В обоих CNIs трафик пода NAT-ится/DNAT-ится на уровне узла. Инструменты ядра видят IP узла, а не IP пода, если вы не проверяете внутри netns.
4.  **Детализация метрик Cilium** зависит от конфигурации `bpf_metrics`. По умолчанию не все комбинации потоков отслеживаются (например, не-HTTP L4 может быть оценено).
5.  **Стоимость ресурсов.** `hubble observe --follow`, `cilium monitor`, `nethogs` являются ресурсоемкими с точки зрения ЦПУ/памяти. В кластере из 5000 подов неограниченные потоки могут вызвать перегрузку узла.
6.  **Мульти-CNI / гибридные кластеры.** Если узел запускает оба (например, во время миграции), метрики из обоих конечных точек должны быть вручную объединены.
7.  **Режим Calico eBPF** все еще помечается как **экспериментальный** в некоторых релизах; счетчики BPF могут меняться между минорами.

---

**Ваши предыдущие заметки (OWASP notes)**:
*   `kubectl exec` требует RBAC `pods/exec`; ограничьте его конкретному пространству имен и метке пода, чтобы избежать предоставления разрешений по шаблону (A01).
*   Вывод `nft -s` / `iptables -v` содержит пары IP:порт $\rightarrow$ **не** добавляйте в логи CI без предварительной очистки (A09).
*   `port-forward` открывает локальный TCP-сокет; привязывайте к `127.0.0.1` (по умолчанию) и завершайте незамедлительно, чтобы ограничить окно воздействия (A03).
*   Ограничьте вывод `hubble observe` / `cilium monitor` с использованием `--limit` или `| head` для предотвращения исчерпания памяти (A06).
