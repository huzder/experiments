# ASP.NET Core — Request Processing Pipeline

Основные тезисы по каждой из 10 тем для технического интервью Senior Fullstack .NET Developer. Акцент на механизмах работы ASP.NET Core, практических нюансах и типичных вопросах собеседования.

## 1. Kestrel и обработка HTTP-запросов

**Kestrel** — кроссплатформенный высокопроизводительный веб-сервер ASP.NET Core.

- Работает поверх транспортного уровня, принимает TCP-соединения, обрабатывает HTTP/1.1, HTTP/2, HTTP/3.

- Использует асинхронный I/O, не выделяет отдельный поток на каждый запрос.

- Парсит HTTP-запрос и формирует `HttpContext`, который передаётся в ASP.NET Core pipeline.

- Поддерживает HTTPS/TLS, keep-alive, ограничения на размеры запросов, timeouts.

- Может работать напрямую либо за reverse proxy: Nginx, IIS, YARP.

- В production важно учитывать connection limits, request body limits, timeouts и forwarded headers.

**Senior-нюанс:** 10 000 одновременных соединений не означают 10 000 занятых потоков. Ожидание сетевого I/O не требует постоянно занятого потока ThreadPool.

**Вопрос:** Что произойдёт, если обработчик запроса выполнит `Thread.Sleep(5000)`?

**Ответ:** Поток ThreadPool будет заблокирован на пять секунд. При высокой нагрузке это может вызвать ThreadPool starvation, рост очереди запросов и latency. Для асинхронного ожидания нужен `Task.Delay`; для I/O — асинхронные API.

## 2. Middleware Pipeline

Middleware — последовательность компонентов, через которые проходит HTTP-запрос.

Каждый middleware может:

- Выполнить код до следующего компонента.

- Передать управление дальше через `next(context)`.

- Выполнить код после возвращения управления.

- Прервать pipeline (short-circuit), не вызывая `next`.

Схема выполнения middleware

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%20206%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%228%22%20y%3D%2242%22%20width%3D%2276%22%20height%3D%2242%22%20rx%3D%227%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.13%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Ctext%20x%3D%2246%22%20y%3D%2266%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3ERequest%3C%2Ftext%3E%3Crect%20x%3D%22100%22%20y%3D%2242%22%20width%3D%22103%22%20height%3D%2242%22%20rx%3D%227%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.13%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Ctext%20x%3D%22151.5%22%20y%3D%2266%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3EMiddleware%20A%3C%2Ftext%3E%3Crect%20x%3D%22220%22%20y%3D%2242%22%20width%3D%22112%22%20height%3D%2242%22%20rx%3D%227%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.13%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Ctext%20x%3D%22276%22%20y%3D%2266%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3EMiddleware%20B%3C%2Ftext%3E%3Crect%20x%3D%22220%22%20y%3D%22116%22%20width%3D%22112%22%20height%3D%2242%22%20rx%3D%227%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.13%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Ctext%20x%3D%22276%22%20y%3D%22141%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3EEndpoint%3C%2Ftext%3E%3Cg%20stroke%3D%22%230D9488%22%20stroke-width%3D%222%22%20fill%3D%22none%22%20stroke-linecap%3D%22round%22%20stroke-linejoin%3D%22round%22%3E%3Cpath%20d%3D%22M84%2056%20H98%20M93%2052%20L98%2056%20L93%2060%22%2F%3E%3Cpath%20d%3D%22M203%2056%20H218%20M213%2052%20L218%2056%20L213%2060%22%2F%3E%3Cpath%20d%3D%22M276%2084%20V114%20M272%20109%20L276%20114%20L280%20109%22%2F%3E%3C%2Fg%3E%3Cg%20stroke%3D%22%2364748b%22%20stroke-width%3D%222%22%20fill%3D%22none%22%20stroke-linecap%3D%22round%22%3E%3Cpath%20d%3D%22M262%20116%20V97%20H211%20V95%20H93%20V97%20H46%20V87%22%2F%3E%3Cpath%20d%3D%22M42%2092%20L46%2087%20L50%2092%22%2F%3E%3C%2Fg%3E%3Ctext%20x%3D%2212%22%20y%3D%22185%22%20font-size%3D%2211%22%20fill%3D%22%230D9488%22%3ERequest%20%E2%86%92%3C%2Ftext%3E%3Ctext%20x%3D%22111%22%20y%3D%22185%22%20font-size%3D%2211%22%20fill%3D%22%2364748b%22%3E%E2%86%90%20Response%20(%D0%BE%D0%B1%D1%80%D0%B0%D1%82%D0%BD%D0%BE)%3C%2Ftext%3E%3C%2Fsvg%3E)Запрос проходит вперёд по pipeline, ответ возвращается через вызвавшие next middleware в обратном порядке.C#

```csharp
app.Use(async (context, next) =>
{
    Console.WriteLine("Before");

    await next(context);

    Console.WriteLine("After");
});
```

Регистрация middleware происходит через:

- `Use()` — добавляет middleware, может вызвать следующий.

- `Run()` — добавляет терминальный обработчик.

- `Map()` — создаёт ветку pipeline по пути.

- `MapWhen()` — ветвление по произвольному условию.

**Senior-нюанс:** Middleware работают по принципу вложенных вызовов. Например, logging middleware может замерять полное время обработки downstream-компонентов.

## 3. Порядок Middleware и его последствия

Порядок регистрации напрямую влияет на поведение приложения.

Типичный pipeline:

C#

```csharp
app.UseExceptionHandler("/error");

app.UseHttpsRedirection();

app.UseRouting();

app.UseCors();

app.UseAuthentication();
app.UseAuthorization();

app.MapControllers();
```

Основные правила:

- Exception Handler размещают достаточно рано, чтобы он перехватывал исключения последующих компонентов.

- Routing должен определить endpoint до middleware, зависящих от его metadata.

- Authentication выполняется перед Authorization.

- CORS обычно размещается после Routing и перед Authorization.

- Static Files могут завершить запрос без выполнения следующих middleware, если зарегистрированы раньше.

- Rate Limiting с endpoint-specific policies должен работать после Routing.

**Вопрос:** Что будет, если вызвать `UseAuthorization()` до `UseAuthentication()`?

**Ответ:** Authorization может выполняться до установки пользователя authentication middleware. Это приводит к неправильной обработке защищённых endpoints; поведение также зависит от схем аутентификации, используемых политиками.

## 4. Endpoint Routing

Endpoint Routing — механизм поиска обработчика HTTP-запроса по маршруту, HTTP-методу и другим constraints.

Состоит из двух логических этапов:

1. **Route matching** — выбирается endpoint по URL, HTTP-методу, constraints и metadata.

2. **Endpoint execution** — вызывается выбранный endpoint delegate.

Пример:

C#

```csharp
app.MapGet("/users/{id:int}",
    (int id) => Results.Ok(id));
```

Ключевые понятия:

- Route templates: `/users/{id}`.

- Route constraints: `{id:int}`, `{id:guid}`.

- Route precedence и explicit order.

- Endpoint metadata: `[Authorize]`, CORS, rate limiting.

- `HttpContext.GetEndpoint()` — доступ к выбранному endpoint после routing.

**Senior-нюанс:** Routing не вызывает controller action сам по себе. Он выбирает endpoint, а соответствующий middleware выполняет его. В современном `WebApplication` часть middleware может добавляться автоматически.

## 5. Minimal API vs Controllers

Оба подхода используют ASP.NET Core HTTP pipeline, routing и DI.

| Критерий | Minimal API | Controllers |
| --- | --- | --- |
| Организация | Route handlers | Controller classes |
| Binding | Параметры handler | MVC Model Binding |
| Validation | Явная/встроенная в зависимости от версии | MVC validation pipeline |
| Filters | Endpoint Filters | MVC Action Filters и другие |
| Сценарии | Компактные API, сервисы | Сложные API с MVC-возможностями |
| DI | Параметры, constructor services | Constructor injection, action parameters |

**Minimal API не означает автоматически более высокую производительность.** Разница в overhead часто незначительна относительно запросов в БД, сериализации и сетевых операций.

Controllers удобнее, когда проект активно использует MVC filters, conventions, model binding customization и `[ApiController]`.

Minimal API удобны для небольших и средних API, вертикальных feature slices и небольшого количества инфраструктурного кода.

**Senior-вопрос:** Можно ли создавать большой enterprise API на Minimal API?

**Ответ:** Да. Важна организация endpoints, разделение business logic и HTTP-слоя, тестируемость и поддерживаемость, а не только способ объявления маршрутов.

## 6. Model Binding / Validation

Model Binding преобразует данные HTTP-запроса в .NET-объекты.

Источники:

- Route parameters.

- Query string.

- Headers.

- Request body.

- Form data.

- Dependency Injection для сервисных параметров.

Пример:

C#

```csharp
[HttpPost("{id:int}")]
public IActionResult Update(
    [FromRoute] int id,
    [FromBody] UpdateUserRequest request,
    [FromQuery] bool notify)
{
    return Ok();
}
```

**Важно различать:**

- Binding — получение и преобразование входных данных.

- Validation — проверка ограничений модели.

- Business validation — проверка бизнес-инвариантов и правил домена.

С `[ApiController]` невалидный `ModelState` по умолчанию приводит к автоматическому HTTP 400.

В Minimal API механизм binding и validation отличается от MVC и зависит от версии платформы и подключённых validation services.

**Senior-нюанс:** Не следует считать DTO полностью валидным только потому, что JSON успешно десериализован. Например, `decimal Amount = -100` технически корректен, но может нарушать бизнес-правила.

## 7. Filters vs Middleware vs Endpoint Filters

Три механизма перехвата обработки запроса с разными областями применения.

| Механизм | Где работает | Типичные задачи |
| --- | --- | --- |
| Middleware | HTTP pipeline | Logging, tracing, global exception handling |
| MVC Filters | Внутри MVC | Action validation, result processing, MVC exceptions |
| Endpoint Filters | Вокруг endpoint handler | Validation, endpoint-specific cross-cutting logic |

MVC Filters бывают:

- Authorization Filters.

- Resource Filters.

- Action Filters.

- Exception Filters.

- Result Filters.

Endpoint Filter:

C#

```csharp
app.MapPost("/orders", CreateOrder)
   .AddEndpointFilter(async (ctx, next) =>
   {
       // Before handler
       var result = await next(ctx);
       // After handler
       return result;
   });
```

**Senior-вопрос:** Где реализовать глобальное логирование запросов?

**Ответ:** В middleware, поскольку логирование должно охватывать разные endpoints и не зависеть от MVC.

**Где реализовать проверку специфических параметров одного endpoint?** В endpoint filter либо в соответствующем validation mechanism.

## 8. Exception Handling

Основной механизм глобального перехвата исключений — `ExceptionHandlerMiddleware`.

C#

```csharp
builder.Services.AddProblemDetails();

var app = builder.Build();

app.UseExceptionHandler();
```

Ключевые тезисы:

- Необработанные исключения обычно должны попадать в глобальный handler.

- Для публичного API предпочтителен стандартизированный ответ `ProblemDetails`.

- Не нужно раскрывать stack trace и внутренние детали ошибок клиенту.

- Логировать исключения следует с контекстом запроса и trace ID.

- Бизнес-ошибки, такие как отсутствие сущности, не обязательно должны представляться исключениями.

- Exception Filters действуют в пределах MVC, а не всего ASP.NET Core pipeline.

**Критически важный Senior-нюанс:** Если response headers уже отправлены клиенту (`Response.HasStarted`), невозможно просто заменить статус ответа на HTTP 500 и отправить новый `ProblemDetails`.

При streaming исключение после начала отправки ответа требует отдельного подхода: прекращения передачи, завершения соединения или обработки ошибок на уровне формата потока.

## 9. Request / Response Streaming

Streaming позволяет обрабатывать данные постепенно, без полной буферизации payload в оперативной памяти.

**Request Streaming**

Можно читать тело запроса из:

- `HttpRequest.Body` — `Stream`.

- `HttpRequest.BodyReader` — `PipeReader`.

**Response Streaming**

Можно писать непосредственно в:

- `HttpResponse.Body` — `Stream`.

- `HttpResponse.BodyWriter` — `PipeWriter`.

Пример:

C#

```csharp
app.MapGet("/download", async (
    HttpContext context,
    CancellationToken ct) =>
{
    context.Response.ContentType =
        "application/octet-stream";

    await using var file = File.OpenRead("data.bin");

    await file.CopyToAsync(
        context.Response.Body, ct);
});
```

Основные преимущества:

- Меньше memory pressure.

- Более быстрый time-to-first-byte при подходящей обработке.

- Возможность работать с очень большими payload.

- Поддержка backpressure на уровне потокового I/O.

**Senior-нюансы:**

- Streaming не означает полного отсутствия буферизации: её могут выполнять middleware, сервер или reverse proxy.

- Нельзя игнорировать cancellation.

- Не следует копировать весь входной поток в `MemoryStream`, если требуется именно потоковая обработка.

- Нужно учитывать скорость потребления данных клиентом и не производить их без ограничений.

## 10. Cancellation при client disconnect

Когда клиент разрывает соединение, Kestrel может сигнализировать об отмене через:

C#

```csharp
HttpContext.RequestAborted
```

CancellationToken можно передать в:

- EF Core database queries.

- HttpClient requests.

- Stream operations.

- Асинхронные операции приложения.

Пример:

C#

```csharp
app.MapGet("/users/{id:int}", async (
    int id,
    AppDbContext db,
    CancellationToken ct) =>
{
    return await db.Users
        .AsNoTracking()
        .FirstOrDefaultAsync(x => x.Id == id, ct);
});
```

Основные тезисы:

- `CancellationToken` не отменяет операцию принудительно, а сигнализирует о необходимости отмены.

- Операция должна поддерживать cancellation и реагировать на токен.

- Отключение клиента не гарантирует моментальную отмену выполняющегося SQL-запроса.

- CancellationToken нужно распространять через все подходящие асинхронные вызовы.

- `OperationCanceledException` при отмене клиентом обычно не рассматривают как обычную серверную ошибку HTTP 500.

**Критически важный Senior-нюанс:** Не все операции следует отменять при отключении клиента.

Например, если платёж уже принят к исполнению и бизнес-операция должна завершиться независимо от HTTP-соединения, её жизненный цикл нужно отделить от `RequestAborted`.

---

## Самые частые вопросы на Senior-собеседовании

---

---

---

---

---

---

---

**Главное для уровня Senior:** важно не только знать последовательность обработки запроса, но и понимать, как Kestrel, ThreadPool, middleware, routing, database I/O и cancellation взаимодействуют под нагрузкой. Именно на этих взаимосвязях обычно строятся практические вопросы о latency, scalability и production troubleshooting.
