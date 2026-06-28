# 2026-otus-aiarch-lab_06

AI-ассистент для MDG — локальный AI-сервис для проверки дубликатов и семантического поиска материалов.

## Документация

| Документ | Описание |
|----------|----------|
| [docs/context.md](docs/context.md) | Бизнес-карточка задачи, требования, архитектурный стек |
| [docs/solution.md](docs/solution.md) | Требования для реализации бизнес-процесса |
| [docs/br.md](docs/br.md) | Бизнес-требования |
| [docs/api/openapi.yaml](docs/api/openapi.yaml) | OpenAPI спецификация API |
| [docs/data-pipeline-architecture.md](docs/data-pipeline-architecture.md) | Архитектура Data Pipeline (Bronze → Silver → Gold) |
| [docs/diagrams/data_pipeline_flow.md](docs/diagrams/data_pipeline_flow.md) | Mermaid-диаграммы пайплайна |

## Домашнее задание
Комплексное обеспечение качества: Тестирование, Безопасность и Наблюдаемость

## Цель:
спроектировать комплекс обеспечения качества AI-системы, включая безопасность, тестирование RAG и наблюдаемость с AI-метриками.


## Описание/Пошаговая инструкция выполнения домашнего задания:

### Шаги выполнения:


1. Security Layer: Добавьте на архитектурную схему компоненты защиты (PII Sanitizer - скрытие персональных данных перед отправкой в LLM, Guardrails - валидация ответов модели).

2. Testing Strategy: Опишите, как будете оценивать качество RAG (метрики Faithfulness, Answer Relevancy). Каким инструментом (Ragas, DeepEval)?

3. Observability: Спроектируйте дашборд для Grafana. Перечислите 4-5 ключевых графика (Golden Signals: Latency, Traffic, Errors, Saturation) + специфичные AI-метрики (Token usage, Average Cost per Request).

Формат сдачи:

Документ с описанием:

1. Схемы Security;
2. Плана тестирования;
3. Мокапа/Списка виджетов дашборда.

Вспомогательный материал:

Список OWASP Top 10 for LLM
Примеры дашбордов Grafana