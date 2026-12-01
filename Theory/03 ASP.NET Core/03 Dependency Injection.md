# ASP.NET Core — Dependency Injection

Основные тезисы для подготовки к Senior .NET Developer interview. Акцент на внутренних механизмах, типичных ошибках, архитектурных компромиссах и практических вопросах.

## 1. Singleton / Scoped / Transient

В ASP.NET Core встроенный DI-контейнер управляет созданием объектов, их зависимостями и временем жизни.

| Lifetime | Когда создаётся | Когда освобождается |
| --- | --- | --- |
| `Singleton` | При первом разрешении или регистрации готового экземпляра | При завершении приложения, если контейнер владеет экземпляром |
| `Scoped` | При первом разрешении внутри scope | При уничтожении scope |
| `Transient` | При каждом запросе зависимости | При уничтожении владеющего scope/container, если контейнер отслеживает экземпляр |

**Singleton**

- Один экземпляр на конкретный DI-контейнер.

- Используется для stateless-сервисов, кэшей, shared resources.

- Должен обеспечивать thread safety при наличии изменяемого состояния.

- Создание через DI singleton factory выполняется контейнером один раз.

**Scoped**

- Один экземпляр на scope.

- В ASP.NET Core обычно scope создаётся на каждый HTTP request.

- Типичный пример — `DbContext`.

- Scope не обязательно привязан к HTTP-запросу: его можно создать вручную.

**Transient**

- Новый экземпляр при каждом разрешении зависимости.

- Подходит для легковесных stateless-сервисов.

- Не означает автоматическое немедленное освобождение объекта после использования.

- `IDisposable` transient-объекты, созданные контейнером, могут удерживаться до уничтожения scope.

**Senior-level nuance:** Transient, внедрённый в Singleton через конструктор, фактически живёт столько же, сколько Singleton, если Singleton удерживает ссылку.

---

## 2. Lifetime mismatch

Lifetime mismatch — ситуация, когда время жизни зависимостей не соответствует предполагаемой модели использования.

Классический пример:

C#

```csharp
builder.Services.AddSingleton<OrderService>();
builder.Services.AddScoped<AppDbContext>();

public class OrderService(AppDbContext dbContext)
{
}
```

Singleton зависит от Scoped-сервиса.

Почему это проблема:

- Scoped-зависимость может удерживаться значительно дольше предполагаемого времени жизни.

- `DbContext` не является thread-safe.

- Состояние Change Tracker может накапливаться.

- Возможны ошибки конкурентного доступа.

При включённой `ValidateScopes` контейнер обнаруживает такое нарушение.

В Development эта проверка обычно включена по умолчанию при стандартной настройке host.

**Важно:** Scoped → Transient и Scoped → Singleton допустимы. Singleton → Transient тоже технически допустим, но может приводить к captive dependency.

---

## 3. Captive Dependencies

Captive dependency — зависимость с более коротким предполагаемым lifetime, которую удерживает долгоживущий объект.

Пример:

C#

```csharp
builder.Services.AddSingleton<ReportService>();
builder.Services.AddTransient<ReportBuilder>();
```

Если `ReportService` получает `ReportBuilder` через конструктор и сохраняет его в поле, экземпляр `ReportBuilder` будет удерживаться Singleton-сервисом.

Это не обязательно ошибка. Проблема возникает, если `ReportBuilder` содержит mutable state или ресурсы, рассчитанные на короткое использование.

**Разница:**

- Lifetime mismatch — несоответствие жизненных циклов зависимостей.

- Captive dependency — практическое последствие, при котором долгоживущий объект удерживает короткоживущую зависимость.

**Что спрашивают:** почему `AddTransient` не гарантирует создание нового объекта на каждый HTTP-запрос?

Потому что Transient создаётся при разрешении зависимости, а не автоматически при каждом запросе или вызове метода.

---

## 4. Thread Safety Singleton-сервисов

Singleton используется несколькими HTTP-запросами одновременно.

Пример ошибки:

C#

```csharp
public class CounterService
{
    private int _counter;

    public int Increment()
    {
        return ++_counter;
    }
}
```

Оператор `++` не является атомарным. Возможен race condition.

Исправление:

C#

```csharp
public class CounterService
{
    private int _counter;

    public int Increment()
    {
        return Interlocked.Increment(ref _counter);
    }
}
```

Способы обеспечения thread safety:

- Immutable state.

- `lock` / `Monitor`.

- `Interlocked`.

- Concurrent collections.

- Отказ от общего изменяемого состояния.

**Senior-level nuance:** `ConcurrentDictionary` обеспечивает потокобезопасность собственных операций, но не делает атомарной произвольную последовательность нескольких операций.

Также `GetOrAdd` может вызвать value factory несколько раз при конкуренции, хотя в словаре будет сохранено одно значение для ключа.

---

## 5. Scope Management

Scope — граница, в которой контейнер повторно использует Scoped-зависимости и управляет их освобождением.

Создание scope вручную:

C#

```csharp
public class OrderProcessor(
    IServiceScopeFactory scopeFactory)
{
    public async Task ProcessAsync()
    {
        await using var scope =
            scopeFactory.CreateAsyncScope();

        var db = scope.ServiceProvider
            .GetRequiredService<AppDbContext>();

        // Work with DbContext
    }
}
```

Основные тезисы:

- Каждый новый scope получает собственные Scoped-экземпляры.

- Singleton общий между scope в пределах контейнера.

- Scope не создаётся автоматически для каждого `Task`.

- `IServiceScopeFactory` позволяет создать независимый scope.

- `CreateAsyncScope()` подходит для зависимостей с `IAsyncDisposable`.

**Важный нюанс:** встроенный DI не поддерживает иерархическое наследование scoped-экземпляров. Вложенный scope независим от родительского.

Не следует создавать scope без необходимости. Если зависимость можно получить обычной constructor injection, это предпочтительнее.

---

## 6. DI и Background Services

`BackgroundService` регистрируется как Singleton.

Поэтому нельзя напрямую внедрять Scoped `DbContext` в конструктор background worker.

Правильная реализация:

C#

```csharp
public class OrderWorker(
    IServiceScopeFactory scopeFactory)
    : BackgroundService
{
    protected override async Task ExecuteAsync(
        CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            await using var scope =
                scopeFactory.CreateAsyncScope();

            var processor = scope.ServiceProvider
                .GetRequiredService<OrderProcessor>();

            await processor.ProcessAsync(stoppingToken);

            await Task.Delay(1000, stoppingToken);
        }
    }
}
```

`OrderProcessor` может быть Scoped и получать `DbContext` через конструктор.

Основные правила:

- Создавать отдельный scope для независимой единицы работы.

- Не переиспользовать один `DbContext` между параллельными задачами.

- Корректно обрабатывать `CancellationToken`.

- Освобождать scope после завершения работы.

- Не сохранять Scoped-сервисы в полях Singleton worker.

**Senior-level nuance:** если worker параллельно обрабатывает 20 сообщений, обычно каждый независимый обработчик должен иметь собственный scope.

---

## 7. Options Pattern / OptionsMonitor / OptionsSnapshot

Options Pattern обеспечивает типизированный доступ к конфигурации.

C#

```csharp
builder.Services.Configure<PaymentOptions>(
    builder.Configuration.GetSection("Payment"));
```

Основные интерфейсы:

| Интерфейс | Lifetime | Обновление конфигурации |
| --- | --- | --- |
| `IOptions<T>` | Singleton | Не предоставляет механизм динамического отслеживания изменений |
| `IOptionsSnapshot<T>` | Scoped | Новое значение для нового scope |
| `IOptionsMonitor<T>` | Singleton | Поддерживает обновление при получении уведомления об изменении конфигурации |

**IOptions**

Подходит для конфигурации, которая не требует динамического обновления.

**IOptionsSnapshot**

- Часто применяется внутри Scoped-сервисов.

- Значения кэшируются в пределах scope.

- Нельзя напрямую внедрять в Singleton.

**IOptionsMonitor**

- Можно использовать в Singleton.

- `CurrentValue` возвращает актуальное кэшированное значение.

- `OnChange` позволяет реагировать на изменения.

- Поддержка reload зависит от источника конфигурации.

Пример:

C#

```csharp
public class PaymentService(
    IOptionsMonitor<PaymentOptions> options)
{
    public decimal GetLimit()
    {
        return options.CurrentValue.Limit;
    }
}
```

Также стоит помнить:

- `ValidateDataAnnotations()`.

- `Validate(...)`.

- `ValidateOnStart()`.

- Named options.

- `IConfigureOptions<T>` и `IPostConfigureOptions<T>`.

**Senior-level nuance:** если несколько связанных настроек используются в одной операции, лучше прочитать `CurrentValue` один раз в начале операции, чтобы изменение конфигурации посередине не привело к использованию двух разных версий.

---

## 8. Service Registration & Application Composition

Регистрация сервисов выполняется через `IServiceCollection`.

C#

```csharp
builder.Services.AddScoped<IOrderService, OrderService>();
builder.Services.AddSingleton<ICacheService, CacheService>();
builder.Services.AddTransient<IEmailFormatter, EmailFormatter>();
```

**Composition Root** — место, где собирается граф зависимостей приложения. В ASP.NET Core это обычно `Program.cs` и вызываемые из него registration extensions.

C#

```csharp
builder.Services.AddApplication();
builder.Services.AddInfrastructure();
builder.Services.AddPersistence();
```

Ключевые моменты:

- Constructor Injection — основной способ внедрения зависимостей.

- Явные зависимости лучше скрытого разрешения сервисов.

- Service Locator считается антипаттерном, если используется вместо нормальной dependency injection.

- Circular dependencies контейнер не может разрешить через обычную конструкторную инъекцию.

- Открытые generics можно регистрировать через `typeof(...)`.

- Для нескольких реализаций одного интерфейса можно использовать `IEnumerable<T>` или keyed services.

Пример:

C#

```csharp
builder.Services.AddScoped(
    typeof(IRepository<>),
    typeof(EfRepository<>));
```

Нюансы встроенного DI:

- Если один интерфейс зарегистрирован несколько раз, обычное разрешение возвращает последнюю регистрацию.

- `IEnumerable<T>` возвращает все регистрации в порядке регистрации.

- `TryAdd` позволяет не перезаписывать уже зарегистрированную реализацию.

- `TryAddEnumerable` полезен при регистрации нескольких реализаций.

- `ValidateOnBuild` проверяет возможность построения поддерживаемых сервисных графов, но не гарантирует обнаружение всех runtime-проблем.

- Не стоит вызывать `BuildServiceProvider()` во время конфигурации сервисов: это может создать второй контейнер и дополнительные экземпляры Singleton.

---

## 9. Типичные вопросы уровня Senior

---

---

---

---

---

---

## 10. Что особенно важно запомнить

Для Senior-собеседования недостаточно знать определения трёх lifetime. Важно уметь объяснить:

1. Как DI-контейнер строит и удерживает граф зависимостей.

2. Почему короткий lifetime регистрации не гарантирует короткий lifetime объекта.

3. Как управлять Scoped-зависимостями в Singleton и background workers.

4. Какие проблемы возникают при совместном использовании `DbContext`.

5. Как влияют на поведение приложения options reload, disposal и validation.

6. Почему неправильные DI-регистрации могут приводить к memory leaks, race conditions и росту потребления ресурсов.

Главная идея: **DI управляет временем жизни создаваемых объектов, но сам по себе не гарантирует их потокобезопасность, правильную архитектуру или корректное использование ресурсов.**
