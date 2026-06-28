# Архитектура Data Pipeline для MDG AI Assistant

## 1. Введение и бизнес-цель

### Проблема
ERP-система для управления мастер-данными материалов (MDG) не поддерживает векторный поиск. AI-сервис для проверки дубликатов и семантического поиска требует актуальных данных материалов в PostgreSQL и Qdrant.

### Бизнес-цель
Обеспечить регулярную синхронизацию данных материалов из ERP в хранилища AI-сервиса с задержкой не более 15 минут.

### Ограничения
- Все компоненты разворачиваются on-prem в Kubernetes
- Запрещена передача данных во внешние облака и публичные API
- Интеграция с ERP — через штатный oData-интерфейс, без модификации ядра системы
- Частота обновления данных — не реже 1 раза в 15 минут

## 2. Обзор архитектуры

```mermaid
flowchart TD
    subgraph Sources["Источники данных"]
        ERP["ERP System<br/>(oData API)"]
    end

    subgraph Orchestration["Оркестрация"]
        Airflow["Apache Airflow<br/>(DAG: mdg_etl_pipeline)"]
    end

    subgraph ETL["Python ETL Worker"]
        Extract["Extract<br/>oData Polling"]
        Silver["Silver Transform<br/>Очистка, нормализация"]
        Gold["Gold Transform<br/>Эмбеддинги, обогащение"]
    end

    subgraph Storage["Хранилища данных"]
        PG_Bronze[("PostgreSQL<br/>schema: bronze")]
        PG_Silver[("PostgreSQL<br/>schema: silver")]
        PG_Gold[("PostgreSQL<br/>schema: gold")]
        Qdrant[("Qdrant<br/>materials")]
        Redis[("Redis<br/>cache")]
    end

    subgraph Consumers["Потребители"]
        AI_Service["AI Service<br/>(FastAPI)"]
        Admin["Admin Panel<br/>(Thymeleaf)"]
    end

    subgraph Serving["Model Serving"]
        vLLM["vLLM / TGI<br/>(Qwen)"]
    end

    ERP -->|oData HTTP| Airflow
    Airflow -->|trigger| Extract
    Extract -->|raw data| PG_Bronze
    PG_Bronze --> Silver
    Silver -->|cleaned data| PG_Silver
    PG_Silver --> Gold
    Gold -->|embeddings| vLLM
    vLLM -->|vectors| Gold
    Gold -->|enriched data| PG_Gold
    Gold -->|upsert vectors| Qdrant
    PG_Gold --> AI_Service
    Qdrant --> AI_Service
    Redis --> AI_Service
    AI_Service -->|invalidate cache| Redis
    PG_Gold --> Admin

    classDef storage fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef orchestration fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef etl fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    class PG_Bronze,PG_Silver,PG_Gold,Qdrant,Redis storage
    class Airflow orchestration
    class Extract,Silver,Gold etl
```

## 3. Источники данных

### ERP oData API
- **Протокол:** HTTP/HTTPS (oData v4)
- **Формат ответа:** JSON
- **Аутентификация:** Basic Auth / OAuth2 (через HashiCorp Vault)
- **Эндпоинты:**
  - `GET /Materials` — справочник материалов
  - `GET /MaterialCategories` — справочник категорий
  - `GET /UnitsOfMeasure` — единицы измерения
- **Инкрементальная загрузка:** фильтр `$filter=LastModifiedDateTime gt datetime'{timestamp}'`
- **Частота:** каждые 15 минут

### Ожидаемая структура данных (ERP)

| Поле | Тип | Описание |
|------|-----|----------|
| MaterialId | string | Уникальный идентификатор материала |
| MaterialName | string | Наименование материала |
| Description | string | Описание материала |
| CategoryId | string | Идентификатор категории |
| CategoryName | string | Наименование категории |
| UnitOfMeasure | string | Единица измерения |
| MaterialType | string | Тип материала |
| Status | string | Статус (active/inactive) |
| LastModifiedDateTime | datetime | Дата последнего изменения |

## 4. Медальонная архитектура в PostgreSQL

Данные хранятся в разных схемах PostgreSQL, имитируя медальонную архитектуру (Bronze → Silver → Gold).

### 4.1 Bronze (Raw) — Схема `bronze`

**Назначение:** Хранение сырых данных из ERP без трансформаций.

**Таблицы:**
- `materials_raw` — сырые данные материалов (JSONB payload)
- `categories_raw` — сырые данные категорий
- `uom_raw` — сырые данные единиц измерения

**Процесс загрузки:**
1. ETL Worker получает данные из ERP oData
2. Записывает каждый Record как JSONB в `bronze.materials_raw`
3. Сохраняет `source_batch_id` для трекинга партий

### 4.2 Silver (Cleansed) — Схема `silver`

**Назначение:** Очищенные и нормализованные данные.

**Таблицы:**
- `materials` — очищенные материалы (уникальность по `erp_material_id`)
- `categories` — справочник категорий
- `units_of_measure` — единицы измерения

**Трансформации:**
1. **Очистка текста:** удаление HTML-тегов, специальных символов, приведение к нижнему регистру
2. **Нормализация:** приведение единиц измерения к стандартным кодам
3. **Дедупликация:** уникальность по `erp_material_id`
4. **Валидация:** проверка обязательных полей, фильтрация записей с ошибками
5. **Категоризация:** приведение категорий к справочнику

### 4.3 Gold (Features + Embeddings) — Схема `gold`

**Назначение:** Обогащённые данные с эмбеддингами для векторного поиска.

**Таблицы:**
- `materials_enriched` — материалы с эмбеддингами (VECTOR(1024) для Qwen)

**Трансформации:**
1. **Формирование search_text:** конкатенация `material_name` + `description` + `category_name`
2. **Генерация эмбеддингов:** вызов Model Serving (vLLM/TGI + Qwen embedding model)
3. **Обогащение метаданными:** добавление category_name, unit_of_measure из справочников
4. **Сохранение векторов:** upsert в PostgreSQL (`gold.materials_enriched`) и Qdrant

## 5. ETL-процесс (Python)

### 5.1 Стек технологий

| Компонент | Технология | Назначение |
|-----------|------------|------------|
| ETL Framework | Python 3.11+ | Язык выполнения |
| Обработка данных | Polars | Быстрые трансформации (быстрее Pandas в 5-10x) |
| HTTP клиент | httpx | Асинхронные запросы к oData API |
| PostgreSQL | psycopg2 + SQLAlchemy | Загрузка данных в PG |
| Qdrant | qdrant-client | Управление векторной БД |
| Векторы | numpy | Работа с эмбеддингами |
| Конфигурация | pydantic-settings | Управление настройками |
| Логирование | structlog | Структурированное логирование |
| Тесты | pytest | Юнит-тесты |

### 5.2 Этапы ETL

| Этап | Описание | Вход | Выход |
|------|----------|------|-------|
| Extract | Получение данных из ERP oData API с фильтром по LastModifiedDateTime | ERP API | Сырые JSON-записи |
| Load Bronze | Запись сырых данных в PostgreSQL | JSON-записи | `bronze.materials_raw` |
| Transform Silver | Очистка, нормализация, дедупликация | `bronze.materials_raw` | `silver.materials` |
| Transform Gold | Формирование search_text, генерация эмбеддингов | `silver.materials` | `gold.materials_enriched` |
| Load Qdrant | Upsert векторов в Qdrant | `gold.materials_enriched` | Qdrant collection |
| Invalidate Cache | Очистка кэша Redis | — | Redis cache invalidated |

## 6. Оркестрация (Apache Airflow)

### 6.1 DAG: `mdg_etl_pipeline`

- **Расписание:** `*/15 * * * *` (каждые 15 минут)
- **Стратегия:** `catchup=False`, `max_active_runs=1`
- **Retry:** 3 попытки с exponential backoff

**Задачи (tasks):**
1. `extract_from_erp` — извлечение данных из ERP
2. `load_bronze` — загрузка в Bronze слой
3. `transform_silver` — трансформация в Silver слой
4. `transform_gold` — трансформация в Gold слой + эмбеддинги
5. `load_qdrant` — загрузка векторов в Qdrant
6. `invalidate_cache` — очистка кэша Redis

**Порядок выполнения:**
```
extract_from_erp → load_bronze → transform_silver → transform_gold → load_qdrant → invalidate_cache
```

### 6.2 Мониторинг ETL

- **ETL Lag:** метрика времени между `loaded_at` в bronze и текущим временем
- **Batch Size:** количество обработанных записей за цикл
- **Error Rate:** количество ошибок на этапах
- **Pipeline Duration:** общее время выполнения DAG

## 7. Хранилища данных

### 7.1 PostgreSQL

| Схема | Назначение | Таблицы |
|-------|------------|---------|
| `bronze` | Сырые данные из ERP | `materials_raw`, `categories_raw`, `uom_raw` |
| `silver` | Очищенные данные | `materials`, `categories`, `units_of_measure` |
| `gold` | Обогащённые данные | `materials_enriched` |
| `public` | Операционные данные | `query_logs`, `etl_state`, `cache_metadata` |

### 7.2 Qdrant

- **Коллекция:** `materials`
- **Размер вектора:** 1024 (Qwen embedding dimension)
- **Расстояние:** Cosine
- **Payload:** `material_id`, `material_name`, `category_name`, `material_type`

### 7.3 Redis

| Ключ | TTL | Назначение |
|------|-----|------------|
| `search:{hash(query+filters)}` | 15 мин | Кэш результатов поиска |
| `embedding:{material_id}` | 60 мин | Кэш эмбеддингов |
| `etl:last_sync` | — | Время последней успешной синхронизации |
| `etl:batch_id` | — | ID текущей партии |
