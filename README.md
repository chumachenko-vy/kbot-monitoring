# kbot-monitoring

Observability-стек для Telegram-бота [kbot](https://github.com/chumachenko-vy/kbot):
**OpenTelemetry Collector · Prometheus · Fluent Bit · Grafana Loki · Grafana** (+ Tempo для трейсів).

> 🚧 Work in progress. Зараз готовий крок 1 — локальний стенд на docker-compose.

## Архітектура

```
kbot ──OTLP (metrics, traces)──► OTel Collector ──► Prometheus  (метрики)
  │                                    │      └───► Tempo       (трейси)
  └─stdout (JSON-лог з trace_id)       │
        ▼                              ▼
  Fluent Bit (на кожній ноді) ──OTLP──► Collector ──► Loki      (логи)

Grafana читає Prometheus + Loki + Tempo.
```

Ключова ідея: **усе йде через OTel Collector по OTLP**. Сховища (Prometheus 3, Loki 3)
приймають OTLP нативно, тож не потрібні ні застарілий `loki`-експортер, ні проміжні формати.

| Компонент | Версія | Роль |
|---|---|---|
| OpenTelemetry Collector (contrib) | 0.167.0 | приймає OTLP, обробляє, роздає по сховищах |
| Prometheus | 3.17.0 | метрики (OTLP-receiver + scrape) |
| Loki | 3.7.11 | логи (нативний OTLP, schema v13 / tsdb) |
| Fluent Bit | 5.2.2 | збір логів контейнерів, YAML-конфіг |
| Grafana | 13.4.0 | візуалізація |

## Крок 1 — локальний стенд (docker-compose)

```
compose/
├── docker-compose.yaml
├── otel-collector/config.yaml
├── prometheus/prometheus.yaml
├── loki/loki.yaml
├── fluent-bit/fluent-bit.yaml
└── grafana/provisioning/datasources/datasources.yaml
```

### Як течуть логи

1. Docker пише stdout кожного контейнера у `/var/lib/docker/containers/<id>/<id>-json.log`.
   Опція `labels: com.docker.compose.service` змушує його дописати назву сервісу в кожен рядок.
2. Fluent Bit читає ці файли (`tail` + парсер `docker`), робить з назви сервісу атрибут `service.name`
   і шле OTLP у Collector.
3. Collector обрізає `\n` у кінці рядка (`transform`), переносить `service.name` на рівень resource
   (`groupbyattrs`) і відправляє в Loki на `/otlp`.
4. Loki робить з `service.name` індекс-лейбл `service_name`.

### Як течуть метрики

- **Push:** Collector → `otlp_http` → Prometheus `/api/v1/otlp` (прапорець `--web.enable-otlp-receiver`).
  Цим шляхом підуть метрики kbot на кроці 2.
- **Pull:** Prometheus скрейпить власні метрики Collector-а (`collector:8888`).

### Запуск

```bash
cd compose
docker compose up -d
docker compose ps
```

| Що | Адреса |
|---|---|
| Grafana | http://localhost:3000 (без логіна) |
| Prometheus | http://localhost:9090 |
| OTLP gRPC / HTTP | localhost:4317 / localhost:4318 |

### Перевірка

1. Prometheus → **Status → Targets**: `otel-collector` і `prometheus` у стані UP.
2. Grafana → **Explore → Loki**: `{service_name="loki"}` показує логи контейнера Loki.
   **Drilldown → Logs** показує всі сервіси стенду.
3. Grafana → **Explore → Prometheus**: `rate(otelcol_receiver_accepted_log_records[1m])` —
   скільки лог-записів за секунду приймає Collector.

### Зупинка

```bash
docker compose down        # зупинити
docker compose down -v     # зупинити і видалити дані
```
