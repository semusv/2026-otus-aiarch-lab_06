# Observability Dashboard

## Обзор

Grafana-дашборд для мониторинга AI-системы MDG Assistant. Основан на Golden Signals (Google SRE) и AI-специфичных метриках.

## Golden Signals

### 1. Latency — Время отклика

| Панель | Тип | PromQL |
|--------|-----|--------|
| Request Latency (p50/p95/p99) | Time series | `histogram_quantile(0.50, rate(ai_service_request_duration_seconds_bucket[5m]))` |
| LLM Latency (p50/p95/p99) | Time series | `histogram_quantile(0.50, rate(llm_inference_duration_seconds_bucket[5m]))` |
| Embedding Latency | Time series | `histogram_quantile(0.50, rate(embedding_duration_seconds_bucket[5m]))` |

> В таблице приведён пример для p50; для p95 и p99 используются соответствующие значения квантилей (0.95, 0.99).

### 2. Traffic — Трафик

| Панель | Тип | PromQL |
|--------|-----|--------|
| Request Rate (RPS) | Time series | `sum(rate(ai_service_request_total[5m]))` |
| Requests by Status | Stacked area | `sum by (status) (rate(ai_service_request_total[5m]))` |
| Cache Hit Rate | Gauge | `sum(rate(ai_service_request_total{status="cache_hit"}[5m])) / sum(rate(ai_service_request_total[5m]))` |

### 3. Errors — Ошибки

| Панель | Тип | PromQL |
|--------|-----|--------|
| Error Rate | Time series | `sum(rate(ai_service_request_total{status=~"5xx|degraded|empty"}[5m])) / sum(rate(ai_service_request_total[5m]))` |
| Errors by Type | Pie chart | `sum by (error_type) (rate(ai_service_errors_total[5m]))` |
| Degraded Responses | Time series | `sum(rate(ai_service_request_total{status="degraded"}[5m]))` |

### 4. Saturation — Нагрузка

| Панель | Тип | PromQL |
|--------|-----|--------|
| CPU Usage | Time series, % of CPU Limit | `sum(rate(container_cpu_usage_seconds_total{container="ai-service"}[5m])) / machine_cpu_cores` |
| Memory Usage | Time series | `container_memory_usage_bytes{container="ai-service"} / container_spec_memory_limit_bytes` |
| GPU Utilization | Time series | `nvidia_gpu_utilization{pod=~"model-serving.*"}` |

## AI-специфичные метрики

| # | Панель | Тип | Описание | PromQL |
|---|--------|-----|----------|--------|
| 1 | **Token Usage** | Stacked area | Количество токенов в/из LLM за период | `sum by (direction) (rate(llm_tokens_total[5m]))` |
| 2 | **Average Cost per Request** | Gauge | Стоимость запроса в $ | `sum(rate(llm_cost_dollars_total[5m])) / sum(rate(ai_service_request_total[5m]))` |
| 3 | **LLM Degradation Rate** | Time series | Доля запросов с degraded-ответами | `sum(rate(ai_service_request_total{status="degraded"}[5m])) / sum(rate(ai_service_request_total[5m]))` |
| 4 | **Faithfulness Score** | Time series | Средний Faithfulness по метрикам Ragas | `avg(ragas_faithfulness_score)` |

## ETL Pipeline метрики

| Панель | Тип | PromQL |
|--------|-----|--------|
| Pipeline Duration by Stage | Stacked bar | `sum by (stage) (etl_stage_duration_seconds)` |
| Data Freshness (lag) | Gauge | `etl_last_sync_timestamp - etl_last_success_timestamp` |
| Batch Size | Time series | `etl_batch_size` |
| ETL Error Rate | Time series | `sum(rate(etl_errors_total[5m]))` |

## Таблица виджетов

| # | Row | Панель | Тип | Высота | PromQL / Источник |
|---|-----|--------|-----|--------|-------------------|
| 1 | Golden Signals | Request Latency (p50/p95/p99) | Time series | 200 | `histogram_quantile(...)` |
| 2 | Golden Signals | Request Rate (RPS) | Time series | 200 | `sum(rate(ai_service_request_total[5m]))` |
| 3 | Golden Signals | Error Rate | Time series | 200 | `sum(rate(...{status=~"5xx\|degraded\|empty"}[5m]))` |
| 4 | Golden Signals | CPU / Memory / GPU | Time series | 200 | `rate(container_cpu_...)` |
| 5 | AI Metrics | Token Usage (in/out) | Stacked area | 200 | `sum by (direction) (rate(llm_tokens_total[5m]))` |
| 6 | AI Metrics | Average Cost per Request | Stat | 100 | `sum(rate(llm_cost_dollars_total[5m])) / sum(rate(...))` |
| 7 | AI Metrics | LLM Degradation Rate | Gauge | 100 | `sum(rate(...{status="degraded"}[5m])) / sum(rate(...))` |
| 8 | AI Metrics | Faithfulness Score | Time series | 200 | `avg(ragas_faithfulness_score)` |
| 9 | ETL Pipeline | Pipeline Duration by Stage | Stacked bar | 200 | `sum by (stage) (etl_stage_duration_seconds)` |
| 10 | ETL Pipeline | Data Freshness | Stat | 100 | `etl_last_sync_timestamp - etl_last_success_timestamp` |
| 11 | ETL Pipeline | Batch Size | Time series | 200 | `etl_batch_size` |
| 12 | ETL Pipeline | ETL Error Rate | Time series | 200 | `sum(rate(etl_errors_total[5m]))` |
| 13 | Security | PII Masked Total | Stat | 100 | `sum(security_pii_masked_total)` |
| 14 | Security | Guardrail Blocked | Stat | 100 | `sum(security_guardrail_blocked_total)` |
| 15 | Security | DLP Triggered | Stat | 100 | `sum(security_dlp_triggered_total)` |

## Схема дашборда

```
┌─────────────────────────────────────────────────────────────────┐
│  MDG AI Assistant — Production Dashboard                        │
├─────────────────────────────┬───────────────────────────────────┤
│  Row 1: Golden Signals                                          │
│  ┌───────────────────┐ ┌───────────────────┐ ┌───────────────┐ │
│  │ Request Latency   │ │ Request Rate      │ │ Error Rate    │ │
│  │ p50/p95/p99       │ │ RPS               │ │ 5xx/degraded  │ │
│  └───────────────────┘ └───────────────────┘ └───────────────┘ │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │ CPU / Memory / GPU Saturation                               ││
│  └─────────────────────────────────────────────────────────────┘│
├─────────────────────────────┬───────────────────────────────────┤
│  Row 2: AI Metrics                                           │
│  ┌───────────────────┐ ┌───────────┐ ┌───────────┐            │
│  │ Token Usage       │ │ Avg Cost  │ │ Degraded  │            │
│  │ in/out stacked    │ │ per Req $ │ │ Rate %    │            │
│  └───────────────────┘ └───────────┘ └───────────┘            │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │ Faithfulness Score (Ragas)                                  ││
│  └─────────────────────────────────────────────────────────────┘│
├─────────────────────────────┬───────────────────────────────────┤
│  Row 3: ETL Pipeline                                        │
│  ┌───────────────────┐ ┌───────────┐ ┌───────────────────────┐│
│  │ Stage Duration    │ │ Freshness │ │ Batch Size            ││
│  │ Extract/Silver/   │ │ Last Sync │ │ Records per batch     ││
│  │ Gold/Qdrant       │ │           │ │                       ││
│  └───────────────────┘ └───────────┘ └───────────────────────┘│
├─────────────────────────────┬───────────────────────────────────┤
│  Row 4: Security                                              │
│  ┌───────────┐ ┌───────────┐ ┌───────────┐                    │
│  │ PII Masked│ │ Guardrail │ │ DLP       │                    │
│  │ Total     │ │ Blocked   │ │ Triggered │                    │
│  └───────────┘ └───────────┘ └───────────┘                    │
└─────────────────────────────┴───────────────────────────────────┘
```

## Алерты

| Алерт | Условие | Severity | Действие |
|-------|---------|----------|----------|
| High Latency | p95 > 5s (5 min) | Warning | Slack notification |
| High Error Rate | Error rate > 5% (5 min) | Critical | PagerDuty |
| ETL Lag | Freshness > 15 min | Warning | Slack notification |
| GPU Overload | GPU util > 90% (10 min) | Warning | Slack notification |
| DLP Triggered | DLP triggered > 0 | Critical | PagerDuty + Block |
| Vault Unavailable | Vault errors > 0 (1 min) | Critical | PagerDuty |
| High Guardrail Block Rate | `rate(security_guardrail_blocked_total[5m]) > 10` | Warning | Slack notification |

## Существующие метрики

Метрики, уже определённые в архитектуре (docs/context.md):

| Метрика | Описание |
|---------|----------|
| `metrics_request_total{status=ok\|cache_hit\|degraded\|empty}` | Общий счётчик запросов |
| `audit.query_logs` (PostgreSQL) | Логи запросов в БД |

## Источники данных

| Источник | Назначение | Port |
|----------|------------|------|
| Prometheus | Сбор метрик AI Service, ETL, Model Serving | 9090 |
| PostgreSQL | Audit logs, ETL state | 5432 |
| Langfuse | LLM tracing, evaluation results | 3000 |
| MLflow | Experiment tracking, metrics | 5001 |
