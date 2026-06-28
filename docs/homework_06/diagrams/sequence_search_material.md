## Диаграмма последовательности (с Security)

```mermaid
sequenceDiagram
    autonumber
    actor Operator as Пользователь НСИ
    participant FE as ERP System
    participant GW as Gateway
    participant RH as AI Service: Request Handler
    participant PII_IN as PII Sanitizer (input)
    participant GUARD_IN as Input Guardrail
    participant CM as AI Service: Cache Manager
    participant Cache as Cache (Redis)
    participant SO as AI Service: Search Orchestrator
    participant Model as Model Serving (vLLM/TGI)
    participant VDB as Vector DB (Qdrant)
    participant LLM_RB as AI Service: LLM & Response Builder
    participant GUARD_OUT as Output Guardrail
    participant DLP as DLP Check
    participant PII_OUT as PII Unmask (output)
    participant Audit as AI Service: Audit & Metrics
    participant SQLDB as SQL DB (PostgreSQL)
    participant Prom as Prometheus

    Operator->>FE: Вводит описание материала
    FE->>GW: POST /api/v1/ai/get_duplicates
    Note right of GW: X-Idempotency-Key, traceId
    GW->>RH: Маршрутизация + аутентификация

    Note over RH,Cache: Шаг 1 — Проверка кэша
    RH->>CM: Проверка кэша (hash запроса)
    CM->>Cache: GET hash(query + filters)
    alt Cache HIT
        Cache-->>CM: Кэшированный результат
        CM-->>RH: Результат из кэша
        RH->>Audit: Логирование (cache hit)
        Audit->>SQLDB: INSERT query_log
        Audit->>Prom: metrics_request_total{status=cache_hit}
        RH-->>GW: 200 OK (from cache)
        GW-->>FE: Рекомендации
        FE-->>Operator: Отображение результатов
    else Cache MISS
        Cache-->>CM: null
        CM-->>RH: Кэш пуст

        rect rgb(255, 248, 240)
            Note over RH,SO: Шаг 2 — Security: PII Sanitize + Input Guardrail
            RH->>PII_IN: Маскировка PII в запросе
            PII_IN->>PII_IN: Presidio: Email, Phone, Person → плейсхолдеры
            PII_IN-->>RH: Чистый запрос + pii_map
            RH->>GUARD_IN: Валидация промпта
            alt Guardrail заблокировал
                GUARD_OUT-->>RH: BLOCKED (prompt injection / domain violation)
                RH->>Audit: Логирование (blocked)
                Audit->>Prom: security_guardrail_blocked_total++
                RH-->>GW: 403 Forbidden
            else Guardrail пропустил
                GUARD_IN-->>RH: OK (промпт безопасен)
            end
        end

        rect rgb(240, 255, 240)
            Note over SO,VDB: Шаг 3 — Эмбеддинг + Векторный поиск + Ранжирование
            SO->>Model: Запрос эмбеддинга (Qwen embedding)
            Model-->>SO: Вектор запроса
            SO->>VDB: Search(vector, top_k, threshold)
            VDB-->>SO: Кандидаты [id, score, payload]
        end

        alt Qdrant вернул пустой результат
            rect rgb(255, 200, 200)
                Note over SO,RH: Fallback: status: empty
                SO->>SO: Кандидатов нет
                SO-->>RH: {status: empty, duplicates: [], duplicates: null}
            end
            RH->>Audit: Логирование (empty result)
            Audit->>SQLDB: INSERT query_log (status=empty)
            Audit->>Prom: metrics_request_total{status=empty}
            RH-->>GW: 200 OK {status: empty}
            GW-->>FE: Нет дубликатов
            FE-->>Operator: Сообщение: похожих материалов не найдено
        else Qdrant вернул кандидатов
            SO->>SO: Ранжирование по бизнес-правилам

            rect rgb(230, 230, 250)
                Note over SO,LLM_RB: Шаг 4 — Формирование ответа через LLM
                SO->>LLM_RB: Кандидаты + запрос (формирование ответа)
                LLM_RB->>Model: Вызов LLM (Qwen2.5)
            end

            alt LLM таймаут или ошибка
                rect rgb(255, 220, 200)
                    Note over LLM_RB,RH: Fallback: status: degraded
                    Model-->>LLM_RB: Ошибка / таймаут
                    LLM_RB->>LLM_RB: Сборка ответа без текста рекомендации
                end

                rect rgb(255, 240, 240)
                    Note over LLM_RB,DLP: Шаг 5 — Security: Output Guardrail + DLP
                    LLM_RB->>GUARD_OUT: Валидация ответа LLM
                    alt Guardrail заблокировал
                        GUARD_OUT-->>RH: BLOCKED (unsafe output)
                        RH->>Audit: Логирование (output blocked)
                        Audit->>Prom: security_guardrail_blocked_total++
                        RH-->>GW: 403 Forbidden
                    else Guardrail пропустил
                        GUARD_OUT-->>RH: OK
                    end
                    RH->>DLP: Проверка утечек
                    alt DLP обнаружил утечку
                        DLP-->>RH: BLOCKED (secret leakage)
                        RH->>Audit: Логирование (DLP triggered)
                        Audit->>Prom: security_dlp_triggered_total++
                        RH-->>GW: 403 Forbidden
                    else DLP не обнаружил
                        DLP-->>RH: OK
                    end
                end

                LLM_RB->>CM: Обновление кэша (degraded)
                CM->>Cache: SET hash → результат (TTL)
                LLM_RB-->>SO: {status: degraded, duplicates: [...], duplicates: null}
                SO-->>RH: Результат поиска (degraded)
                RH->>Audit: Логирование (degraded)
                Audit->>SQLDB: INSERT query_log (status=degraded)
                Audit->>Prom: metrics_request_total{status=degraded}
                RH-->>GW: 200 OK {status: degraded, duplicates: [...]}
                GW-->>FE: Частичный результат
                FE-->>Operator: Список дубликатов без текстовой рекомендации
            else LLM успешно ответил
                rect rgb(230, 230, 250)
                    Model-->>LLM_RB: Текст рекомендации
                    LLM_RB->>LLM_RB: Сборка финального ответа
                end

                rect rgb(255, 240, 240)
                    Note over LLM_RB,DLP: Шаг 5 — Security: Output Guardrail + DLP
                    LLM_RB->>GUARD_OUT: Валидация ответа LLM
                    alt Guardrail заблокировал
                        GUARD_OUT-->>RH: BLOCKED (unsafe output)
                        RH->>Audit: Логирование (output blocked)
                        Audit->>Prom: security_guardrail_blocked_total++
                        RH-->>GW: 403 Forbidden
                    else Guardrail пропустил
                        GUARD_OUT-->>RH: OK
                    end
                    RH->>DLP: Проверка утечек
                    alt DLP обнаружил утечку
                        DLP-->>RH: BLOCKED (secret leakage)
                        RH->>Audit: Логирование (DLP triggered)
                        Audit->>Prom: security_dlp_triggered_total++
                        RH-->>GW: 403 Forbidden
                    else DLP не обнаружил
                        DLP-->>RH: OK
                    end
                end

                rect rgb(224, 255, 255)
                    Note over LLM_RB,Cache: Шаг 6 — Обновление кэша
                    LLM_RB->>CM: Обновление кэша (результат)
                    CM->>Cache: SET hash → результат (TTL)
                end

                rect rgb(240, 240, 255)
                    Note over RH,PII_OUT: Шаг 7 — Security: PII Unmask (output)
                    RH->>PII_OUT: Восстановление PII в ответе
                    PII_OUT->>PII_OUT: Замена плейсхолдеров на оригиналы
                    PII_OUT-->>RH: Финальный ответ с PII
                end

                LLM_RB-->>SO: Рекомендация + список дубликатов
                SO-->>RH: Результат поиска

                rect rgb(255, 255, 224)
                    Note over RH,Prom: Шаг 8 — Логирование и метрики
                    RH->>Audit: Логирование запроса, метрики
                    Audit->>SQLDB: INSERT query_log (status=ok)
                    Audit->>Prom: metrics_request_total{status=ok}
                end

                RH-->>GW: 200 OK {duplicates, duplicates[], status: ok}
                GW-->>FE: JSON-ответ
                FE-->>Operator: Карточка рекомендации с дубликатами
            end
        end
    end
```
