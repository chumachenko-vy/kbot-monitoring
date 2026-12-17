# kbot-monitoring

Observability stack for the Telegram bot [kbot](https://github.com/chumachenko-vy/kbot):
**OpenTelemetry · Prometheus · Fluent Bit · Grafana Loki · Grafana** (+ Grafana Tempo for traces).

The same stack runs in two environments:

- **local dev** — `docker compose` ([`compose/`](compose/));
- **Kubernetes (GKE)** — GitOps with **Flux**, OpenTelemetry Collector managed by the **OpenTelemetry Operator** ([`k8s/`](k8s/)).

The bot is instrumented with the OpenTelemetry Go SDK, and **one TraceID goes end to end**
through metrics (exemplars), traces and logs.

![kbot dashboard](docs/img/dashboard.png)

## Contents

- [Assignment checklist](#assignment-checklist)
- [Architecture](#architecture)
- [End-to-end TraceID](#end-to-end-traceid)
- [Repository layout](#repository-layout)
- [Kubernetes with Flux](#kubernetes-with-flux)
- [Local dev with docker compose](#local-dev-with-docker-compose)
- [Demo](#demo)
- [Design decisions](#design-decisions)

## Assignment checklist

| Level | Requirement | Where |
|---|---|---|
| Junior | Stack in local dev with docker-compose | [`compose/`](compose/) |
| Middle | Stack in Kubernetes; Fluent Bit collects project logs **and logs of all nodes** | [`k8s/monitoring/fluent-bit.yaml`](k8s/monitoring/fluent-bit.yaml) — DaemonSet on every node: container logs + kubelet/containerd from journald |
| Senior | Deployed with **Flux**; OTel deployed **by the operator**; project exports metrics | [`k8s/clusters/main`](k8s/clusters/main), [`OpenTelemetryCollector` CR](k8s/monitoring/otel-collector.yaml), [kbot `cmd/telemetry.go`](https://github.com/chumachenko-vy/kbot/blob/develop/cmd/telemetry.go) |
| Principal | Project instrumented with **end-to-end TraceID** | [End-to-end TraceID](#end-to-end-traceid) |

## Architecture

```mermaid
flowchart LR
  subgraph node["every node (DaemonSet)"]
    files["/var/log/containers/*.log"] --> fb[Fluent Bit]
    journal["journald: kubelet, containerd"] --> fb
  end
  kbot["kbot<br/>(OTel Go SDK)"] -- "OTLP: traces, metrics" --> col
  kbot -. "stdout: JSON logs with trace_id" .-> files
  fb -- "OTLP: logs" --> col["OTel Collector<br/>(OpenTelemetry Operator)"]
  col -- traces --> tempo[(Tempo)]
  col -- "metrics + exemplars" --> prom[(Prometheus)]
  col -- logs --> loki[(Loki)]
  tempo & prom & loki --> grafana[Grafana]
```

Everything goes through the **OpenTelemetry Collector over OTLP**. The backends ingest OTLP natively
(Prometheus 3 OTLP receiver, Loki 3 `/otlp` endpoint, Tempo), so there are no legacy exporters
or format conversions in between.

| Component | Version | Role |
|---|---|---|
| OpenTelemetry Collector (contrib) | 0.167.0 | single OTLP entry point; routing, k8s metadata |
| OpenTelemetry Operator | 0.165.0 (chart 0.132.0) | manages the Collector from an `OpenTelemetryCollector` CR |
| cert-manager | v1.21.3 | TLS for the operator's admission webhook |
| Prometheus (kube-prometheus-stack 96.3.0) | v3.17.0 | metrics: OTLP receiver, exemplar storage, cluster metrics |
| Grafana Loki | 3.7.11 (chart 22.1.1) | logs: native OTLP, schema v13 / TSDB, structured metadata |
| Grafana Tempo | 3.1.2 (chart 3.2.2) | traces, monolithic mode |
| Fluent Bit | 5.2.2 (chart 0.59.0) | log agent, YAML config |
| Grafana | 13.4.0 | dashboards and signal correlations |
| Flux | v2.5.1 | GitOps |

## End-to-end TraceID

One `trace_id` links all three signals of every message the bot handles:

1. **Trace.** A telebot middleware starts a span `telegram <command>` for every update; the call to the
   Telegram API is a child span `telegram sendMessage`. Spans go to the Collector over OTLP and on to Tempo.
2. **Logs.** A small `slog.Handler` wrapper adds `trace_id` and `span_id` of the current span to every JSON
   log line. Fluent Bit parses the JSON and maps these fields to the **standard OTLP LogRecord fields**
   (`logs_trace_id_message_key`, `logs_span_id_message_key`); Loki keeps them as structured metadata.
3. **Metrics.** `kbot_messages_total` and `kbot_handler_duration_seconds` are recorded inside the span, so the
   SDK attaches the trace id as an **exemplar**; Prometheus stores it (`exemplar-storage`).
4. **Grafana** links them both ways:
   exemplar on a graph → trace · *Open trace* on a log line → trace · *Related logs* on a trace → logs.

| Log → trace | Metric (exemplar) → trace |
|---|---|
| ![log to trace](docs/img/log-to-trace.png) | ![exemplar to trace](docs/img/exemplar-to-trace.png) |

Instrumentation code: [`cmd/telemetry.go`](https://github.com/chumachenko-vy/kbot/blob/develop/cmd/telemetry.go),
[`cmd/kbot.go`](https://github.com/chumachenko-vy/kbot/blob/develop/cmd/kbot.go) (with unit tests).
The SDK is configured only with standard `OTEL_*` variables; without `OTEL_EXPORTER_OTLP_ENDPOINT`
export is disabled and the bot runs as before.

Bot metrics:

| Metric | Type | Labels |
|---|---|---|
| `kbot_messages_total` | counter | `command`, `status` |
| `kbot_handler_duration_seconds` | histogram | `command`, `status` |

`command` has a bounded set of values (`hello`, `/start`, `/version`, `unknown_command`, `other`):
free text never becomes a label.

## Repository layout

```
compose/                         local dev stand (docker compose)
k8s/
├── clusters/main/               entry point for the cluster: three Flux Kustomizations
├── infrastructure/controllers/  layer 1: cert-manager, OpenTelemetry Operator
├── monitoring/                  layer 2: Prometheus, Loki, Tempo, Grafana, Collector CR, Fluent Bit
│   └── dashboards/              Grafana dashboards as code (also used by compose)
└── monitoring-config/           layer 3: resources that need CRDs from layer 2 (ServiceMonitor)
docs/img/                        screenshots
```

## Kubernetes with Flux

### Layers

```mermaid
flowchart LR
  gr["GitRepository<br/>kbot-monitoring"] --> root["Kustomization<br/>kbot-monitoring"]
  root --> c["monitoring-controllers<br/>cert-manager → OTel Operator"]
  c -- dependsOn --> s["monitoring-stack<br/>Prometheus, Loki, Tempo, Grafana,<br/>Collector CR, Fluent Bit"]
  s -- dependsOn --> cfg["monitoring-config<br/>ServiceMonitor"]
```

Each layer waits until the previous one is Ready (`dependsOn` + `wait: true`). The order matters:
the `OpenTelemetryCollector` CR needs the operator's CRD (layer 1), and a `ServiceMonitor` needs the CRD
installed by kube-prometheus-stack (layer 2). With everything in one layer a fresh cluster would never
converge: Flux dry-runs the whole layer, the dry-run fails on the missing CRD, and the chart that would
install the CRD is never applied.

### Deploy

Prerequisites: a cluster bootstrapped with Flux (here: GKE `main`, Flux bootstrapped by Terraform from
[tf-gke-iac](https://github.com/chumachenko-vy/tf-gke-iac)).

Add one file to the Flux repository of the cluster (here `clusters/monitoring/kbot-monitoring.yaml` in the
private `flux-gitops` repo):

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: kbot-monitoring
  namespace: flux-system
spec:
  interval: 1m
  url: https://github.com/chumachenko-vy/kbot-monitoring
  ref:
    branch: main
  ignore: |
    /*
    !/k8s/
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: kbot-monitoring
  namespace: flux-system
spec:
  interval: 10m
  sourceRef:
    kind: GitRepository
    name: kbot-monitoring
  path: ./k8s/clusters/main
  prune: true
```

The bot itself is deployed by its own HelmRelease; telemetry is switched on with chart values:

```yaml
  values:
    otel:
      endpoint: http://otel-collector.monitoring.svc:4318
      environment: gke-main
```

### Verify

```bash
flux get kustomizations
flux get helmreleases -A
kubectl get pods -n monitoring -o wide          # one fluent-bit pod per node
kubectl get opentelemetrycollector -n monitoring
```

Grafana (admin password is generated by the chart):

```bash
kubectl get secret kube-prometheus-stack-grafana -n monitoring \
  -o jsonpath='{.data.admin-password}' | base64 -d; echo
kubectl port-forward -n monitoring svc/kube-prometheus-stack-grafana 13000:80
```

Open http://localhost:13000 → **Dashboards → kbot — observability**.

## Local dev with docker compose

```bash
cd compose
docker compose up -d                                 # stack only
cp .env.example .env                                 # TELE_TOKEN of a separate test bot
docker compose --profile kbot up -d --build          # stack + kbot built from ../../kbot
```

| What | URL |
|---|---|
| Grafana | http://localhost:3000 (anonymous admin, dev only) |
| Prometheus | http://localhost:9090 |
| Tempo API | http://localhost:3200 |
| OTLP gRPC / HTTP | localhost:4317 / localhost:4318 |

Locally Fluent Bit tails Docker's `json-file` logs; `labels: com.docker.compose.service` makes Docker write the
service name into every line, which becomes `service.name`. The dashboard is the same JSON file as in the cluster.

## Demo

**Dashboard** — golden signals of the bot, its logs and traces, and the health of the telemetry pipeline itself:

![dashboard](docs/img/dashboard.png)

**Logs of all nodes** — kubelet and containerd logs from journald, per node:

![pipeline](docs/img/pipeline.png)

**Flux** — all layers reconciled:

![flux](docs/img/flux.png)

## Design decisions

- **OTLP everywhere.** Prometheus 3 and Loki 3 accept OTLP natively; the old Collector `loki` exporter has been removed upstream.
- **Collector 0.167 naming.** Exporters are `otlp_grpc` / `otlp_http`; batching is configured in the exporter
  (`sending_queue.batch`) instead of the deprecated `batch` processor.
- **`k8sattributes` only for traces and metrics.** It matches the pod by the sender's IP; for logs the sender
  is Fluent Bit, so Kubernetes metadata for logs is added by Fluent Bit's `kubernetes` filter instead.
- **Counters start at zero.** Prometheus runs with `created-timestamp-zero-ingestion`: OTLP start timestamps
  produce a zero sample, so `rate()` sees the first increment of a new series.
- **Fluent Bit `log_level: warn`.** On `info` it logs every successful flush, collects those lines and ships
  them again — a self-sustaining loop.
- **Fluent Bit reads new files from the head** (`read_from_head` + `ignore_older: 1h`), otherwise logs written
  before the agent started are lost.
- **Explicit ServiceMonitor for the Collector.** The operator creates one only if the ServiceMonitor CRD
  existed when the operator started; the operator is installed before kube-prometheus-stack.
- **Storage on `pd-standard`.** PVCs use the `standard` class so they do not count against the project's
  `SSD_TOTAL_GB` quota already used by node disks.
- **Charts from `grafana-community`.** Grafana, Loki and Tempo charts moved from `grafana/helm-charts`
  (frozen) to `grafana-community/helm-charts`.
- **Base image from ECR Public.** CI pulls `golang` from `public.ecr.aws/docker/library` to avoid Docker Hub
  anonymous pull limits on shared GitHub runners.
