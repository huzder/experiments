# .NET / C# — Multithreading & Concurrency

Краткий конспект для технического интервью Senior .NET Developer. По каждой теме — основные механизмы, отличия и нюансы, на которых часто строятся углублённые вопросы.

## 1. Race Conditions, Deadlocks, Livelocks

**Race Condition** — результат операции зависит от порядка выполнения конкурентных потоков.

Классический пример:

C#

```csharp
int counter = 0;

Parallel.For(0, 1000, _ =>
{
    counter++;
});
```

`counter++` — не атомарная операция. Она включает чтение, увеличение и запись. Два потока могут прочитать одинаковое значение и потерять одно обновление.

Решение:

C#

```csharp
Interlocked.Increment(ref counter);
```

**Deadlock** — потоки бесконечно ожидают ресурсы друг друга.

Например:

- Thread A захватил Lock1 и ожидает Lock2.

- Thread B захватил Lock2 и ожидает Lock1.

Предотвращение: единый порядок захвата блокировок, минимизация вложенных блокировок, использование timeout там, где возможно.

**Livelock** — потоки продолжают выполнять действия, но не достигают прогресса. Например, два потока постоянно уступают друг другу ресурс.

**Senior-нюанс:** отсутствие deadlock не гарантирует отсутствие starvation — ситуации, когда отдельный поток долго не получает доступ к ресурсу.

## 2. lock, Monitor, SemaphoreSlim, Mutex

| Механизм | Основное назначение | Особенности |
| --- | --- | --- |
| `lock` | Взаимное исключение | Удобный синтаксис, синхронная блокировка |
| `Monitor` | Взаимное исключение | `TryEnter`, `Wait`, `Pulse` |
| `SemaphoreSlim` | Ограничение параллелизма | `WaitAsync`, счётчик разрешений |
| `Mutex` | Взаимное исключение | Поддерживает межпроцессную синхронизацию |

Пример `lock`:

C#

```csharp
private readonly object _sync = new();

lock (_sync)
{
    // Critical section
}
```

Ключевые тезисы:

- `lock` с обычным объектом основан на `Monitor`; в современных версиях .NET есть также оптимизированный `System.Threading.Lock`.

- `Monitor` реентерабелен: один поток может повторно захватить тот же монитор.

- `SemaphoreSlim` позволяет одновременно пропустить N операций.

- `SemaphoreSlim` не отслеживает владельца блокировки.

- `Mutex` — более тяжёлый примитив, полезный в том числе для синхронизации между процессами.

- Обычный `lock` нельзя удерживать через `await`.

Пример ограничения конкурентных операций:

C#

```csharp
using var semaphore = new SemaphoreSlim(5);

await semaphore.WaitAsync(ct);
try
{
    await ProcessAsync(ct);
}
finally
{
    semaphore.Release();
}
```

**Senior-нюанс:** `SemaphoreSlim(5)` ограничивает число одновременных операций, но не число ожидающих. При большом потоке запросов очередь ожидания может неограниченно расти.

## 3. Interlocked, Volatile, Memory Visibility

**Interlocked** предоставляет атомарные операции над отдельными переменными:

C#

```csharp
Interlocked.Increment(ref counter);
Interlocked.Exchange(ref state, 1);

Interlocked.CompareExchange(
    ref state,
    newValue,
    expectedValue);
```

`CompareExchange` — основа многих lock-free алгоритмов. Замена выполняется только тогда, когда текущее значение совпадает с ожидаемым.

**Volatile** обеспечивает специальные гарантии видимости и порядка операций с памятью:

C#

```csharp
Volatile.Write(ref _isReady, 1);

if (Volatile.Read(ref _isReady) == 1)
{
    // ...
}
```

Важные различия:

- `Interlocked` обеспечивает атомарность соответствующей операции и необходимые memory-ordering гарантии.

- `Volatile.Read/Write` обеспечивают acquire/release semantics.

- `volatile` не делает составные операции атомарными.

- `volatile int counter` не делает `counter++` потокобезопасным.

**Senior-нюанс:** атомарность одного поля не означает атомарность изменения нескольких связанных полей. Для сохранения инвариантов часто нужен `lock` или иной механизм координации.

## 4. .NET Memory Model

Memory Model определяет, какие значения могут наблюдать потоки и какие перестановки операций допустимы.

Основные тезисы:

- CPU и JIT могут переупорядочивать операции в рамках допустимых гарантий.

- У потоков могут быть разные наблюдения за состоянием памяти.

- Обычная запись в поле не создаёт необходимой синхронизации между потоками.

- `lock`, `Interlocked`, `Volatile` создают соответствующие гарантии упорядочивания и видимости.

- Acquire запрещает определённые перестановки последующих операций перед acquire.

- Release запрещает определённые перестановки предшествующих операций после release.

Важное понятие — **happens-before**: отношение порядка, позволяющее рассуждать о видимости изменений между потоками.

Например, выход из `lock` и последующий вход в тот же `lock` обеспечивают необходимую синхронизацию.

**Senior-нюанс:** код, который случайно работает на x64, не обязательно корректен с точки зрения модели памяти .NET и может вести себя иначе на ARM.

## 5. Concurrent Collections

Основные коллекции:

| Коллекция | Назначение |
| --- | --- |
| `ConcurrentDictionary<TKey,TValue>` | Конкурентный доступ по ключу |
| `ConcurrentQueue<T>` | Потокобезопасная FIFO-очередь |
| `ConcurrentStack<T>` | Потокобезопасный LIFO-стек |
| `ConcurrentBag<T>` | Неупорядоченное хранение элементов |
| `BlockingCollection<T>` | Blocking producer-consumer |

Пример:

C#

```csharp
var cache = new ConcurrentDictionary<int, string>();

var value = cache.GetOrAdd(
    42,
    key => LoadValue(key));
```

**Важный подвох:** фабрика `GetOrAdd` может выполниться несколько раз при конкурентном доступе. В словаре останется одно значение, но сама фабрика не гарантированно вызывается один раз.

Другие нюансы:

- Потокобезопасность отдельных операций не гарантирует атомарность их комбинации.

- `ContainsKey` + `TryAdd` — две отдельные операции.

- `ConcurrentDictionary` не превращает изменяемые объекты внутри него в потокобезопасные.

- `ConcurrentQueue` не обеспечивает ожидание новых элементов.

## 6. Producer–Consumer Patterns

Producer создаёт задания, Consumer их обрабатывает.

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%20104%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%225%22%20y%3D%228%22%20width%3D%2296%22%20height%3D%2230%22%20rx%3D%226%22%20fill%3D%22%23DCEBFA%22%20stroke%3D%22%2377A6D9%22%2F%3E%3Ctext%20x%3D%2253%22%20y%3D%2227%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22%23243447%22%3EProducer%20A%3C%2Ftext%3E%3Crect%20x%3D%225%22%20y%3D%2264%22%20width%3D%2296%22%20height%3D%2230%22%20rx%3D%226%22%20fill%3D%22%23DCEBFA%22%20stroke%3D%22%2377A6D9%22%2F%3E%3Ctext%20x%3D%2253%22%20y%3D%2283%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22%23243447%22%3EProducer%20B%3C%2Ftext%3E%3Crect%20x%3D%22238%22%20y%3D%228%22%20width%3D%2296%22%20height%3D%2230%22%20rx%3D%226%22%20fill%3D%22%23DDF2E5%22%20stroke%3D%22%237EBA98%22%2F%3E%3Ctext%20x%3D%22286%22%20y%3D%2227%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22%23243447%22%3EConsumer%20A%3C%2Ftext%3E%3Crect%20x%3D%22238%22%20y%3D%2264%22%20width%3D%2296%22%20height%3D%2230%22%20rx%3D%226%22%20fill%3D%22%23DDF2E5%22%20stroke%3D%22%237EBA98%22%2F%3E%3Ctext%20x%3D%22286%22%20y%3D%2283%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22%23243447%22%3EConsumer%20B%3C%2Ftext%3E%3Crect%20x%3D%22119%22%20y%3D%2228%22%20width%3D%22100%22%20height%3D%2248%22%20rx%3D%227%22%20fill%3D%22%23F3E9D2%22%20stroke%3D%22%23C7A866%22%2F%3E%3Ctext%20x%3D%22169%22%20y%3D%2247%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20fill%3D%22%2359471E%22%3EBounded%3C%2Ftext%3E%3Ctext%20x%3D%22169%22%20y%3D%2262%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20fill%3D%22%2359471E%22%3EQueue%3C%2Ftext%3E%3Cg%20stroke%3D%22currentColor%22%20stroke-width%3D%221.5%22%20fill%3D%22none%22%20opacity%3D%22.7%22%3E%3Cpath%20d%3D%22M101%2023%20L119%2040%20M101%2079%20L119%2065%20M219%2040%20L238%2023%20M219%2065%20L238%2079%22%2F%3E%3C%2Fg%3E%3C%2Fsvg%3E)Несколько producers и consumers обмениваются заданиями через общую очередь.

Ключевые задачи:

- Thread-safe передача данных.

- Ограничение размера очереди.

- Контроль количества consumers.

- Обработка ошибок.

- Cancellation.

- Graceful shutdown.

Главная проблема — producers могут генерировать данные быстрее, чем consumers их обрабатывают.

Это приводит к росту очереди, потреблению памяти и увеличению latency.

## 7. Channels и Backpressure

`System.Threading.Channels` — современный механизм организации асинхронного producer-consumer pipeline.

Пример bounded channel:

C#

```csharp
var channel = Channel.CreateBounded<int>(
    new BoundedChannelOptions(100)
    {
        FullMode = BoundedChannelFullMode.Wait
    });
```

Producer:

C#

```csharp
await channel.Writer.WriteAsync(item, ct);
```

Consumer:

C#

```csharp
await foreach (
    var item in channel.Reader.ReadAllAsync(ct))
{
    await ProcessAsync(item, ct);
}
```

**Backpressure** — механизм замедления producers, когда downstream-компоненты не успевают обрабатывать данные.

Режимы заполненного канала:

- `Wait` — producer ожидает свободное место.

- `DropOldest` — удаляется самый старый элемент.

- `DropNewest` — удаляется самый новый элемент из очереди.

- `DropWrite` — отбрасывается поступающий элемент.

**Senior-нюанс:** bounded channel ограничивает буфер, но не гарантирует ограничение всей памяти приложения, если producers заранее создают множество задач или удерживают данные вне канала.

При завершении producer обычно вызывает `channel.Writer.Complete()`, чтобы consumers могли корректно закончить чтение.

## 8. Thread Safety и Immutability

Thread safety — корректность работы с состоянием при конкурентном доступе.

Основные стратегии:

- **Synchronization:** `lock`, `SemaphoreSlim`, `Interlocked`.

- **Immutability:** состояние после создания не изменяется.

- **Thread confinement:** состояние принадлежит одному потоку или исполнителю.

- **Message passing:** взаимодействие через сообщения вместо совместного изменения памяти.

Пример immutable-модели:

C#

```csharp
public sealed record User(
    int Id,
    string Name);
```

Но immutability бывает поверхностной:

C#

```csharp
public record Order(
    List<string> Items);
```

`Order` — record, но `Items` остаётся изменяемым списком.

Для более строгой неизменяемости можно использовать `ImmutableArray<T>`, `ImmutableList<T>` и другие immutable collections.

**Senior-нюанс:** immutable structures упрощают конкурентное чтение, но атомарная замена общего состояния всё равно требует корректной публикации, например через `Interlocked.CompareExchange`.

## 9. Optimistic vs Pessimistic Concurrency

**Pessimistic concurrency** — предполагаем наличие конфликтов и заранее защищаем ресурс блокировкой.

Пример:

C#

```csharp
lock (_sync)
{
    balance -= amount;
}
```

Преимущества: простая модель, удобно защищать сложные инварианты.

Недостатки: contention, блокировки, риск deadlock.

**Optimistic concurrency** — предполагаем, что конфликты редки. Выполняем операцию и проверяем, не изменилось ли состояние.

Пример CAS:

C#

```csharp
int original;
int updated;

do
{
    original = Volatile.Read(ref counter);
    updated = original + 1;
}
while (Interlocked.CompareExchange(
    ref counter,
    updated,
    original) != original);
```

CAS позволяет выполнить обновление без обычного mutex-lock.

Недостатки:

- При высоком contention возможны многочисленные retries.

- Возможна starvation.

- Сложнее поддерживать несколько связанных инвариантов.

- В lock-free алгоритмах существует проблема ABA.

**Senior-нюанс:** optimistic concurrency не всегда быстрее pessimistic. При большом числе конфликтов повторные вычисления могут оказаться дороже короткой критической секции.

## 10. Lock Contention и диагностика

**Lock contention** — ситуация, когда несколько потоков конкурируют за одну блокировку и вынуждены ждать.

Типичные причины:

- Слишком большая critical section.

- Один глобальный `lock` на множество независимых операций.

- Выполнение I/O под блокировкой.

- Высокая частота захвата одного ресурса.

- Чрезмерная синхронизация в hot path.

Симптомы:

- Увеличение P95/P99 latency.

- Снижение throughput при росте числа потоков.

- Рост времени ожидания блокировок.

- CPU может быть как высоким, так и относительно низким — в зависимости от характера ожидания.

Инструменты диагностики:

| Инструмент | Что анализировать |
| --- | --- |
| `dotnet-counters` | Monitor lock contention, ThreadPool metrics |
| `dotnet-trace` | Runtime events, contention events |
| PerfView | CPU stacks, blocking, contention |
| Visual Studio Profiler | Concurrency и ожидания потоков |
| `dotnet-stack` | Текущие managed stack traces |

Типичные оптимизации:

- Сокращение времени удержания блокировки.

- Lock striping / sharding.

- Устранение общего mutable state.

- Использование concurrent collections.

- Переход к message passing.

- Замена блокировки на атомарные операции, когда это оправданно.

## Что особенно важно на Senior-интервью

Обычно недостаточно объяснить, что делает `lock` или `Interlocked`. Важно уметь обосновать выбор механизма и разобрать его поведение под нагрузкой.

## Самопроверка: 8 вопросов

Вопрос 1 из 8

Senior .NET

**Почему volatile не решает проблему counter++?**
