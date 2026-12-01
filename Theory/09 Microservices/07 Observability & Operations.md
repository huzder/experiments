# Microservices — Observability & Operations

Ключевые тезисы для технического интервью Senior Fullstack .NET Developer. Основной акцент — принципы работы, практическое применение, архитектурные компромиссы и диагностика production-проблем.

## 1. Distributed Tracing

**Distributed Tracing** — механизм отслеживания одного логического запроса через несколько сервисов.

Например:

Обычный текст`Client
  └── API Gateway          15 ms
       └── OrderService   240 ms
            ├── PostgreSQL  30 ms
            ├── PaymentService 180 ms
            │    └── External API 160 ms
            └── RabbitMQ    5 ms`

Основные понятия:

- **Trace** — полный путь выполнения распределённой операции.

- **Span** — отдельная операция внутри Trace, например HTTP-запрос, SQL-запрос или обработка сообщения.

- **Parent Span** — родительская операция, позволяющая восстановить дерево вызовов.

- **Span Attributes** — метаданные операции: HTTP method, URL route, статус, имя сервиса и другие.

- **Span Events** — события внутри операции.

- **Span Links** — связь с другими Span, особенно полезная при асинхронной обработке сообщений.

В .NET используется `System.Diagnostics.Activity`, представляющий Span, и `ActivitySource` для инструментирования кода.

**Что важно на Senior:**

- Trace context передаётся между сервисами, обычно через HTTP-заголовок `traceparent` стандарта W3C.

- Для messaging context передаётся в metadata/headers сообщения.

- Один Trace может охватывать синхронные и асинхронные операции.

- Не все Trace обязательно сохраняются: используется Sampling.

- Head-based Sampling принимает решение в начале Trace; Tail-based Sampling позволяет учитывать результат и длительность, но требует буферизации.

- Distributed Tracing помогает установить, где возникла задержка, но сам по себе не объясняет её первопричину.

## 2. Correlation ID vs Trace ID

Оба идентификатора используются для связывания операций, но назначение отличается.

|  | Correlation ID | Trace ID |
| --- | --- | --- |
| Назначение | Логическая связь событий | Идентификатор распределённой трассировки |
| Формат | Произвольный | W3C Trace ID, 128 бит |
| Стандартизация | Зависит от приложения | W3C Trace Context |
| Связь со Span | Необязательная | Через Span ID и Parent Span ID |
| Типичное применение | Логи и бизнес-операции | Distributed Tracing |

Пример:

Обычный текст`TraceId:       abc123...
SpanId:        def456...
CorrelationId: order-789`

**В .NET:**

C#

```csharp
var traceId = Activity.Current?.TraceId;
var spanId = Activity.Current?.SpanId;
```

Важно понимать, что `Activity.Current` использует `AsyncLocal` и распространяется через `ExecutionContext` при обычном выполнении async-кода.

**На Senior:**

Не обязательно вводить отдельный Correlation ID для каждого HTTP-запроса, если уже имеется Trace ID.

Но отдельный Correlation ID полезен для объединения нескольких Trace одной бизнес-операции. Например, оформление заказа, последующая оплата и асинхронное подтверждение могут происходить в разных Trace.

## 3. Centralized Logging

**Centralized Logging** — сбор логов всех экземпляров и сервисов в единое централизованное хранилище.

Типичная архитектура:

Обычный текст`.NET Services
     │
     ▼
Structured Logs
     │
     ▼
Collector / Agent
     │
     ▼
Loki / Elasticsearch
     │
     ▼
Grafana / Kibana`

Основные тезисы:

- Использовать Structured Logging, а не просто текстовые строки.

- Добавлять `TraceId`, `SpanId`, `ServiceName`, `Environment`.

- Использовать уровни `Trace`, `Debug`, `Information`, `Warning`, `Error`, `Critical`.

- Логи должны содержать достаточно контекста для расследования.

- Избегать логирования секретов и чувствительных данных.

- Контролировать объём и стоимость хранения.

Правильно:

C#

```csharp
logger.LogInformation(
    "Order {OrderId} processed in {ElapsedMs} ms",
    orderId,
    elapsedMs);
```

Менее эффективно:

C#

```csharp
logger.LogInformation(
    $"Order {orderId} processed in {elapsedMs} ms");
```

В первом случае `OrderId` и `ElapsedMs` сохраняются как отдельные структурированные поля, если logging provider поддерживает такой формат.

**Senior-level нюансы:**

- Высокая cardinality полей может ухудшать производительность индексирования и увеличивать стоимость логирования.

- Асинхронная доставка логов снижает влияние на request latency, но требует контроля буферов и поведения при перегрузке.

- При расследовании одной проблемы полезно переходить от метрики к Trace, затем к связанным логам.

- Логи не заменяют метрики: логирование каждого запроса не является оптимальной системой мониторинга.

## 4. Metrics / SLI / SLO / SLA

### Metrics

Metrics — числовые измерения состояния приложения.

Основные типы:

| Тип | Назначение | Пример |
| --- | --- | --- |
| Counter | Накопление событий | Количество HTTP-запросов |
| Gauge | Текущее значение | Размер очереди |
| Histogram | Распределение значений | Request duration |
| Observable Gauge | Значение, получаемое callback | Текущая глубина очереди |

В .NET для instrumentation используется `System.Diagnostics.Metrics`.

### SLI — Service Level Indicator

Фактическая измеряемая характеристика качества сервиса.

Примеры:

- Availability.

- Error rate.

- Request latency.

- Successful request ratio.

### SLO — Service Level Objective

Внутренняя целевая характеристика сервиса.

Например:

> 99.9% HTTP-запросов должны завершаться успешно за календарный месяц.

### SLA — Service Level Agreement

Формальное соглашение о качестве сервиса, которое может предусматривать компенсации при нарушении обязательств.

### Error Budget

Допустим, SLO доступности составляет 99.9% за 30 дней.

Допустимая недоступность за 30 суток

# 43.2 минуты

При непрерывном измерении доступности: 30 × 24 × 60 × 0.001

**На Senior:**

- SLO должен отражать пользовательский опыт, а не только загрузку CPU.

- P95/P99 важны, потому что средняя latency скрывает медленные запросы.

- Availability и latency SLO могут нарушаться независимо.

- Error Budget помогает определять допустимый риск релизов.

- Для мониторинга полезны RED (Rate, Errors, Duration) и USE (Utilization, Saturation, Errors).

## 5. OpenTelemetry

**OpenTelemetry (OTel)** — стандарт и экосистема для инструментирования и передачи telemetry data.

Три ключевых сигнала:

- Traces.

- Metrics.

- Logs.

Типичная схема:

Обычный текст`ASP.NET Core
    │
    ▼
OpenTelemetry SDK
    │
    ▼
OTLP Exporter
    │
    ▼
OpenTelemetry Collector
    ├── Tempo / Jaeger   (Traces)
    ├── Prometheus       (Metrics)
    └── Loki             (Logs)`

В ASP.NET Core интеграция обычно выполняется через OpenTelemetry SDK и instrumentation packages.

Пример:

C#

```csharp
builder.Services.AddOpenTelemetry()
    .WithTracing(tracing =>
    {
        tracing
            .AddAspNetCoreInstrumentation()
            .AddHttpClientInstrumentation()
            .AddSource("OrderService")
            .AddOtlpExporter();
    })
    .WithMetrics(metrics =>
    {
        metrics
            .AddAspNetCoreInstrumentation()
            .AddRuntimeInstrumentation()
            .AddOtlpExporter();
    });
```

**На Senior:**

- SDK выполняет instrumentation, sampling, processing и export.

- Collector позволяет централизовать filtering, batching, routing и дополнительные преобразования.

- Не стоит отправлять telemetry синхронно в backend при каждом запросе.

- Sampling уменьшает стоимость хранения трассировок, но снижает полноту данных.

- Resource attributes (`service.name`, `deployment.environment.name`) критичны для разделения сервисов и окружений.

- OTel не является готовой системой визуализации или хранения.

## 6. Root Cause Analysis (RCA)

**Root Cause Analysis** — поиск первопричины инцидента, а не только наблюдаемого симптома.

Пример: P99 latency API выросла с 200 ms до 3 секунд.

Порядок расследования:

1. Проверить метрики: когда появилась деградация и какие сервисы затронуты.

2. Найти медленные Trace.

3. Определить Span с максимальной длительностью.

4. Проверить связанные логи и зависимости.

5. Сопоставить момент деградации с deployment, configuration changes и ростом нагрузки.

6. Проверить гипотезу и подтвердить её измерениями.

Пример причинно-следственной цепочки:

Обычный текст`API latency increased
        │
        ▼
Database queries waiting
        │
        ▼
Connections exhausted
        │
        ▼
Long-running transactions
        │
        ▼
New deployment introduced
unbounded concurrent operations`

Первопричина здесь не просто медленный PostgreSQL, а изменение конкурентности приложения.

**На Senior:** уметь различать symptom, contributing factor, triggering event и root cause. После инцидента важны не только исправление, но и предотвращение повторения: alerting, load testing, ограничения concurrency, regression tests.

## 7. Deployment Strategies

Deployment Strategy определяет, как новая версия приложения заменяет предыдущую и как управлять риском релиза.

Основные варианты:

| Стратегия | Принцип | Компромисс |
| --- | --- | --- |
| Recreate | Остановить старую, запустить новую | Возможен downtime |
| Rolling | Постепенно заменить инстансы | Одновременно работают разные версии |
| Blue-Green | Переключить трафик между двумя окружениями | Дополнительная инфраструктура |
| Canary | Направить часть трафика на новую версию | Нужны traffic routing и метрики |

Требования к надёжному deployment:

- Graceful shutdown.

- Readiness и liveness probes.

- Backward-compatible API contracts.

- Совместимые схемы базы данных.

- Возможность rollback.

- Мониторинг ошибок и latency после релиза.

**Ключевой Senior-нюанс:** rollback приложения не означает rollback базы данных. Если новая версия уже изменила схему или записала данные в новом формате, возврат старой версии может быть невозможен.

## 8. Rolling / Blue-Green / Canary

### Rolling Deployment

Постепенная замена четырёх экземпляров

Начало

v1

v1

v1

v1

Шаг 1

v2

v1

v1

v1

Шаг 2

v2

v2

v1

v1

Итог

v2

v2

v2

v2

Преимущества: небольшая стоимость инфраструктуры, возможность постепенного обновления.

Недостатки: некоторое время версии работают одновременно; rollback также требует времени.

### Blue-Green Deployment

Две независимые среды:

Обычный текст`                 Load Balancer
                      │
               Traffic Switch
                 /         \
                ▼           ▼
         Blue (v1)       Green (v2)
          Active          Standby`

После проверки Green трафик переключается с Blue на Green.

Преимущества: быстрый rollback маршрутизации, проверка новой версии перед переключением.

Недостатки: увеличение потребления ресурсов, сложность работы с shared database и stateful dependencies.

### Canary Deployment

Обычный текст`              Load Balancer
               /         \
            95%           5%
             │             │
             ▼             ▼
           v1              v2`

Сначала новая версия получает небольшую долю нагрузки. Затем её увеличивают, если метрики остаются в допустимых пределах.

**На Senior:**

- Canary нужно оценивать по error rate, latency и бизнес-метрикам.

- Малый процент трафика может быть статистически недостаточен.

- Rollback должен учитывать изменения данных, не только контейнеров.

- Feature Flags и Canary решают разные задачи, хотя могут применяться совместно.

## 9. Service Configuration Management

Configuration Management — управление настройками разных сервисов, сред и версий приложения.

Типовые источники конфигурации для .NET:

- `appsettings.json`.

- `appsettings.{Environment}.json`.

- Environment variables.

- Command-line arguments.

- External configuration providers.

- Secret stores.

В .NET обычно используется `IConfiguration` и Options Pattern.

| Интерфейс | Поведение |
| --- | --- |
| `IOptions<T>` | Получение конфигурации, без стандартного автоматического обновления значений |
| `IOptionsSnapshot<T>` | Scoped, обновлённые значения при создании нового scope |
| `IOptionsMonitor<T>` | Singleton, поддержка получения текущего значения и уведомлений об изменениях |

Особенности production:

- Секреты не должны храниться в репозитории в открытом виде.

- Configuration changes должны быть контролируемыми и аудируемыми.

- Не вся конфигурация безопасно изменяется без рестарта.

- Нужно валидировать обязательные настройки при запуске (`ValidateOnStart`).

- Конфигурация является частью воспроизводимости deployment.

**Senior-level сценарий:** изменение конфигурации одновременно у всех реплик может вызвать массовые ошибки. Для критичных параметров иногда оправдан постепенный rollout, аналогичный Canary Deployment.

---

## 10. Типовые вопросы на Senior-интервью

Главное для Senior по этому направлению — уметь объяснить, **как обнаружить production-проблему, определить её первопричину, выполнить безопасный deployment и измерить результат исправления**, используя совместно Traces, Metrics, Logs и контролируемое управление версиями сервисов.
