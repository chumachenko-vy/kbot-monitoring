# kbot-monitoring

Observability-стек для Telegram-бота [kbot](https://github.com/chumachenko-vy/kbot):
**OpenTelemetry Collector · Prometheus · Fluent Bit · Grafana Loki · Grafana** (+ Tempo для трейсів).

> 🚧 Work in progress. Готово: локальний стенд на docker-compose (крок 1) і наскрізний TraceID для kbot (крок 2).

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
| Grafana Tempo | 3.1.2 | трейси (монолітний режим, без Kafka) |
| Grafana | 13.4.0 | візуалізація і кореляції між сигналами |

## Крок 1 — локальний стенд (docker-compose)

```
compose/
├── docker-compose.yaml
├── otel-collector/config.yaml
├── prometheus/prometheus.yaml
├── loki/loki.yaml
├── fluent-bit/fluent-bit.yaml
├── tempo/tempo.yaml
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

## Крок 2 — інструментування kbot і наскрізний TraceID

Код інструментування — у репозиторії [kbot](https://github.com/chumachenko-vy/kbot)
(`cmd/telemetry.go`, `cmd/kbot.go`). Бот налаштовується лише стандартними змінними
`OTEL_*`; без `OTEL_EXPORTER_OTLP_ENDPOINT` експорт вимкнено і бот працює як раніше.

| Сигнал | Що саме | Куди |
|---|---|---|
| Traces | span `telegram <command>` на кожне повідомлення + дочірній `telegram sendMessage` | OTLP → Collector → Tempo |
| Metrics | `kbot_messages_total{command,status}`, `kbot_handler_duration_seconds` (histogram) | OTLP → Collector → Prometheus |
| Logs | JSON (slog) у stdout з полями `trace_id`, `span_id` | Docker → Fluent Bit → Collector → Loki |

### Як один trace_id проходить через усі сигнали

1. Middleware бота відкриває span. Його `trace_id` бачать і логер, і метрики.
2. **Лог:** slog-обгортка `traceHandler` дописує `trace_id`/`span_id` у кожен JSON-рядок.
   Fluent Bit розбирає JSON і кладе їх у стандартні поля OTLP-запису
   (`logs_trace_id_message_key`), Loki зберігає їх як structured metadata.
3. **Метрика:** вимір, записаний усередині span-а, несе `trace_id` як **exemplar**
   (Prometheus запущено з `--enable-feature=exemplar-storage`).
4. **Grafana** зшиває все це (`grafana/provisioning/datasources`):
   exemplar на графіку → трейс у Tempo; кнопка *Open trace* у лозі → трейс;
   зі спана в Tempo → усі логи цього трейсу в Loki.

### Запуск разом з ботом

Репозиторії `kbot` і `kbot-monitoring` мають лежати поруч (або задай `KBOT_SRC`).

```bash
cd compose
cp .env.example .env
docker compose --profile kbot up -d --build
```

У `.env` — токен **окремого тестового бота**: той самий токен в двох місцях дає Telegram 409 Conflict.

### Перевірка

Напиши боту `hello`, потім:

- **Explore → Loki:** `{service_name="kbot"}` → розгорни рядок → *Open trace*.
- **Explore → Tempo:** трейс з двох спанів; *Logs for this span* повертає в Loki.
- **Explore → Prometheus:** `sum by (command) (rate(kbot_messages_total[5m]))`, увімкни *Exemplars* → точка веде на трейс.

### Зупинка

```bash
docker compose down        # зупинити
docker compose down -v     # зупинити і видалити дані
```
