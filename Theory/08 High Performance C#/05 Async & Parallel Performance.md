# High Performance C# — Async & Parallel Performance

Ключевые тезисы по всем 8 темам для собеседования Senior .NET Developer. Акцент на внутренних механизмах .NET, производительности, ограничениях и практических сценариях.

## 1. ThreadPool tuning и starvation

**ThreadPool** — пул рабочих потоков, управляемый .NET Runtime. Используется для выполнения `Task.Run`, продолжений многих `async`-операций, ThreadPool work items и других задач.

Основные тезисы:

- ThreadPool переиспользует потоки, сокращая затраты на их создание.

- Количество рабочих потоков динамически регулируется, в частности алгоритмом Hill Climbing.

- Увеличение числа потоков не означает пропорционального увеличения производительности.

- ThreadPool starvation — ситуация, когда задачи ожидают свободных потоков, поскольку существующие потоки заняты, часто блокирующими операциями.

- Типичный источник starvation — `Task.Result`, `.Wait()` или другой sync-over-async в серверном коде.

- Runtime способен добавлять потоки при обнаружении некоторых блокировок, но это не устраняет фундаментальную проблему.

- `ThreadPool.SetMinThreads()` иногда помогает с задержками при резком росте нагрузки, но не заменяет устранения блокировок.

**Senior-level нюанс:** `async` не означает выполнение на отдельном потоке. Во время настоящего асинхронного I/O поток не требуется для ожидания завершения операции.

Типичный вопрос: Почему API начинает медленно отвечать при высокой нагрузке, хотя CPU загружен только на 30%?

Ответ: возможен ThreadPool starvation из-за блокирующих операций. Проверяем ThreadPool thread count, queue length, CPU usage, трассировки ожиданий и стеки потоков через `dotnet-counters`, `dotnet-trace`.

## 2. Async overhead

`async/await` удобен для масштабируемого I/O, но имеет определённую стоимость.

Основные тезисы:

- Компилятор преобразует `async`-метод в state machine.

- Если ожидаемая операция уже завершена, продолжение может выполниться синхронно, без приостановки метода.

- Если операция не завершена, необходимо сохранить состояние и зарегистрировать continuation.

- Async state machine не обязательно вызывает heap allocation на каждом вызове.

- Дополнительные расходы могут включать allocation, scheduling, ExecutionContext propagation и работу с continuation.

- `Task.Run` не ускоряет асинхронные I/O-операции: он переносит начало работы в ThreadPool.

- В hot path большое количество мелких асинхронных операций может создавать заметный overhead.

**Senior-level нюанс:** оптимизировать async имеет смысл после профилирования. Удаление `async/await` ради производительности часто не приносит пользы, а иногда меняет семантику исключений и стектрейсов.

Типичный вопрос: Когда async может быть медленнее синхронного кода?

Ответ: при коротких, полностью синхронных вычислениях, где отсутствует реальное ожидание I/O, дополнительные механизмы async не дают преимущества.

## 3. ValueTask и ограничения

`ValueTask<T>` позволяет уменьшать allocations, когда операция часто завершается синхронно.

|  | `Task<T>` | `ValueTask<T>` |
| --- | --- | --- |
| Тип | Reference type | Value type |
| Синхронное завершение | Может использовать кэшированный Task | Может содержать результат непосредственно |
| Повторное ожидание | Поддерживается | Не гарантируется |
| `Task.WhenAll` | Непосредственно | Обычно требуется `AsTask()` |
| Сложность использования | Ниже | Выше |

Основные тезисы:

- `ValueTask<T>` особенно полезен в allocation-sensitive API.

- Может представлять результат, `Task<T>` или источник через `IValueTaskSource<T>`.

- Увеличивает размер возвращаемого значения и сложность обработки.

- Не следует многократно await-ить один `ValueTask`, если конкретный источник явно не гарантирует это.

- Не следует одновременно ожидать один `ValueTask` несколькими consumers.

- `AsTask()` может нивелировать выигрыш по allocations.

**Senior-level нюанс:** `Task<T>` в большинстве прикладных API предпочтительнее. `ValueTask<T>` — инструмент точечной оптимизации, а не универсальная замена `Task<T>`.

## 4. Parallel.ForEachAsync vs Task.WhenAll

Оба механизма позволяют конкурентно выполнять операции, но имеют разные модели управления параллелизмом.

**`Task.WhenAll`** ожидает завершения набора задач, но самостоятельно не ограничивает число уже запущенных операций.

**`Parallel.ForEachAsync`** выполняет обработку элементов с ограничением числа одновременно выполняемых делегатов.

| Критерий | Task.WhenAll | Parallel.ForEachAsync |
| --- | --- | --- |
| Concurrency limit | Нет встроенного лимита | Есть `MaxDegreeOfParallelism` |
| Набор задач | Заранее сформированные задачи | `IEnumerable` / `IAsyncEnumerable` |
| Основной сценарий | Конечный набор независимых операций | Массовая обработка элементов |
| Потребление памяти | Может расти с числом задач | Лучше контролируется |
| Поведение по умолчанию | Все переданные задачи | Обычно лимит по числу процессоров |

Пример ограниченного параллелизма:

C#

```csharp
await Parallel.ForEachAsync(
    items,
    new ParallelOptions
    {
        MaxDegreeOfParallelism = 16,
        CancellationToken = ct
    },
    async (item, token) =>
    {
        await ProcessAsync(item, token);
    });
```

**Senior-level нюанс:** для I/O-bound операций оптимальное количество concurrent requests не определяется количеством CPU cores. Оно зависит от downstream limits, соединений, latency и доступных ресурсов.

Типичный вопрос: Почему `Task.WhenAll` на 10 000 HTTP-запросов может ухудшить производительность?

Ответ: неконтролируемая конкуренция создаёт давление на соединения, память, downstream-сервисы и очереди. Необходимы bounded concurrency, rate limiting или backpressure.

## 5. Lock-free и low-contention подходы

**Lock-free** — алгоритмы, в которых гарантируется системный прогресс: хотя бы одна операция завершится за конечное число шагов даже при конкуренции потоков. Это не означает отсутствия циклов повторных попыток.

Основные тезисы:

- `Interlocked` предоставляет атомарные операции, включая Compare-And-Swap через `CompareExchange`.

- `Volatile` обеспечивает определённые гарантии видимости и упорядочивания, но не превращает составную операцию в атомарную.

- CAS loops позволяют строить некоторые структуры без mutex/monitor.

- Lock-free алгоритмы сложнее из-за ABA problem, memory ordering и повторных попыток.

- Low-contention подходы часто практичнее: уменьшение критических секций, sharding, thread-local aggregation, partitioning.

- Lock-free не всегда быстрее `lock`, особенно при высокой конкуренции или сложных алгоритмах.

Пример атомарного счётчика:

C#

```csharp
private long _counter;

public void Increment()
{
    Interlocked.Increment(ref _counter);
}

public long Read()
{
    return Interlocked.Read(ref _counter);
}
```

**Senior-level нюанс:** главный способ повысить масштабируемость — уменьшить shared mutable state. Замена `lock` на CAS без изменения архитектуры может не улучшить throughput.

## 6. Channels и Pipelines

Это разные инструменты для организации высокопроизводительной обработки данных.

### System.Threading.Channels

Предназначены для асинхронного обмена элементами между producers и consumers.

- `Channel<T>` реализует producer-consumer pattern.

- `BoundedChannel` ограничивает вместимость очереди.

- `UnboundedChannel` не имеет заданного ограничения размера.

- `ChannelReader<T>` и `ChannelWriter<T>` разделяют чтение и запись.

- Поддерживаются multiple producers и multiple consumers.

- Подходят для background processing, task queues и event processing.

C#

```csharp
var channel = Channel.CreateBounded<int>(
    new BoundedChannelOptions(100)
    {
        FullMode = BoundedChannelFullMode.Wait
    });

await channel.Writer.WriteAsync(42, ct);

int value = await channel.Reader.ReadAsync(ct);
```

### System.IO.Pipelines

Предназначены для эффективной потоковой обработки байтов.

- `PipeReader` и `PipeWriter`.

- Минимизируют лишние копирования и управление буферами вручную.

- Работают с `ReadOnlySequence<byte>`.

- Позволяют эффективно обрабатывать частично полученные сообщения.

- Поддерживают встроенные механизмы flow control и backpressure.

**Senior-level нюанс:** `Channels` — для передачи логических элементов работы, `Pipelines` — для работы с потоками байтов, parsing и сетевыми протоколами.

## 7. Backpressure и bounded concurrency

**Backpressure** — механизм, при котором перегруженный consumer ограничивает скорость поступления новых элементов от producer.

Основные тезисы:

- Если скорость поступления выше скорости обработки, очередь растёт.

- Неограниченные очереди могут привести к OOM и увеличению latency.

- Bounded queue позволяет контролировать количество ожидающих элементов.

- При заполнении очереди producer может ждать, получать отказ или применять политику отбрасывания.

- `SemaphoreSlim` позволяет ограничивать concurrent operations.

- `Channel<T>` подходит для ограничения и буферизации потока работы.

- Rate limiting регулирует скорость поступления запросов; concurrency limiting — число одновременно выполняемых операций.

- Little's Law: $L = \lambda W$, где L — среднее количество операций в системе, λ — throughput, W — среднее время пребывания операции в системе.

Пример:

C#

```csharp
using var semaphore = new SemaphoreSlim(10);

await Task.WhenAll(items.Select(async item =>
{
    await semaphore.WaitAsync(ct);

    try
    {
        await ProcessAsync(item, ct);
    }
    finally
    {
        semaphore.Release();
    }
}));
```

Важный нюанс: этот пример ограничивает число одновременно выполняемых `ProcessAsync`, но создаёт задачи для всех элементов. Для огромных или бесконечных потоков лучше использовать `Parallel.ForEachAsync` либо bounded channel.

**Senior-level вопрос:** Что делать, если очередь растёт быстрее, чем workers успевают обрабатывать сообщения?

Ответ: измерить throughput producers и consumers, ограничить входящую нагрузку, применять backpressure, оптимизировать bottleneck и при необходимости горизонтально масштабировать consumers.

## 8. False sharing и contention hotspots

**False sharing** возникает, когда разные потоки изменяют независимые переменные, расположенные в одной cache line процессора.

Условный пример cache line размером 64 байта

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%20118%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%226%22%20y%3D%2234%22%20width%3D%22328%22%20height%3D%2243%22%20rx%3D%225%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.10%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Crect%20x%3D%2210%22%20y%3D%2238%22%20width%3D%2237%22%20height%3D%2235%22%20rx%3D%223%22%20fill%3D%22%230d9488%22%20fill-opacity%3D%220.22%22%2F%3E%3Ctext%20x%3D%2228%22%20y%3D%2260%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3EA%3C%2Ftext%3E%3Crect%20x%3D%2250%22%20y%3D%2238%22%20width%3D%2237%22%20height%3D%2235%22%20rx%3D%223%22%20fill%3D%22%23d97706%22%20fill-opacity%3D%220.22%22%2F%3E%3Ctext%20x%3D%2268%22%20y%3D%2260%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3EB%3C%2Ftext%3E%3Crect%20x%3D%2290%22%20y%3D%2238%22%20width%3D%2237%22%20height%3D%2235%22%20rx%3D%223%22%20fill%3D%22%2394a3b8%22%20fill-opacity%3D%220.09%22%2F%3E%3Ctext%20x%3D%22108%22%20y%3D%2260%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E%C2%B7%3C%2Ftext%3E%3Crect%20x%3D%22130%22%20y%3D%2238%22%20width%3D%2237%22%20height%3D%2235%22%20rx%3D%223%22%20fill%3D%22%2394a3b8%22%20fill-opacity%3D%220.09%22%2F%3E%3Ctext%20x%3D%22148%22%20y%3D%2260%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E%C2%B7%3C%2Ftext%3E%3Crect%20x%3D%22170%22%20y%3D%2238%22%20width%3D%2237%22%20height%3D%2235%22%20rx%3D%223%22%20fill%3D%22%2394a3b8%22%20fill-opacity%3D%220.09%22%2F%3E%3Ctext%20x%3D%22188%22%20y%3D%2260%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E%C2%B7%3C%2Ftext%3E%3Crect%20x%3D%22210%22%20y%3D%2238%22%20width%3D%2237%22%20height%3D%2235%22%20rx%3D%223%22%20fill%3D%22%2394a3b8%22%20fill-opacity%3D%220.09%22%2F%3E%3Ctext%20x%3D%22228%22%20y%3D%2260%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E%C2%B7%3C%2Ftext%3E%3Crect%20x%3D%22250%22%20y%3D%2238%22%20width%3D%2237%22%20height%3D%2235%22%20rx%3D%223%22%20fill%3D%22%2394a3b8%22%20fill-opacity%3D%220.09%22%2F%3E%3Ctext%20x%3D%22268%22%20y%3D%2260%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E%C2%B7%3C%2Ftext%3E%3Crect%20x%3D%22290%22%20y%3D%2238%22%20width%3D%2237%22%20height%3D%2235%22%20rx%3D%223%22%20fill%3D%22%2394a3b8%22%20fill-opacity%3D%220.09%22%2F%3E%3Ctext%20x%3D%22308%22%20y%3D%2260%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E%C2%B7%3C%2Ftext%3E%3Ctext%20x%3D%2228%22%20y%3D%2218%22%20font-size%3D%2211%22%20fill%3D%22%230d9488%22%20text-anchor%3D%22middle%22%3ECPU%201%3C%2Ftext%3E%3Ctext%20x%3D%2268%22%20y%3D%2218%22%20font-size%3D%2211%22%20fill%3D%22%23d97706%22%20text-anchor%3D%22middle%22%3ECPU%202%3C%2Ftext%3E%3Cpath%20d%3D%22M28%2022%20V34%20M68%2022%20V34%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.6%22%20stroke-width%3D%221.2%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%2299%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3EA%20%D0%B8%20B%20%E2%80%94%20%D1%80%D0%B0%D0%B7%D0%BD%D1%8B%D0%B5%20%D0%BF%D0%B5%D1%80%D0%B5%D0%BC%D0%B5%D0%BD%D0%BD%D1%8B%D0%B5%2C%20%D0%BE%D0%B4%D0%BD%D0%B0%20cache%20line%3C%2Ftext%3E%3C%2Fsvg%3E)

Основные тезисы:

- Типичный размер cache line на многих современных CPU — 64 байта.

- Два потока могут изменять разные поля, но конкурировать за одну линию кэша.

- Cache coherence вызывает передачу права на изменение линии между ядрами.

- Производительность ухудшается даже при отсутствии логической гонки данных.

- Решения: padding, разделение данных, per-thread counters, sharding.

- Contention hotspots — участки с высокой конкуренцией за общий ресурс: lock, atomic counter, очередь, память или cache line.

**Senior-level нюанс:** padding увеличивает потребление памяти и может ухудшить cache locality. Применять его стоит только после подтверждения проблемы профилированием.

---

## Что особенно важно уметь объяснить на Senior-интервью

| Вопрос | Ключевой ответ |
| --- | --- |
| Async vs Parallelism? | Async — неблокирующее ожидание, parallelism — одновременное выполнение вычислений |
| Почему async улучшает scalability? | Освобождает потоки на время ожидания I/O |
| Когда нужен ValueTask? | Когда частые синхронные завершения позволяют реально уменьшить allocations |
| Почему ThreadPool starvation? | Потоки заблокированы, продолжения и новые задачи ожидают выполнения |
| Task.WhenAll или Parallel.ForEachAsync? | Зависит от размера набора, желаемой конкуренции и управления ресурсами |
| Как ограничить 10 000 HTTP-запросов? | Bounded concurrency, очередь, лимит downstream-нагрузки |
| Почему lock-free не всегда быстрее? | CAS retries, contention и cache coherence |
| Channels vs Pipelines? | Очередь элементов vs потоковая обработка байтов |
| Как избежать OOM из-за очереди? | Bounded capacity и backpressure |
| Что такое false sharing? | Конкуренция независимых переменных за одну cache line |

Главная идея всего направления: **максимальная производительность достигается не максимальным количеством потоков или задач, а контролируемой конкуренцией, минимизацией contention, allocations и ожиданий ресурсов.**
