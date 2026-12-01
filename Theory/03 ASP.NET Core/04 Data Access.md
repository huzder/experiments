# ASP.NET Core — Data Access

Конспект для подготовки к техническому интервью Senior Fullstack .NET Developer.

Разберём все 11 тем: основные механизмы, особенности реализации, ограничения, типичные проблемы и нюансы, которые важно понимать на Senior-уровне.

## 1. EF Core Architecture

**Entity Framework Core** — ORM, которая преобразует LINQ-запросы в SQL, материализует результаты в .NET-объекты и управляет изменениями сущностей.

Основные компоненты:

- **DbContext** — Unit of Work, управляет запросами, отслеживанием изменений и сохранением.

- **DbSet<T>** — точка входа для запросов к сущностям.

- **ChangeTracker** — отслеживает состояния и изменения объектов.

- **Model Metadata** — описывает сущности, свойства, ключи, отношения и mappings.

- **Query Provider** — преобразует LINQ expression trees в запросы к базе.

- **Database Provider** — реализует специфичное для PostgreSQL, SQL Server и других БД поведение.

Упрощённый жизненный цикл:

**LINQ Expression Tree**

**Query Translation / Compilation**

**SQL + Parameters**

**ADO.NET / Database**

**Materialization + Optional Tracking**

**Что важно на интервью:**

- EF Core не исполняет LINQ непосредственно в базе — он переводит поддерживаемые выражения в SQL.

- `SaveChanges()` группирует изменения, формирует SQL-команды и обычно выполняет их в транзакции.

- `DbContext` поддерживает Identity Map: внутри tracking-контекста одна сущность с определённым первичным ключом представлена одним экземпляром объекта.

- EF Core не гарантирует оптимальный SQL для любого LINQ-запроса. Сгенерированный SQL и execution plan нужно анализировать.

## 2. Change Tracking vs No Tracking

EF Core может отслеживать состояние загруженных сущностей.

Основные состояния:

| State | Значение |
| --- | --- |
| `Detached` | Не отслеживается |
| `Unchanged` | Загружена, не изменена |
| `Added` | Требуется INSERT |
| `Modified` | Требуется UPDATE |
| `Deleted` | Требуется DELETE |

Пример:

C#

```csharp
// Tracking
var user = await db.Users
    .FirstAsync(x => x.Id == id);

user.Name = "Alex";
await db.SaveChangesAsync();

// No Tracking
var dto = await db.Users
    .AsNoTracking()
    .Where(x => x.Id == id)
    .Select(x => new UserDto(x.Id, x.Name))
    .FirstAsync();
```

**Tracking:**

- Поддерживает автоматическое обнаружение изменений.

- Сохраняет identity resolution.

- Требует дополнительной памяти для состояния сущностей и snapshots.

**No Tracking:**

- Обычно эффективнее для read-only запросов, возвращающих сущности.

- Не обеспечивает обычное автоматическое сохранение изменений.

- Может создать несколько экземпляров одной сущности с одинаковым ключом.

Есть промежуточный вариант:

C#

```csharp
.AsNoTrackingWithIdentityResolution()
```

Он устраняет дубликаты экземпляров внутри результата запроса, но не добавляет сущности в ChangeTracker основного контекста.

**Senior-нюанс:** проекция непосредственно в DTO часто эффективнее загрузки целых сущностей. Если проекция содержит только скалярные значения, tracking сущностей не нужен.

## 3. DbContext Lifetime & Concurrency

`DbContext` **не является thread-safe**.

Типичная регистрация:

C#

```csharp
services.AddDbContext<AppDbContext>(
    options => options.UseNpgsql(connectionString));
```

По умолчанию lifetime — `Scoped`.

В ASP.NET Core один HTTP-запрос обычно получает один scope и один экземпляр контекста для каждого зарегистрированного scoped-сервиса.

Ключевые моменты:

- Нельзя параллельно выполнять операции через один `DbContext`.

- Контекст должен иметь короткий жизненный цикл.

- Нельзя хранить scoped `DbContext` напрямую в singleton.

- Для background workers необходимо явно создавать scope или использовать `IDbContextFactory<T>`.

Типичная ошибка:

C#

```csharp
await Task.WhenAll(
    db.Users.ToListAsync(),
    db.Orders.ToListAsync());
```

Один контекст используется двумя конкурентными операциями.

Правильный вариант — последовательное выполнение либо независимые контексты.

C#

```csharp
await using var db1 =
    await factory.CreateDbContextAsync();

await using var db2 =
    await factory.CreateDbContextAsync();

await Task.WhenAll(
    db1.Users.ToListAsync(),
    db2.Orders.ToListAsync());
```

**Senior-нюанс:** DbContext pooling (`AddDbContextPool`) и connection pooling — два разных механизма. Первый переиспользует экземпляры контекста, второй — физические подключения к БД.

## 4. Lazy / Eager / Explicit Loading

Три стратегии загрузки связанных сущностей.

| Стратегия | Поведение | Риск |
| --- | --- | --- |
| Eager | Загрузка отношений вместе с основным запросом | Большой JOIN, дублирование данных |
| Lazy | Загрузка при обращении к navigation property | N+1, неожиданные запросы |
| Explicit | Отдельная загрузка по команде | Дополнительные round trips |

**Eager Loading:**

C#

```csharp
var orders = await db.Orders
    .Include(o => o.Items)
    .ToListAsync();
```

**Explicit Loading:**

C#

```csharp
await db.Entry(order)
    .Collection(o => o.Items)
    .LoadAsync();
```

**Lazy Loading** требует соответствующей конфигурации, например proxies или `ILazyLoader`; по умолчанию он не включён.

Для нескольких коллекций стоит понимать:

C#

```csharp
.AsSplitQuery()
```

Split Query помогает избежать cartesian explosion от нескольких collection JOIN, но выполняет дополнительные SQL-запросы и имеет свои компромиссы по согласованности и latency.

## 5. N+1 Queries

Одна из наиболее распространённых проблем ORM.

Пример:

C#

```csharp
var orders = await db.Orders.ToListAsync();

foreach (var order in orders)
{
    Console.WriteLine(order.Customer.Name);
}
```

При включённом lazy loading возможен один запрос за списком заказов и ещё N запросов за клиентами.

При большой нагрузке это приводит к:

- Росту количества database round trips.

- Увеличению latency.

- Дополнительной нагрузке на connection pool и БД.

Варианты решения:

C#

```csharp
var orders = await db.Orders
    .Select(o => new
    {
        o.Id,
        CustomerName = o.Customer.Name
    })
    .ToListAsync();
```

Также применимы `Include`, явная batch-загрузка и изменение границ получения данных.

**Senior-нюанс:** N+1 может возникнуть без lazy loading — например, когда приложение вручную вызывает отдельный repository-метод внутри цикла.

## 6. LINQ-to-SQL Translation

EF Core строит SQL на основе expression trees.

C#

```csharp
var users = await db.Users
    .Where(x => x.Age > 18)
    .OrderBy(x => x.Name)
    .Select(x => new { x.Id, x.Name })
    .ToListAsync();
```

Ожидаемая структура SQL:

SQL

```sql
SELECT id, name
FROM users
WHERE age > 18
ORDER BY name;
```

Важно понимать:

- `IQueryable<T>` хранит описание запроса, а не готовый результат.

- `ToListAsync`, `FirstAsync`, `CountAsync` и подобные terminal operations вызывают выполнение запроса.

- `AsEnumerable()` переводит дальнейшую LINQ-обработку в клиентскую сторону.

- Не всякий C#-код может быть транслирован в SQL.

- EF Core допускает ограниченную клиентскую обработку в верхней проекции, но обычно выбрасывает исключение при нетранслируемых выражениях в фильтрах.

Для диагностики:

C#

```csharp
var sql = query.ToQueryString();
```

**Senior-нюанс:** важно понимать, что написанный LINQ не равен фактической стратегии исполнения БД. Даже корректный SQL может использовать плохой execution plan.

## 7. Compiled Queries

EF Core кэширует скомпилированные формы обычных запросов, но при каждом вызове остаются некоторые расходы на обработку дерева выражения и поиск в кэше.

Compiled Queries позволяют заранее создать делегат:

C#

```csharp
private static readonly Func<AppDbContext, int, Task<User?>>
    GetUser = EF.CompileAsyncQuery(
        (AppDbContext db, int id) =>
            db.Users.FirstOrDefault(x => x.Id == id));
```

Использование:

C#

```csharp
var user = await GetUser(db, id);
```

Основные тезисы:

- Уменьшают накладные расходы EF Core на выполнение повторяющихся запросов.

- Не заменяют индексы и оптимизацию SQL.

- Полезны главным образом на часто вызываемых и относительно недорогих запросах.

- Привязаны к определённой модели EF Core.

**Senior-нюанс:** compiled queries не обязательно улучшают производительность тяжёлых запросов. Если почти всё время уходит на выполнение SQL и передачу данных, выигрыш может быть незначительным.

## 8. Transactions & Concurrency Tokens

### Transactions

`SaveChanges()` по умолчанию использует транзакцию для набора изменений, если провайдер поддерживает транзакции.

Для нескольких операций можно использовать явную транзакцию:

C#

```csharp
await using var tx =
    await db.Database.BeginTransactionAsync();

try
{
    account.Balance -= amount;
    recipient.Balance += amount;

    await db.SaveChangesAsync();
    await tx.CommitAsync();
}
catch
{
    await tx.RollbackAsync();
    throw;
}
```

При работе с транзакциями важно понимать:

- ACID и уровни изоляции.

- Когда действительно нужна явная транзакция.

- Почему долгие транзакции увеличивают contention.

- Разницу между транзакцией в одной БД и распределённой транзакцией.

- Влияние retry execution strategies на ручное управление транзакциями.

### Optimistic Concurrency

EF Core поддерживает optimistic concurrency через concurrency tokens.

Пример для PostgreSQL — системная колонка `xmin`, которую можно использовать как concurrency token через Npgsql.

Принцип работы:

1. Загружаем сущность вместе с concurrency token.

2. Изменяем сущность.

3. Выполняем UPDATE с проверкой исходного token.

4. Если обновлено 0 строк, EF Core выбрасывает `DbUpdateConcurrencyException`.

Упрощённый SQL:

SQL

```sql
UPDATE products
SET price = 150
WHERE id = 10 AND xmin = 12345;
```

Это защищает от незаметной перезаписи изменений другого пользователя.

**Senior-нюанс:** optimistic concurrency не гарантирует автоматическое разрешение конфликта. Нужно выбрать стратегию: отказ, повтор операции, merge или повторное чтение с применением бизнес-правил.

Также concurrency tokens не заменяют транзакции и подходящий уровень изоляции.

## 9. Bulk Operations

Обычный EF Core ориентирован прежде всего на работу с сущностями и ChangeTracker.

При массовых изменениях отслеживание тысяч объектов может быть дорогостоящим.

### ExecuteUpdate / ExecuteDelete

C#

```csharp
await db.Users
    .Where(x => !x.IsActive)
    .ExecuteDeleteAsync();
```

C#

```csharp
await db.Products
    .Where(x => x.CategoryId == categoryId)
    .ExecuteUpdateAsync(setters => setters
        .SetProperty(x => x.Price, x => x.Price * 1.1m));
```

Особенности:

- Выполняются непосредственно в БД.

- Не требуют загрузки сущностей.

- Обходят ChangeTracker.

- Выполняются сразу, без `SaveChanges()`.

- Не применяют автоматически обычную проверку concurrency tokens.

**Ключевой риск:** отслеживаемые сущности в том же `DbContext` могут сохранить устаревшие значения после bulk-операции.

### Bulk Insert

Для крупных объёмов вставки возможны:

- Пакетный `SaveChanges()`.

- Сторонние bulk-библиотеки.

- Raw SQL.

- PostgreSQL `COPY` через Npgsql.

**Senior-нюанс:** `ExecuteUpdate` — не универсальная замена `SaveChanges()`. Он не выполняет обычную обработку состояний сущностей, а несколько вызовов `ExecuteUpdate` не объединяются автоматически в одну общую транзакцию.

## 10. EF Core vs Dapper vs Raw SQL

Это вопрос выбора подходящего уровня абстракции.

| Критерий | EF Core | Dapper | Raw SQL / ADO.NET |
| --- | --- | --- | --- |
| Change Tracking | Да | Нет | Нет |
| LINQ-to-SQL | Да | Нет | Нет |
| Миграции | Да | Нет встроенных | Нет встроенных |
| Контроль SQL | Частичный / Raw SQL | Полный | Полный |
| Mapping | Автоматический ORM | Лёгкий mapping | Вручную или собственный |
| Накладные расходы | Выше в ряде сценариев | Обычно низкие | Минимальные на уровне абстракции |

### Когда выбрать EF Core

- Сложная доменная модель.

- CRUD с relationships.

- Необходим Change Tracking.

- Важна скорость разработки и поддерживаемость.

### Когда выбрать Dapper

- Read-heavy workloads.

- SQL-запросы сложные и оптимизируются вручную.

- Нужен предсказуемый SQL.

- Не требуется tracking.

### Когда выбрать Raw SQL

- Специфичные возможности PostgreSQL.

- Сложные CTE, оконные функции и специализированные операции.

- Bulk import через низкоуровневые механизмы.

- Сценарии, где нужен полный контроль выполнения.

**Senior-нюанс:** EF Core и Dapper не являются взаимоисключающими. Их можно сочетать в одном приложении: EF Core для командной модели, Dapper для отдельных сложных read queries.

При этом Dapper сам по себе не гарантирует более быстрый запрос: зачастую основная стоимость находится в SQL execution, I/O и передаче данных.

## 11. Connection Pooling

Connection Pooling — переиспользование физических подключений к базе данных.

Создание нового физического подключения относительно дорого: сетевое соединение, аутентификация, инициализация сессии.

С пулом подключения возвращаются для повторного использования.

Request A

Request B

Request C

**ADO.NET / Npgsql Connection Pool**

Conn 1

Conn 2

Conn 3

**PostgreSQL**

Основные тезисы:

- EF Core использует connection pooling ADO.NET-провайдера.

- `DbContext` обычно открывает подключение непосредственно перед операцией и закрывает после неё.

- `Dispose()` контекста освобождает его ресурсы, а закрытое pooled-подключение обычно возвращается в пул.

- Размер пула ограничен.

- Если свободных подключений нет, новый запрос может ожидать подключения до таймаута.

### Типичные проблемы

**Connection Pool Exhaustion** возникает, например, из-за:

- Долгих транзакций.

- Медленных запросов.

- Утечек соединений.

- Чрезмерной параллельности.

- Большого числа экземпляров приложения, каждый со своим пулом.

Важный пример: 20 экземпляров сервиса × максимальный пул 100 подключений = потенциально до 2000 физических подключений к PostgreSQL.

Для PostgreSQL часто используется PgBouncer, но необходимо учитывать режим pooling и совместимость с session-level state и prepared statements.

**Senior-нюанс:** увеличение размера connection pool не обязательно решает проблему. Оно может усилить нагрузку на PostgreSQL. Сначала нужно проверить длительность запросов, транзакций и фактическую потребность в конкурентных подключениях.

---

## Что особенно важно помнить на Senior-интервью

| Вопрос интервьюера | Основной тезис ответа |
| --- | --- |
| Почему `DbContext` не thread-safe? | Mutable ChangeTracker, состояние контекста и ограничения конкурентных операций |
| Когда использовать `AsNoTracking()`? | При read-only загрузке сущностей, когда tracking не нужен |
| Как диагностировать N+1? | SQL logging, EF Core diagnostics, количество запросов на операцию |
| Почему `Include()` может ухудшить performance? | Cartesian explosion, широкие JOIN, избыточная передача данных |
| Почему `AsSplitQuery()` не всегда лучше? | Дополнительные round trips и потенциальные проблемы согласованности |
| Когда использовать compiled queries? | На измеренных hot paths, где значим overhead EF Core |
| Как предотвратить lost update? | Concurrency token, подходящая транзакционная стратегия либо атомарный UPDATE |
| Почему `ExecuteUpdate()` опасно смешивать с tracking? | ChangeTracker не синхронизируется автоматически |
| Когда Dapper лучше EF Core? | Когда требуется явный контроль SQL и нет необходимости в полноценной ORM |
| Почему растёт latency при увеличении числа запросов? | Pool saturation, lock contention, медленный SQL, рост очередей |
| Что важнее: оптимизация LINQ или SQL? | Сначала измерение и анализ фактического SQL и execution plan |

## Практический кейс Senior-уровня

**Ситуация:** ASP.NET Core API работает с PostgreSQL через EF Core. При увеличении нагрузки с 200 до 1000 RPS P99 latency выросла с 100 мс до 3 секунд.

Как рассуждать:

1. Проверить метрики latency, throughput и количество запросов к БД на один HTTP-запрос.

2. Проверить saturation connection pool и количество активных соединений.

3. Найти медленные SQL через `pg_stat_statements`.

4. Проверить execution plans через `EXPLAIN (ANALYZE, BUFFERS)`.

5. Исключить N+1, избыточный tracking и слишком большие результаты.

6. Исследовать длительность транзакций, lock waits и конкурентность.

7. Применить оптимизацию с последующим нагрузочным тестированием.

На Senior-уровне от тебя ожидается не просто знание `AsNoTracking`, `Include` или `ExecuteUpdate`, а способность объяснить, **какую проблему решает конкретный инструмент, какие у него ограничения и как доказать улучшение измерениями**.
