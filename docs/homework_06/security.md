# Security Layer

## Обзор угроз

Релевантные пункты OWASP Top 10 for LLM Applications для MDG Assistant:

| # | Угроза | Описание | Мера защиты |
|---|--------|----------|-------------|
| LLM01 | Prompt Injection | Внедрение вредоносных инструкций в запрос | Input Guardrail + Input Sanitization |
| LLM06 | Sensitive Information Disclosure | Утечка PII через ответы LLM | PII Sanitizer (Presidio) + DLP Proxy |
| LLM07 | Insecure Plugin Design | Небезопасная интеграция с инструментами | Vault для секретов, JIT-получение |
| LLM09 | Overreliance | Галлюцинации и неверные данные | Output Guardrail + Faithfulness Score |
| LLM10 | Model Denial of Service | Исчерпание ресурсов | Rate-limiting на Gateway |

## Архитектура безопасности

```mermaid
flowchart TD
    User["Пользователь НСИ"]
    GW["Gateway<br/>Auth + Rate-limit"]
    
    subgraph AI_Service["AI Service"]
        direction TB
        RH["Request Handler"]
        PII_IN["PII Sanitizer<br/>(Presidio)<br/>Маскировка PII"]
        GUARD_IN["Input Guardrail<br/>Валидация промпта"]
        SO["Search Orchestrator"]
        LLM_RB["LLM & Response Builder"]
        GUARD_OUT["Output Guardrail<br/>Валидация ответа"]
        DLP["DLP Check<br/>Проверка утечек"]
        PII_OUT["PII Unmask<br/>Восстановление PII"]
    end
    
    Model["Model Serving<br/>(vLLM/TGI)"]
    Qdrant["Vector DB<br/>(Qdrant)"]
    Vault["HashiCorp Vault<br/>Секреты"]
    
    User --> GW
    GW --> RH
    RH --> PII_IN
    PII_IN --> GUARD_IN
    GUARD_IN --> SO
    SO --> Model
    SO --> Qdrant
    SO --> LLM_RB
    LLM_RB --> Model
    LLM_RB --> GUARD_OUT
    GUARD_OUT --> DLP
    DLP --> PII_OUT
    PII_OUT --> GW
    
    RH -.->|"JIT secrets"| Vault
    SO -.->|"JIT secrets"| Vault
    LLM_RB -.->|"JIT secrets"| Vault
```

## PII Sanitizer (Presidio)

Компонент маскировки персональных данных перед отправкой в LLM.

### Поддерживаемые сущности

| Тип PII | Пример | Маска |
|---------|--------|-------|
| EMAIL_ADDRESS | john@company.com | `<EMAIL_ADDRESS>` |
| PHONE_NUMBER | +7-999-123-45-67 | `<PHONE_NUMBER>` |
| PERSON | Иван Иванов | `<PERSON>` |
| CREDIT_CARD | 4111-1111-1111-1111 | `<CREDIT_CARD>` |
| IP_ADDRESS | 192.168.1.1 | `<IP_ADDRESS>` |

### Принцип работы

1. **Анализ** — Presidio AnalyzerEngine сканирует текст и находит PII-сущности
2. **Маскировка** — Presidio AnonymizerEngine заменяет найденные сущности на плейсхолдеры
3. **Сохранение маппинга** — для каждого запроса сохраняется соответствие `тип → оригинальное значение`
4. **Восстановление** — после генерации ответа LLM PII unmasks возвращает оригинальные значения

**Важно:** восстановление PII (unmask) выполняется **строго по сохранённому маппингу** для данного запроса. Если LLM сгенерировала новую сущность, которая не присутствовала в исходном запросе (например, выдумала имя), она **не подлежит восстановлению** и остаётся в виде плейсхолдера или блокируется.

### Где применяется

- **Вход**: между Request Handler и Search Orchestrator — маскирует PII в запросе пользователя
- **Выход**: после Output Guardrail — восстанавливает PII в ответе перед отправкой клиенту

```python
# Пример использования
sanitizer = PIISanitizer()

# Вход: маскировка
clean_text, pii_map = sanitizer.mask("Меня зовут Иван, email ivan@corp.ru")
# clean_text = "Меня зовут <PERSON>, email <EMAIL_ADDRESS>"
# pii_map = {"PERSON": "Иван", "EMAIL_ADDRESS": "ivan@corp.ru"}

# Выход: восстановление
final = sanitizer.unmask("Ответ для <PERSON> отправлен на <EMAIL_ADDRESS>", pii_map)
# final = "Ответ для Иван отправлен на ivan@corp.ru"
```

## Guardrails Validator

Компонент валидации входных и выходных данных.

### Input Guardrail

Расположен между PII Sanitizer и Search Orchestrator.

| Проверка | Описание | Действие |
|----------|----------|----------|
| Prompt Injection | Обнаружение вредоносных инструкций | Блокировка запроса |
| Domain Scope | Проверка что запрос связан с материалами | Отклонение запроса |
| Length Limit | Превышение допустимой длины | Отклонение запроса |
| SQL Injection | Паттерны SQL-инъекций | Блокировка запроса |
| Parameter bounds | Проверка числовых параметров (`top_k`, `similarity_threshold`, `temperature`, `timeout_ms`) на допустимые диапазоны | Отклонение запроса при выходе за пределы (например, `top_k > 100`) |

### Output Guardrail

Расположен между LLM & Response Builder и DLP Check.

| Проверка | Описание | Действие |
|----------|----------|----------|
| Hallucination Check | Проверка что ответ основан на контексте | Блокировка ответа |
| Toxicity | Отсутствие токсичного контента | Блокировка ответа |
| Forbidden Patterns | Опасные команды (DROP TABLE, chmod 777) | Блокировка ответа |
| Format Validation | Соответствие ожидаемому формату | Корректировка ответа |

## DLP (Data Leakage Prevention)

Архитектурная проверка утечек данных на выходе из AI Service.

### Принцип работы

1. **Анализ ответа** — проверка что LLM не вернул секреты, PII или конфиденциальные данные
2. **Сравнение с Vault** — проверка что JIT-полученные секреты не попали в ответ
3. **Блокировка** — при обнаружении утечки ответ блокируется и логируется

### Проверки

| Проверка | Описание |
|----------|----------|
| Secret Leakage | Сравнение вывода с секретами из Vault |
| PII Leakage | Проверка что замаскированные данные не восстановлены некорректно |
| Internal URLs | Блокировка внутренних адресов в ответе |
| Credential Patterns | Паттерны API-ключей, токенов, паролей |


## Audit Logging Policy

- **Что логируется:** `trace_id`, `timestamp`, `user_id` (если доступен), `request_type` (duplicate_check/search), `status` (ok/cache_hit/degraded/empty/blocked), `response_time_ms`, `tokens_used`, `cache_hit` boolean.
- **Что НЕ логируется:** сырой текст запроса и ответа (если там может быть PII), а также любые секреты. Вместо этого логируется **хеш запроса** (SHA-256) для возможности сопоставления без раскрытия данных.
- **Хранение:** все аудит-логи сохраняются в PostgreSQL (таблица `audit_logs`) с Retention Policy = 90 дней.
- **Доступ:** только у администраторов

## Интеграция с архитектурой

### Поток запроса с security-компонентами

```
Пользователь → Gateway (Auth, Rate-limit)
  → Request Handler
    → PII Sanitize (input)
    → Input Guardrail
    → Search Orchestrator
      → Model Serving (embedding)
      → Qdrant (vector search)
      → LLM & Response Builder
        → Model Serving (LLM)
    → Output Guardrail
    → DLP Check
    → PII Unmask (output)
  → Gateway → Пользователь
```

### Vault Integration

Все компоненты получают секреты через JIT (Just-In-Time) mechanism:

| Компонент | Секреты | Способ получения |
|-----------|---------|------------------|
| Gateway | API keys, mTLS certificates | Vault Agent sidecar |
| AI Service | DB credentials, Redis password | Vault HTTP API |
| Model Serving | Model registry tokens | Vault KV engine |
| ETL Worker | ERP oData credentials | Vault HTTP API |

### Метрики безопасности

| Метрика | Описание | Алерт |
|---------|----------|-------|
| `security_pii_masked_total` | Количество замаскированных PII | - |
| `security_guardrail_blocked_total` | Количество заблокированных запросов | > 10/min |
| `security_dlp_triggered_total` | Количество сработавших DLP-правил | > 0 |
| `security_vault_errors_total` | Ошибки получения секретов | > 0 |
| `security_pii_restored_total` | Количество успешных восстановлений PII на выходе | — |
| `security_guardrail_validation_duration_seconds` | Гистограмма времени работы Input/Output Guardrail | > 200 ms (warning) |
| `security_dlp_scan_duration_seconds` | Гистограмма времени DLP-сканирования | > 500 ms (warning) |