## Диаграмма потока данных: MDG Data Pipeline (с Security)

```mermaid
flowchart TD
    subgraph Sources["Источники данных"]
        ERP["ERP System<br/>(oData API)"]
    end

    subgraph Security["Security"]
        Vault["HashiCorp Vault<br/>Секреты ETL"]
        DLP["DLP Scan<br/>Проверка утечек"]
    end

    subgraph Orchestration["Оркестрация"]
        Airflow["Apache Airflow<br/>DAG: mdg_etl_pipeline<br/>schedule: */15 * * * *"]
    end

    subgraph ETL["Python ETL Worker"]
        direction TB
        Extract["Extract<br/>oData Polling<br/>$filter=LastModified"]
        Validate["Validate<br/>Проверка схемы"]
        Silver["Silver Transform<br/>Очистка текста<br/>Нормализация<br/>Дедупликация"]
        Gold["Gold Transform<br/>Генерация эмбеддингов<br/>Обогащение метаданными"]
    end

    subgraph Storage["Хранилища данных"]
        direction TB
        subgraph PostgreSQL["PostgreSQL"]
            Bronze[("bronze.materials_raw<br/>Сырые JSONB данные")]
            Silver_Table[("silver.materials<br/>Очищенные данные")]
            Gold_Table[("gold.materials_enriched<br/>Данные + эмбеддинги")]
        end
        Qdrant[("Qdrant<br/>materials<br/>Векторы + payload")]
        Redis[("Redis<br/>search cache<br/>embedding cache<br/>etl state")]
    end

    subgraph Consumers["Потребители"]
        AI_Service["AI Service<br/>(FastAPI)<br/>POST /api/v1/ai/get_duplicates"]
        Admin["Admin Panel<br/>(Thymeleaf)<br/>Мониторинг ETL"]
    end

    subgraph Serving["Model Serving"]
        vLLM["vLLM / TGI<br/>Qwen Embedding<br/>Qwen LLM"]
    end

    subgraph Monitoring["Мониторинг"]
        Prometheus["Prometheus<br/>ETL metrics"]
        Grafana["Grafana<br/>Dashboard"]
    end

    ERP -->|"HTTP oData<br/>JSON"| Airflow
    Airflow -->|"trigger"| Extract
    Extract -->|"сырые записи"| Validate
    Validate -->|"валидные"| Silver
    Validate -->|"ошибки → лог"| Bronze
    Extract -->|"сырые JSONB"| Bronze
    Bronze -->|"чтение"| Silver
    Silver -->|"очищенные данные"| Silver_Table
    Silver_Table -->|"чтение"| Gold
    Gold -->|"текст для эмбеддинга"| vLLM
    vLLM -->|"вектор [1024]"| Gold
    Gold -->|"обогащённые данные"| Gold_Table
    Gold -->|"upsert vectors"| DLP
    DLP -->|"clean vectors"| Qdrant
    Gold_Table -->|"чтение"| AI_Service
    Qdrant -->|"vector search"| AI_Service
    Redis -->|"кэш поиска"| AI_Service
    AI_Service -->|"SET search:*"| Redis
    Gold_Table -->|"ETL статус"| Admin
    Airflow -->|"DAG metrics"| Prometheus
    Prometheus --> Grafana
    Vault -.->|"erp_credentials"| Extract
    Vault -.->|"db_password"| Silver
    Vault -.->|"qdrant_api_key"| Gold

    style Sources fill:#fff3e0,stroke:#e65100
    style Security fill:#fff9c4,stroke:#f57f17
    style Orchestration fill:#fff3e0,stroke:#e65100
    style ETL fill:#f3e5f5,stroke:#4a148c
    style Storage fill:#e1f5fe,stroke:#01579b
    style Consumers fill:#e8f5e9,stroke:#2e7d32
    style Serving fill:#fce4ec,stroke:#c62828
    style Monitoring fill:#f5f5f5,stroke:#616161
```

## Диаграмма последовательности: ETL Pipeline Execution (с Security)

```mermaid
sequenceDiagram
    autonumber
    participant Scheduler as Airflow Scheduler
    participant DAG as DAG: mdg_etl_pipeline
    participant Vault as HashiCorp Vault
    participant Extract as ETL: Extract
    participant ERP as ERP System
    participant Bronze as PostgreSQL: bronze
    participant Silver as ETL: Silver Transform
    participant SilverDB as PostgreSQL: silver
    participant Gold as ETL: Gold Transform
    participant Model as Model Serving
    participant DLP as DLP Scan
    participant GoldDB as PostgreSQL: gold
    participant Qdrant as Qdrant
    participant Redis as Redis
    participant AI as AI Service

    Scheduler->>DAG: Trigger (cron */15 * * * *)

    rect rgb(255, 249, 196)
        Note over DAG,Vault: Этап 0 — Vault: Получение секретов
        DAG->>Vault: GET /secret/etl/erp_credentials
        Vault-->>DAG: oData username/password
        DAG->>Vault: GET /secret/etl/db_password
        Vault-->>DAG: PostgreSQL password
    end
    
    rect rgb(255, 248, 240)
        Note over DAG,ERP: Этап 1 — Extract
        DAG->>Extract: Запуск extract_from_erp
        Extract->>ERP: GET /Materials?$filter=LastModified gt ...
        ERP-->>Extract: JSON с материалами
        Extract->>Bronze: INSERT INTO bronze.materials_raw
        Bronze-->>Extract: OK
    end

    rect rgb(240, 255, 240)
        Note over DAG,SilverDB: Этап 2 — Silver Transform
        DAG->>Silver: Запуск transform_silver
        Silver->>Bronze: SELECT * FROM bronze.materials_raw
        Bronze-->>Silver: Сырые данные
        Silver->>Silver: Очистка текста, нормализация
        Silver->>SilverDB: UPSERT INTO silver.materials
        SilverDB-->>Silver: OK
    end

    rect rgb(230, 230, 250)
        Note over DAG,Qdrant: Этап 3 — Gold Transform + DLP + Load
        DAG->>Gold: Запуск transform_gold
        Gold->>SilverDB: SELECT * FROM silver.materials
        SilverDB-->>Gold: Очищенные данные
        
        loop Для каждого материала
            Gold->>Model: POST /embeddings (search_text)
            Model-->>Gold: vector [1024]
        end
        
        Gold->>GoldDB: UPSERT INTO gold.materials_enriched
        GoldDB-->>Gold: OK

        rect rgb(255, 240, 240)
            Note over Gold,DLP: DLP Scan: Проверка данных перед загрузкой
            Gold->>DLP: Проверка vectors + payload на утечки
            alt DLP обнаружил проблему
                DLP-->>Gold: BLOCKED (sensitive data detected)
                Gold->>DLP: Логирование, алерт
            else DLP OK
                DLP-->>Gold: CLEAN
            end
        end

        Gold->>Qdrant: UPSERT points (id, vector, payload)
        Qdrant-->>Gold: OK
    end

    rect rgb(255, 255, 224)
        Note over DAG,Redis: Этап 4 — Cache Invalidation
        DAG->>Redis: DEL search:*
        Redis-->>DAG: OK
        DAG->>Redis: SET etl:last_sync = NOW()
    end

    DAG-->>Scheduler: DAG Completed
    Scheduler->>AI: Уведомление (через метрики)
```

## Диаграмма слоёв данных: Medallion Architecture

```mermaid
flowchart LR
    subgraph Bronze["Bronze (Raw)"]
        B1["Сырые JSONB данные<br/>из ERP oData"]
        B2["Без трансформаций<br/>Полная трекируемость"]
        B3["source_batch_id<br/>loaded_at"]
    end

    subgraph Silver["Silver (Cleansed)"]
        S1["Очищенный текст<br/>HTML → plain text"]
        S2["Нормализация<br/>единиц измерения"]
        S3["Дедупликация<br/>по erp_material_id"]
        S4["Валидация<br/>обязательных полей"]
    end

    subgraph Gold["Gold (Features + Embeddings)"]
        G1["search_text =<br/>name + desc + category"]
        G2["Эмбеддинг [1024]<br/>через Qwen"]
        G3["Обогащение<br/>метаданными"]
    end

    subgraph Consumers["Потребители"]
        C1["AI Service<br/>vector search"]
        C2["Admin Panel<br/>ETL мониторинг"]
        C3["Cache<br/>Redis"]
    end

    Bronze -->|"Extract + Load"| Silver
    Silver -->|"Transform + Embed"| Gold
    Gold --> C1
    Gold --> C2
    Gold --> C3

    style Bronze fill:#e1f5fe,stroke:#01579b
    style Silver fill:#f3e5f5,stroke:#4a148c
    style Gold fill:#fff9c4,stroke:#f57f17
    style Consumers fill:#e8f5e9,stroke:#2e7d32
```

## Диаграмма состояний ETL Pipeline (с Security)

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> FetchingSecrets : DAG Trigger
    FetchingSecrets --> Extracting : Secrets Loaded
    FetchingSecrets --> Failed : Vault Error
    Extracting --> LoadingBronze : Data Received
    Extracting --> Failed : Error
    LoadingBronze --> TransformingSilver : Bronze Loaded
    LoadingBronze --> Failed : Error
    TransformingSilver --> TransformingGold : Silver Ready
    TransformingSilver --> Failed : Error
    TransformingGold --> ScanningDLP : Gold Ready
    TransformingGold --> Failed : Error
    ScanningDLP --> LoadingQdrant : DLP Clean
    ScanningDLP --> Failed : DLP Blocked
    LoadingQdrant --> InvalidatingCache : Qdrant Updated
    LoadingQdrant --> Failed : Error
    InvalidatingCache --> Success : Cache Invalidated
    InvalidatingCache --> Failed : Error
    Failed --> Retrying : Retry (max 3)
    Retrying --> FetchingSecrets : Retry
    Retrying --> Failed : Max Retries
    Success --> Idle
    Failed --> Idle : Alert Sent

    state FetchingSecrets {
        [*] --> GetERPCredentials
        GetERPCredentials --> GetDBPassword
    }

    state Extracting {
        [*] --> PollingERP
        PollingERP --> ParsingJSON
    }

    state TransformingSilver {
        [*] --> CleaningText
        CleaningText --> Normalizing
        Normalizing --> Deduplicating
    }

    state TransformingGold {
        [*] --> GeneratingEmbeddings
        GeneratingEmbeddings --> EnrichingMetadata
    }

    state ScanningDLP {
        [*] --> CheckVectors
        CheckVectors --> CheckPayload
    }
```
