# ASP.NET Core — Reliability & Observability

Основные тезисы по всем 10 темам для технического интервью Senior .NET Developer. Акцент на механизмах работы, типичных ошибках и нюансах, которые часто проверяют на Senior-уровне.

## 1. Logging & Structured Logging

**Logging** — запись событий приложения для диагностики ошибок, анализа поведения и расследования инцидентов.

В ASP.NET Core используется абстракция `ILogger<T>`, поддерживающая различные провайдеры логирования.

Основные уровни:

| Уровень | Назначение |
| --- | --- |
| Trace | Максимально подробная диагностика |
| Debug | Информация для отладки |
| Information | Нормальные бизнес- и системные события |
| Warning | Потенциальная проблема |
| Error | Ошибка операции |
| Critical | Критическая ошибка системы |

**Structured logging** — логирование событий с отдельными именованными полями, а не просто строками.

C#

```csharp
logger.LogInformation(
    "Order {OrderId} created by {UserId}",
    orderId,
    userId);
```

В отличие от интерполяции строк:

C#

```csharp
logger.LogInformation(
    $"Order {orderId} created by {userId}");
```

Первый вариант позволяет провайдеру сохранять `OrderId` и `UserId` как отдельные свойства для поиска, фильтрации и агрегации.

**Senior-level нюансы:**

- Использовать structured logging вместо конкатенации строк.

- Не логировать пароли, токены и чувствительные данные.

- Избегать чрезмерного логирования в hot paths.

- Использовать `LoggerMessage` или source-generated logging для снижения allocations.

- Применять scopes для добавления общего контекста к нескольким событиям.

- Централизовать логи через системы вроде Seq, ELK или Grafana Loki.

**Частый вопрос:** почему structured logging предпочтительнее обычного текстового?

Потому что позволяет выполнять запросы по конкретным полям, строить агрегации и связывать события без парсинга текста.

---

## 2. Correlation IDs

**Correlation ID** — идентификатор, связывающий логи и операции, относящиеся к одному запросу или бизнес-процессу.

Например, запрос проходит через:

Обычный текст`API Gateway
    ↓
Order Service
    ↓
Payment Service
    ↓
Notification Service`

Без общего идентификатора трудно понять, какие события относятся к одной операции.

Основные тезисы:

- Correlation ID передаётся между сервисами через HTTP headers или message metadata.

- В ASP.NET Core `HttpContext.TraceIdentifier` идентифицирует запрос в рамках приложения.

- `Activity.Current.TraceId` используется для распределённой трассировки.

- `TraceId` общий для trace, а `SpanId` уникален для конкретного span.

- Для стандартного distributed tracing применяется W3C Trace Context (`traceparent`, `tracestate`).

- Бизнесовый Correlation ID может существовать отдельно от Trace ID.

**Senior-level нюанс:** не нужно создавать собственную систему correlation, если задачу полностью решают OpenTelemetry и W3C Trace Context.

---

## 3. Distributed Tracing & OpenTelemetry

Distributed tracing позволяет проследить выполнение одного запроса через несколько сервисов.

Основные понятия:

- **Trace** — полная цепочка выполнения операции.

- **Span** — отдельная операция внутри trace.

- **TraceId** — идентификатор всей цепочки.

- **SpanId** — идентификатор конкретной операции.

- **ParentSpanId** — связь между родительской и дочерней операциями.

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%20155%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%228%22%20y%3D%228%22%20width%3D%22324%22%20height%3D%2227%22%20rx%3D%225%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.16%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%2216%22%20y%3D%2226%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3EHTTP%20Request%3C%2Ftext%3E%3Crect%20x%3D%2226%22%20y%3D%2243%22%20width%3D%22210%22%20height%3D%2227%22%20rx%3D%225%22%20fill%3D%22%232563eb%22%20fill-opacity%3D%22.16%22%20stroke%3D%22%232563eb%22%2F%3E%3Ctext%20x%3D%2234%22%20y%3D%2261%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3EOrder%20Service%3C%2Ftext%3E%3Crect%20x%3D%2255%22%20y%3D%2278%22%20width%3D%22132%22%20height%3D%2227%22%20rx%3D%225%22%20fill%3D%22%230d9488%22%20fill-opacity%3D%22.16%22%20stroke%3D%22%230d9488%22%2F%3E%3Ctext%20x%3D%2263%22%20y%3D%2296%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3EDatabase%20Query%3C%2Ftext%3E%3Crect%20x%3D%22200%22%20y%3D%22113%22%20width%3D%22124%22%20height%3D%2227%22%20rx%3D%225%22%20fill%3D%22%23b45309%22%20fill-opacity%3D%22.16%22%20stroke%3D%22%23b45309%22%2F%3E%3Ctext%20x%3D%22208%22%20y%3D%22131%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3EPayment%20Service%3C%2Ftext%3E%3C%2Fsvg%3E)Пример вложенных и связанных операций в одном trace.

OpenTelemetry — стандартный набор API, SDK и инструментов для сбора телеметрии.

Три основных сигнала:

1. **Logs** — что произошло.

2. **Metrics** — сколько раз и с какой интенсивностью.

3. **Traces** — где и сколько времени выполнялась операция.

Типичный стек:

Обычный текст`ASP.NET Core
    ↓
OpenTelemetry SDK
    ↓
OpenTelemetry Collector
    ↓
Jaeger / Tempo / Prometheus`

**Senior-level нюансы:**

- Instrumentation бывает автоматической и ручной.

- Для собственных операций используется `ActivitySource`.

- Context propagation обеспечивает связь spans между сервисами.

- Sampling уменьшает объём телеметрии, но может пропускать отдельные запросы.

- High-cardinality labels (например, UserId в метриках) могут резко увеличить стоимость хранения.

- Tracing помогает найти источник высокой P99 latency, но требует корректной инструментализации.

---

## 4. Health Checks: Liveness & Readiness

Health checks используются оркестраторами и балансировщиками для определения состояния приложения.

|  | Liveness | Readiness |
| --- | --- | --- |
| Главный вопрос | Жив ли процесс? | Может ли принимать трафик? |
| При неуспехе | Возможен restart | Убрать из балансировки |
| Проверка БД | Обычно нет | Иногда да |
| Проверка внешних API | Обычно нет | Только при необходимости |

Пример:

C#

```csharp
builder.Services.AddHealthChecks()
    .AddCheck("self", () =>
        HealthCheckResult.Healthy());

app.MapHealthChecks("/health/live");
```

Для readiness можно зарегистрировать отдельные проверки и фильтровать их по tags.

**Senior-level нюансы:**

- Liveness не должна зависеть от временной недоступности БД, иначе возможны массовые рестарты здоровых экземпляров.

- Readiness должна проверять только критические зависимости.

- Health checks не должны создавать существенную нагрузку.

- Startup probe в Kubernetes помогает приложениям с долгой инициализацией.

- Readiness может переключаться в unhealthy во время graceful shutdown.

**Частый вопрос:** что произойдёт, если БД упала и liveness зависит от неё?

Оркестратор может начать перезапускать все экземпляры приложения, хотя проблема находится в БД. Это усугубит инцидент.

---

## 5. Timeouts, Retries & Circuit Breakers

Три базовых механизма повышения устойчивости распределённых систем.

### Timeout

Ограничивает время ожидания операции.

Важно различать:

- Connection timeout — время установления соединения.

- Request timeout — ограничение HTTP-операции.

- Overall timeout — общий бюджет времени, включая повторные попытки.

### Retry

Повторяет временно неудачную операцию.

Применяется при transient failures: кратковременных сетевых сбоях, некоторых HTTP 5xx, 429 с учётом политики сервиса.

**Exponential backoff:**

Обычный текст`Attempt 1 → 200 ms
Attempt 2 → 400 ms
Attempt 3 → 800 ms
Attempt 4 → 1600 ms`

Jitter добавляет случайность, чтобы клиенты не повторяли запросы одновременно.

### Circuit Breaker

Временно прекращает обращения к нестабильной зависимости.

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%20126%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%228%22%20y%3D%2217%22%20width%3D%2294%22%20height%3D%2257%22%20rx%3D%227%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.10%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Ctext%20x%3D%2255%22%20y%3D%2240%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2212%22%20font-weight%3D%22600%22%3EClosed%3C%2Ftext%3E%3Ctext%20x%3D%2255%22%20y%3D%2257%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%228.5%22%3E%D0%97%D0%B0%D0%BF%D1%80%D0%BE%D1%81%D1%8B%20%D0%BF%D1%80%D0%BE%D1%85%D0%BE%D0%B4%D1%8F%D1%82%3C%2Ftext%3E%3Crect%20x%3D%22123%22%20y%3D%2217%22%20width%3D%2294%22%20height%3D%2257%22%20rx%3D%227%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.10%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%2240%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2212%22%20font-weight%3D%22600%22%3EOpen%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%2257%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%228.5%22%3E%D0%97%D0%B0%D0%BF%D1%80%D0%BE%D1%81%D1%8B%20%D0%BE%D1%82%D0%BA%D0%BB%D0%BE%D0%BD%D1%8F%D1%8E%D1%82%D1%81%D1%8F%3C%2Ftext%3E%3Crect%20x%3D%22238%22%20y%3D%2217%22%20width%3D%2294%22%20height%3D%2257%22%20rx%3D%227%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.10%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Ctext%20x%3D%22285%22%20y%3D%2240%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%2212%22%20font-weight%3D%22600%22%3EHalf-Open%3C%2Ftext%3E%3Ctext%20x%3D%22285%22%20y%3D%2257%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-size%3D%228.5%22%3E%D0%9F%D1%80%D0%BE%D0%B1%D0%BD%D1%8B%D0%B9%20%D0%B7%D0%B0%D0%BF%D1%80%D0%BE%D1%81%3C%2Ftext%3E%3Cg%20stroke%3D%22%2364748b%22%20stroke-width%3D%221.5%22%20fill%3D%22none%22%3E%3Cpath%20d%3D%22M103%2045%20H119%22%2F%3E%3Cpath%20d%3D%22M114%2041%20L119%2045%20L114%2049%22%2F%3E%3Cpath%20d%3D%22M218%2045%20H234%22%2F%3E%3Cpath%20d%3D%22M229%2041%20L234%2045%20L229%2049%22%2F%3E%3Cpath%20d%3D%22M285%2078%20V106%20H55%20V78%22%2F%3E%3Cpath%20d%3D%22M51%2083%20L55%2078%20L59%2083%22%2F%3E%3C%2Fg%3E%3Ctext%20x%3D%22170%22%20y%3D%22100%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E%D0%A3%D1%81%D0%BF%D0%B5%D1%88%D0%BD%D0%BE%D0%B5%20%D0%B2%D0%BE%D1%81%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5%3C%2Ftext%3E%3C%2Fsvg%3E)

**Senior-level нюансы:**

- Retry опасен для неидемпотентных операций без защиты от повторного выполнения.

- Retry storms могут добить деградирующий сервис.

- Timeout должен учитывать общий latency budget.

- Circuit breaker не заменяет timeout.

- Для ограничения конкурентной нагрузки применяются concurrency limiters / bulkhead-подходы.

- В современных ASP.NET Core приложениях можно использовать `Microsoft.Extensions.Http.Resilience`.

**Частый вопрос:** почему нельзя просто поставить 5 retries на каждый HTTP-вызов?

В цепочке из нескольких сервисов повторные попытки могут мультипликативно увеличить нагрузку, особенно во время сбоя.

---

## 6. HttpClientFactory & Handler Lifetime

`IHttpClientFactory` управляет созданием `HttpClient` и повторным использованием HTTP handlers.

Основная проблема неправильного использования `HttpClient`:

- Создание и уничтожение нового клиента на каждый запрос может привести к избыточному количеству соединений и socket exhaustion.

- Долгоживущий клиент без подходящей настройки соединений может продолжать использовать устаревшие DNS-результаты.

Пример:

C#

```csharp
builder.Services.AddHttpClient<PaymentClient>(client =>
{
    client.BaseAddress =
        new Uri("https://payment.example.com");
});
```

**Как работает фабрика:**

- Создаёт экземпляры `HttpClient`.

- Повторно использует handlers.

- Управляет временем жизни handlers через `HandlerLifetime`.

- Позволяет конфигурировать named и typed clients.

- Интегрируется с resilience pipelines.

**Senior-level нюансы:**

- `HttpClient` и `HttpMessageHandler` имеют разные lifetimes.

- `HandlerLifetime` по умолчанию составляет 2 минуты.

- `PooledConnectionLifetime` управляет временем жизни соединений и помогает реагировать на DNS-изменения.

- Handler pooling может приводить к неожиданному совместному использованию состояния, например cookies.

- Typed client, захваченный Singleton-сервисом, может удерживать старый handler и мешать его ротации.

**Частый вопрос:** обязательно ли использовать `IHttpClientFactory`?

Нет. Альтернатива — долгоживущий `HttpClient` с настроенным `SocketsHttpHandler.PooledConnectionLifetime`.

---

## 7. Rate Limiting & Load Shedding

Оба механизма защищают сервис от перегрузки, но решают разные задачи.

**Rate limiting** — ограничение количества запросов за период времени или числа одновременных операций.

Основные алгоритмы:

| Алгоритм | Особенности |
| --- | --- |
| Fixed Window | Простой, возможны всплески на границе окон |
| Sliding Window | Более равномерный контроль |
| Token Bucket | Допускает кратковременные bursts |
| Concurrency Limiter | Ограничивает одновременно выполняемые запросы |

В ASP.NET Core используется middleware `Microsoft.AspNetCore.RateLimiting`.

**Load shedding** — намеренное отклонение части нагрузки, когда система близка к исчерпанию ресурсов.

Примеры:

- Отклонение низкоприоритетных запросов.

- HTTP 503 при перегрузке.

- Ограничение длины очереди.

- Отказ от необязательных операций.

**Senior-level нюансы:**

- Rate limiting защищает от превышения лимитов, load shedding — от фактической перегрузки.

- HTTP 429 обычно означает превышение лимита.

- HTTP 503 обычно означает временную недоступность.

- `Retry-After` помогает клиентам выбирать время повтора.

- In-memory rate limiter работает в рамках одного экземпляра приложения; для глобальных лимитов нужна координация между репликами.

---

## 8. Response Caching & Output Caching

Оба подхода позволяют не выполнять повторно дорогостоящую обработку запросов.

### Response Caching

Ориентирован на стандартную HTTP cache semantics.

Учитывает:

- `Cache-Control`

- `Vary`

- `Expires`

- Другие условия HTTP-кеширования

### Output Caching

Серверный механизм кеширования HTTP-ответов в ASP.NET Core.

C#

```csharp
builder.Services.AddOutputCache();

app.UseOutputCache();

app.MapGet("/products", GetProducts)
   .CacheOutput();
```

Основные отличия:

|  | Response Caching | Output Caching |
| --- | --- | --- |
| Управление кешированием | HTTP cache headers | Server-side policies |
| Контроль приложения | Ограниченный HTTP-семантикой | Гибкий |
| Программная инвалидация | Нет встроенной tag-based | Есть через tags |
| Основное применение | HTTP caching | Оптимизация backend |

**Senior-level нюансы:**

- Нельзя случайно кешировать персонализированные данные между пользователями.

- Нужно учитывать cache key, query parameters и vary rules.

- Cache stampede возникает, когда множество запросов одновременно пытаются пересоздать истёкший кеш.

- Для нескольких реплик может понадобиться распределённое хранилище кеша.

- Output caching и distributed caching решают разные задачи.

---

## 9. Graceful Shutdown

Graceful shutdown — корректное завершение приложения без резкого обрыва выполняемых операций.

Типичный процесс:

1. Приложение получает сигнал завершения, например SIGTERM.

2. Экземпляр перестаёт принимать новый трафик.

3. Активным запросам даётся время завершиться.

4. Hosted services получают сигнал остановки.

5. Освобождаются ресурсы.

6. Процесс завершается.

В ASP.NET Core жизненным циклом управляет `IHostApplicationLifetime` и инфраструктура Generic Host.

**Senior-level нюансы:**

- `StopAsync` получает cancellation token с ограничением времени остановки.

- `HostOptions.ShutdownTimeout` задаёт бюджет graceful shutdown; типичное значение по умолчанию — 30 секунд.

- Background workers должны корректно обрабатывать cancellation.

- При завершении Kubernetes Pod нужно учитывать termination grace period и время исключения экземпляра из балансировки.

- Нельзя рассчитывать, что процесс всегда получит возможность корректно завершиться: возможен SIGKILL или аварийное завершение.

**Частый вопрос:** как избежать потери сообщений при остановке background worker?

Использовать подтверждение обработки сообщений только после успешного завершения операции, корректно обрабатывать cancellation и предусмотреть повторную доставку с идемпотентной обработкой.

---

## 10. BackgroundService & Hosted Services

ASP.NET Core поддерживает фоновые задачи через `IHostedService` и `BackgroundService`.

`IHostedService` предоставляет:

C#

```csharp
Task StartAsync(CancellationToken token);
Task StopAsync(CancellationToken token);
```

`BackgroundService` — базовый класс, упрощающий реализацию длительно работающего процесса через `ExecuteAsync`.

Пример:

C#

```csharp
public sealed class QueueWorker : BackgroundService
{
    protected override async Task ExecuteAsync(
        CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            await ProcessMessagesAsync(stoppingToken);
        }
    }
}
```

Регистрация:

C#

```csharp
builder.Services.AddHostedService<QueueWorker>();
```

**Senior-level нюансы:**

- Hosted services регистрируются как Singleton.

- Нельзя напрямую внедрять Scoped `DbContext` в Singleton worker.

- Для Scoped-зависимостей использовать `IServiceScopeFactory`.

- Длительная синхронная работа в `ExecuteAsync` может мешать запуску других hosted services.

- Необработанное исключение из `BackgroundService` по умолчанию приводит к остановке Host.

- Для producer-consumer сценариев подходят `Channel<T>` и bounded queues.

- При нескольких репликах приложения каждый экземпляр запускает собственный hosted service.

**Частый вопрос:** подходит ли `BackgroundService` для критически важных задач?

Да, но сам по себе он не гарантирует сохранность задач, однократное выполнение или восстановление после падения процесса. Для этого нужны durable queues, идемпотентность, подтверждения обработки и, при необходимости, отдельный worker service.

---

## Что особенно важно на Senior-интервью

Эти темы часто объединяют в production-сценарии:

| Сценарий | Что ожидают в ответе |
| --- | --- |
| P99 latency выросла, средняя latency нормальная | Tracing, metrics, зависимости, thread pool, DB waits |
| Внешний API периодически возвращает 503 | Timeouts, retries с jitter, circuit breaker, fallback |
| После деплоя часть запросов завершается ошибкой | Readiness, graceful shutdown, connection draining |
| Под нагрузкой приложение перестаёт отвечать | ThreadPool starvation, resource saturation, load shedding |
| Background worker обрабатывает сообщения повторно | At-least-once delivery, idempotency, acknowledgements |
| После масштабирования выросло число ошибок HTTP | Connection pooling, downstream saturation, глобальные лимиты |
| Сервис работает, но не может обслуживать запросы | Разделение liveness и readiness |
| В логах невозможно восстановить цепочку ошибки | Structured logging, TraceId, distributed tracing |

**Ключевой принцип Senior-уровня:** важно не просто знать, как включить retry, caching или health checks, а понимать, как эти механизмы ведут себя под нагрузкой, во время частичных отказов и при горизонтальном масштабировании.
