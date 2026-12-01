# .NET / C# — Asynchronous Programming

Краткий разбор всех 11 тем для технического интервью Senior .NET Developer. Акцент на механизмах работы, различиях, типичных ошибках и нюансах, которые часто проверяют на собеседованиях.

## 1. async/await: State Machine и механизм выполнения

- `async` не создаёт новый поток.

- Компилятор преобразует `async`-метод в state machine, реализующую `IAsyncStateMachine`.

- `await` проверяет, завершена ли ожидаемая операция. Если завершена — выполнение продолжается синхронно.

- Если операция не завершена, регистрируется continuation, управление возвращается вызывающему коду.

- После завершения операции continuation возобновляет state machine.

- `async`-метод начинает выполняться синхронно до первого `await`, ожидающего незавершённую операцию.

**Важный нюанс:** `await` не гарантирует переключения потока. Продолжение может выполняться на том же или другом потоке.

C#

```csharp
async Task<int> GetValueAsync()
{
    Console.WriteLine("Before");

    await Task.Delay(100);

    Console.WriteLine("After");

    return 42;
}
```

`Task.Delay` не блокирует поток на 100 мс.

**Senior-level:** понимать, что state machine и async infrastructure имеют overhead, но само по себе наличие `async`/`await` не означает обязательного heap allocation на каждом вызове.

## 2. Task vs Thread vs ThreadPool

|  | Назначение |
| --- | --- |
| `Thread` | Реальный управляемый поток ОС с собственным стеком |
| `ThreadPool` | Пул переиспользуемых рабочих потоков |
| `Task` | Абстракция асинхронной операции и её результата |

- `Task` не обязательно связан с отдельным потоком.

- `Task.Run()` ставит делегат на выполнение в ThreadPool.

- Асинхронный I/O обычно не удерживает поток во время ожидания операции.

- `Thread` полезен, когда требуется выделенный поток с контролируемым жизненным циклом.

- ThreadPool управляет числом рабочих потоков и динамически адаптирует их количество.

**Частый вопрос:** создаёт ли `Task.Run` новый поток?

Нет. Обычно работа выполняется существующим или вновь добавленным рабочим потоком ThreadPool.

**Senior-level:** различать конкурентное выполнение задач, параллельное выполнение на CPU и асинхронное ожидание I/O.

## 3. Task vs ValueTask

`Task<T>` — reference type, `ValueTask<T>` — value type.

`ValueTask<T>` позволяет избежать выделения нового `Task<T>` в некоторых сценариях, особенно если результат часто доступен синхронно.

C#

```csharp
public ValueTask<int> GetAsync()
{
    if (_cache.TryGetValue("key", out int value))
        return ValueTask.FromResult(value);

    return new ValueTask<int>(LoadAsync());
}
```

Главные нюансы:

- `ValueTask` не означает гарантированное отсутствие allocations.

- Может представлять синхронный результат, `Task` или `IValueTaskSource`.

- В отличие от `Task`, произвольный `ValueTask` нельзя безопасно ожидать повторно или использовать одновременно несколькими потребителями.

- `ValueTask` может быть больше по размеру и дороже при копировании.

**Senior-level:** по умолчанию выбирать `Task`. `ValueTask` использовать после измерений на hot path, особенно при высокой доле синхронных завершений.

## 4. SynchronizationContext и ExecutionContext

**SynchronizationContext** определяет, где должен выполняться continuation.

- В UI-приложениях часто обеспечивает возвращение в UI thread.

- В ASP.NET Core стандартно отсутствует специализированный `SynchronizationContext`.

- В классическом ASP.NET модель выполнения отличалась.

**ExecutionContext** переносит ambient context:

- `AsyncLocal<T>`;

- контекст tracing, включая `Activity.Current`;

- культуру и другую ambient-информацию.

C#

```csharp
private static readonly AsyncLocal<string> Context = new();

Context.Value = "request-123";

await Task.Delay(100);

// Обычно значение остаётся доступным
Console.WriteLine(Context.Value);
```

**Senior-level:** `SynchronizationContext` и `ExecutionContext` — разные механизмы. `ConfigureAwait(false)` не отключает propagation `ExecutionContext`.

## 5. ConfigureAwait

C#

```csharp
await DoWorkAsync().ConfigureAwait(false);
```

- `ConfigureAwait(false)` сообщает await-механизму, что нет необходимости захватывать текущий `SynchronizationContext` или нестандартный `TaskScheduler` для продолжения.

- В UI-приложениях помогает избежать ненужного возвращения на UI-поток.

- В библиотечном коде часто полезен.

- В ASP.NET Core обычно не даёт существенного эффекта, поскольку специализированного `SynchronizationContext` по умолчанию нет.

**Типичный вопрос:** гарантирует ли `ConfigureAwait(false)` переключение на другой поток?

Нет. Если операция уже завершена, continuation может выполняться синхронно на текущем потоке.

**Senior-level:** `ConfigureAwait(false)` не является универсальным решением deadlock. Правильное устранение sync-over-async важнее.

## 6. CPU-bound vs I/O-bound

**CPU-bound** — ограничение вычислительными ресурсами процессора.

Примеры: вычисление хешей, обработка изображений, сложные расчёты.

C#

```csharp
var result = await Task.Run(() => Calculate());
```

**I/O-bound** — ожидание внешней операции: БД, HTTP, файловой системы.

C#

```csharp
var result = await httpClient.GetStringAsync(url);
```

- Для CPU-bound имеет смысл использовать параллелизм и ThreadPool.

- Для I/O-bound использовать нативные асинхронные API.

- Оборачивать EF Core или HTTP-запрос в `Task.Run` обычно бессмысленно: это расходует дополнительный рабочий поток.

**Senior-level:** `async` повышает масштабируемость I/O workloads, освобождая потоки на время ожидания, но не ускоряет сам внешний сервис.

## 7. CancellationToken и cancellation propagation

`CancellationToken` реализует кооперативную отмену.

- `CancellationTokenSource` инициирует отмену.

- `CancellationToken` передаётся по цепочке вызовов.

- Отмена не прерывает поток принудительно.

- Метод должен сам учитывать запрос на отмену либо передавать токен в поддерживающие отмену API.

C#

```csharp
async Task ProcessAsync(CancellationToken ct)
{
    await LoadDataAsync(ct);

    ct.ThrowIfCancellationRequested();

    await SaveDataAsync(ct);
}
```

Полезные API:

- `CancelAfter()` — запросить отмену по таймауту.

- `CreateLinkedTokenSource()` — объединить несколько источников отмены.

- `ThrowIfCancellationRequested()` — явно проверить отмену.

**Senior-level:** отмена HTTP-запроса не гарантирует отката уже выполненных изменений в БД или внешнем сервисе. Особенно важно понимать границу отменяемости после начала необратимых side effects.

## 8. Task.WhenAll, WhenAny, WaitAsync

| Метод | Семантика |
| --- | --- |
| `Task.WhenAll` | Завершается после завершения всех переданных задач |
| `Task.WhenAny` | Завершается, когда завершится первая задача, независимо от её статуса |
| `Task.WaitAsync` | Позволяет асинхронно ожидать задачу с таймаутом или отменой ожидания |

C#

```csharp
var a = GetUserAsync();
var b = GetOrdersAsync();

await Task.WhenAll(a, b);
```

Операции могут выполняться конкурентно, поскольку обе запущены до `WhenAll`.

Важные нюансы:

- `WhenAll` не создаёт потоки и не запускает заново уже созданные задачи.

- Если несколько задач завершились с ошибками, результирующий `Task.Exception` содержит агрегированные исключения, хотя `await` обычно выбрасывает одно из них.

- `WhenAny` не отменяет остальные задачи.

- `WaitAsync` не обязан отменять underlying operation при истечении таймаута.

**Senior-level:** запуск тысяч HTTP-операций через `WhenAll` без ограничения concurrency может перегрузить внешнюю систему. Использовать `SemaphoreSlim`, `Channel` либо bounded concurrency.

## 9. Async Exception Handling

Исключения внутри `async Task` или `async Task<T>` сохраняются в возвращаемой задаче и наблюдаются при `await`.

C#

```csharp
try
{
    await ProcessAsync();
}
catch (OperationCanceledException)
{
    // Cancellation
}
catch (Exception ex)
{
    // Fault
}
```

Основные правила:

- Исключение при `await` распространяется как обычное исключение.

- Исключения из `async void` нельзя обработать через ожидание задачи; они направляются в контекст выполнения.

- `async void` допустим преимущественно для event handlers.

- `Task.WhenAll` может сохранять несколько ошибок.

- `OperationCanceledException` с корректной связью с отменой позволяет задаче завершиться в состоянии `Canceled`.

**Senior-level:** fire-and-forget без наблюдения ошибок может привести к потере информации о сбоях, использованию уже уничтоженного DI scope и неконтролируемому жизненному циклу операций.

Для фоновой работы предпочтительнее `BackgroundService` или управляемая очередь.

## 10. ThreadPool Starvation и sync-over-async

**ThreadPool starvation** возникает, когда доступных рабочих потоков недостаточно для своевременного выполнения поступающей работы.

Типичный антипаттерн:

C#

```csharp
public string GetData()
{
    return GetDataAsync().Result;
}
```

Или:

C#

```csharp
GetDataAsync().GetAwaiter().GetResult();
```

Проблемы:

- Поток блокируется на ожидании.

- При большом числе запросов ThreadPool может оказаться перегружен блокирующими операциями.

- Новые задачи и continuations ожидают доступных потоков.

- Увеличиваются latency и время обработки очереди.

В UI и других контекстах с ограниченной диспетчеризацией возможен deadlock.

В ASP.NET Core классический deadlock из-за возврата в `SynchronizationContext` обычно не возникает, но starvation остаётся реальной проблемой.

**Senior-level:** смотреть ThreadPool queue length, количество потоков, CPU usage, thread dumps и blocking call stacks.

Не следует просто увеличивать минимальное количество потоков, не выяснив причину блокировок.

## 11. Асинхронные потоки IAsyncEnumerable<T>

`IAsyncEnumerable<T>` позволяет получать элементы постепенно, асинхронно ожидая следующий элемент.

C#

```csharp
async IAsyncEnumerable<int> GenerateAsync(
    [EnumeratorCancellation] CancellationToken ct = default)
{
    for (int i = 0; i < 10; i++)
    {
        await Task.Delay(100, ct);
        yield return i;
    }
}

await foreach (var item in GenerateAsync(ct))
{
    Console.WriteLine(item);
}
```

Отличия:

- `IEnumerable<T>` — синхронная итерация.

- `Task<List<T>>` — асинхронное получение всей коллекции.

- `IAsyncEnumerable<T>` — асинхронное получение элементов по мере готовности.

Применение:

- Streaming из БД.

- Чтение больших наборов данных.

- Обработка сетевых потоков.

- Постепенная выдача результатов API.

**Senior-level:** понимать, что `IAsyncEnumerable<T>` не гарантирует автоматической параллельности, а `await foreach` обычно последовательно ожидает элементы. Также важно учитывать освобождение ресурсов, cancellation и время удержания соединений с БД.

---

## Что особенно важно знать на Senior-интервью

Это пять типичных проверочных вопросов, объединяющих перечисленные темы.

1

**Почему `async/await` масштабируется лучше синхронного I/O?**

Потому что на время ожидания неблокирующего I/O не требуется удерживать рабочий поток. Он может обслуживать другие запросы.

---

2

**Чем concurrency отличается от parallelism?**

Concurrency — перекрывающееся выполнение операций. Parallelism — фактическое одновременное выполнение на нескольких вычислительных ресурсах.

---

3

**Почему `Task.Run` внутри ASP.NET Core может ухудшить performance?**

Перекладывание обычной I/O-операции на ThreadPool добавляет scheduling overhead и нагрузку на пул, не ускоряя I/O.

---

4

**Как ограничивать параллельное выполнение 10 000 HTTP-запросов?**

Ограничивать число одновременных операций через `SemaphoreSlim`, `Parallel.ForEachAsync` или bounded `Channel`. Учитывать лимиты соединений и downstream-сервисов.

---

5

**Что происходит, когда клиент закрывает HTTP-соединение посреди обработки?**

В ASP.NET Core `HttpContext.RequestAborted` сигнализирует отмену. Приложение должно передавать токен в поддерживающие отмену операции и корректно учитывать уже совершённые side effects.

Ключевой критерий уровня Senior — уметь объяснить не только работу `async/await`, но и последствия выбранного подхода для **thread utilization, throughput, P99 latency, cancellation, resource lifetime и поведения приложения под высокой нагрузкой**.
