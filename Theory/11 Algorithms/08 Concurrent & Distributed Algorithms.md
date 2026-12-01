# Concurrent & Distributed Algorithms

- Thread-safe data structures.

- Concurrent Queue / Concurrent Dictionary.

- Lock-free vs Lock-based algorithms.

- Compare-and-Swap.

- Atomic Counters.

- Producer-Consumer algorithms.

- Work Stealing.

- Consistent Hashing.

- Distributed Deduplication.

- Distributed Rate Limiting.

- Leader Election.

- Approximate counting.

- Bloom Filters.

- Алгоритмы обработки событий с нарушенным порядком доставки.

---

# Concurrent & Distributed Algorithms — Senior .NET Interview Review

Основные тезисы по каждой теме: как работает, где применяется, особенности реализации в .NET и на что обращают внимание на Senior-собеседованиях.

## 1. Thread-safe Data Structures

**Thread-safe структуры данных** обеспечивают корректность операций при одновременном доступе нескольких потоков.

- **Thread safety ≠ отсутствие блокировок.** Потокобезопасность может обеспечиваться через `lock`, атомарные операции, immutable-структуры или lock-free алгоритмы.

- **Atomicity** — операция выполняется как неделимое действие с точки зрения других потоков.

- **Visibility** — изменения, сделанные одним потоком, становятся видимыми другим в соответствии с правилами синхронизации.

- **Ordering** — компилятор и CPU могут переупорядочивать операции в рамках memory model.

- **Linearizability** — каждая конкурентная операция выглядит так, будто произошла мгновенно в некоторой точке между вызовом и завершением.

В .NET:

- `ConcurrentDictionary<TKey,TValue>`

- `ConcurrentQueue<T>`

- `ConcurrentStack<T>`

- `ConcurrentBag<T>`

- `ImmutableDictionary<TKey,TValue>`

**Senior-level нюанс:** потокобезопасность отдельных операций не означает атомарности их последовательности. Например, `ContainsKey` + `TryAdd` — две отдельные операции, между которыми состояние может измениться.

---

## 2. Concurrent Queue / Concurrent Dictionary

### ConcurrentQueue

`ConcurrentQueue<T>` — потокобезопасная FIFO-очередь для сценариев с несколькими производителями и потребителями.

- `Enqueue()` — добавление.

- `TryDequeue()` — извлечение.

- `TryPeek()` — чтение без удаления.

- Внутри используются сегменты и атомарные операции.

- При высокой конкуренции избегает глобального блокирования обычных операций очереди.

### ConcurrentDictionary

`ConcurrentDictionary<TKey,TValue>` — потокобезопасный словарь.

Основные операции:

- `TryAdd`

- `TryUpdate`

- `GetOrAdd`

- `AddOrUpdate`

- `TryRemove`

**Критически важный нюанс:** делегат `valueFactory` в `GetOrAdd` или `AddOrUpdate` может выполниться несколько раз при конкурентных вызовах, хотя результат в словаре будет согласованным.

C#

```csharp
var value = dictionary.GetOrAdd(
    key,
    k => ExpensiveOperation(k));
```

`ExpensiveOperation` потенциально выполнится несколькими потоками.

Для одноразовой инициализации часто используют `ConcurrentDictionary<TKey, Lazy<TValue>>`.

---

## 3. Lock-free vs Lock-based Algorithms

### Lock-based

Используют механизмы синхронизации:

- `lock`

- `Monitor`

- `SemaphoreSlim`

- `Mutex`

Преимущества: проще реализация, легче обеспечивать корректность сложных инвариантов.

Недостатки: contention, context switching, deadlocks, priority inversion.

### Lock-free

Используют атомарные инструкции CPU, например CAS.

Важны три гарантии прогресса:

| Гарантия | Значение |
| --- | --- |
| Obstruction-free | Поток завершит операцию, если работает без конкуренции |
| Lock-free | Хотя бы один поток продолжает выполнять полезную работу |
| Wait-free | Каждый поток завершит операцию за ограниченное число своих шагов |

**Senior-level нюанс:** lock-free не означает более высокую производительность. При высокой конкуренции частые неудачные CAS и повторные попытки могут создавать значительную нагрузку на CPU и cache coherence.

---

## 4. Compare-and-Swap (CAS)

CAS — атомарная операция сравнения и замены значения.

Логика:

Обычный текст`if (current == expected)
    current = newValue;`

Но сравнение и присваивание происходят атомарно.

В .NET:

C#

```csharp
Interlocked.CompareExchange(
    ref location,
    newValue,
    expectedValue);
```

Метод возвращает предыдущее значение `location`.

Пример обновления через CAS-loop:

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
    ref counter, updated, original) != original);
```

Основная проблема — **ABA problem**.

Поток считал значение A, другой поток изменил его A → B → A. Первый CAS успешно выполнится, не обнаружив промежуточных изменений.

Возможное решение: versioned values, tagged pointers и другие механизмы контроля версий.

---

## 5. Atomic Counters

Атомарные счётчики позволяют изменять значение без потери обновлений.

В .NET:

C#

```csharp
Interlocked.Increment(ref counter);
Interlocked.Decrement(ref counter);
Interlocked.Add(ref counter, 10);
```

Важно понимать:

- `counter++` не является атомарной операцией.

- `Interlocked` гарантирует атомарность и необходимый порядок памяти для операции.

- При высокой конкуренции один счётчик становится contention hotspot.

- Возможна оптимизация через **sharded/striped counters**: несколько локальных счётчиков, значения которых периодически агрегируются.

**Senior-level нюанс:** атомарное обновление одного поля не обеспечивает согласованное изменение нескольких полей. Для составных инвариантов нужны дополнительные механизмы синхронизации.

---

## 6. Producer-Consumer Algorithms

Классический паттерн: производители создают задачи, потребители их обрабатывают.

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20330%20118%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%228%22%20y%3D%2212%22%20width%3D%2283%22%20height%3D%2224%22%20rx%3D%225%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Ctext%20x%3D%2249%22%20y%3D%2228%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EProducer%201%3C%2Ftext%3E%3Cpath%20d%3D%22M%2091%2024%20L%20111%2059%22%20stroke%3D%22%2394a3b8%22%20fill%3D%22none%22%20stroke-width%3D%221.5%22%2F%3E%3Crect%20x%3D%228%22%20y%3D%2248%22%20width%3D%2283%22%20height%3D%2224%22%20rx%3D%225%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Ctext%20x%3D%2249%22%20y%3D%2264%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EProducer%202%3C%2Ftext%3E%3Cpath%20d%3D%22M%2091%2060%20L%20111%2059%22%20stroke%3D%22%2394a3b8%22%20fill%3D%22none%22%20stroke-width%3D%221.5%22%2F%3E%3Crect%20x%3D%228%22%20y%3D%2284%22%20width%3D%2283%22%20height%3D%2224%22%20rx%3D%225%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Ctext%20x%3D%2249%22%20y%3D%22100%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EProducer%203%3C%2Ftext%3E%3Cpath%20d%3D%22M%2091%2096%20L%20111%2059%22%20stroke%3D%22%2394a3b8%22%20fill%3D%22none%22%20stroke-width%3D%221.5%22%2F%3E%3Crect%20x%3D%22113%22%20y%3D%2230%22%20width%3D%22103%22%20height%3D%2258%22%20rx%3D%227%22%20stroke%3D%22%2364748b%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.10%22%2F%3E%3Ctext%20x%3D%22165%22%20y%3D%2245%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EBounded%20Queue%3C%2Ftext%3E%3Crect%20x%3D%22125%22%20y%3D%2254%22%20width%3D%2212%22%20height%3D%2219%22%20rx%3D%222%22%20fill%3D%22%233b82f6%22%20fill-opacity%3D%220.75%22%2F%3E%3Crect%20x%3D%22141%22%20y%3D%2254%22%20width%3D%2212%22%20height%3D%2219%22%20rx%3D%222%22%20fill%3D%22%233b82f6%22%20fill-opacity%3D%220.67%22%2F%3E%3Crect%20x%3D%22157%22%20y%3D%2254%22%20width%3D%2212%22%20height%3D%2219%22%20rx%3D%222%22%20fill%3D%22%233b82f6%22%20fill-opacity%3D%220.59%22%2F%3E%3Crect%20x%3D%22173%22%20y%3D%2254%22%20width%3D%2212%22%20height%3D%2219%22%20rx%3D%222%22%20fill%3D%22%233b82f6%22%20fill-opacity%3D%220.51%22%2F%3E%3Crect%20x%3D%22189%22%20y%3D%2254%22%20width%3D%2212%22%20height%3D%2219%22%20rx%3D%222%22%20fill%3D%22%233b82f6%22%20fill-opacity%3D%220.43%22%2F%3E%3Cpath%20d%3D%22M%20216%2059%20L%20237%2024%22%20stroke%3D%22%2394a3b8%22%20fill%3D%22none%22%20stroke-width%3D%221.5%22%2F%3E%3Crect%20x%3D%22239%22%20y%3D%2212%22%20width%3D%2283%22%20height%3D%2224%22%20rx%3D%225%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Ctext%20x%3D%22280%22%20y%3D%2228%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EConsumer%201%3C%2Ftext%3E%3Cpath%20d%3D%22M%20216%2059%20L%20237%2060%22%20stroke%3D%22%2394a3b8%22%20fill%3D%22none%22%20stroke-width%3D%221.5%22%2F%3E%3Crect%20x%3D%22239%22%20y%3D%2248%22%20width%3D%2283%22%20height%3D%2224%22%20rx%3D%225%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Ctext%20x%3D%22280%22%20y%3D%2264%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EConsumer%202%3C%2Ftext%3E%3Cpath%20d%3D%22M%20216%2059%20L%20237%2096%22%20stroke%3D%22%2394a3b8%22%20fill%3D%22none%22%20stroke-width%3D%221.5%22%2F%3E%3Crect%20x%3D%22239%22%20y%3D%2284%22%20width%3D%2283%22%20height%3D%2224%22%20rx%3D%225%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Ctext%20x%3D%22280%22%20y%3D%22100%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EConsumer%203%3C%2Ftext%3E%3C%2Fsvg%3E)Несколько производителей и потребителей через общую очередь

Основные понятия:

- **Bounded queue** — очередь с ограниченной ёмкостью.

- **Unbounded queue** — потенциально неограниченный рост памяти.

- **Backpressure** — замедление производителей, если потребители не успевают.

- **Batch processing** — обработка элементов группами для повышения throughput.

- **Graceful completion** — корректное завершение после обработки оставшихся элементов.

В .NET предпочтительный инструмент для большинства асинхронных producer-consumer сценариев — `System.Threading.Channels`.

C#

```csharp
var channel = Channel.CreateBounded<int>(100);

await channel.Writer.WriteAsync(42);

var value = await channel.Reader.ReadAsync();
```

При стандартном режиме ожидания заполненный bounded channel приостанавливает запись до появления свободного места.

**Senior-level нюанс:** очередь сама по себе не решает проблему перегрузки. Необходимо контролировать скорость поступления данных, параллелизм обработки и поведение при переполнении.

---

## 7. Work Stealing

Work Stealing — алгоритм балансировки работы между потоками.

Основная идея:

- Каждый worker имеет локальную очередь задач.

- Обычно worker извлекает свои задачи по принципу LIFO.

- Когда локальная очередь пуста, worker забирает работу у другого worker.

- Кража часто происходит с противоположного конца deque (FIFO).

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%20145%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%228%22%20y%3D%2214%22%20width%3D%22145%22%20height%3D%22102%22%20rx%3D%227%22%20stroke%3D%22%2364748b%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.08%22%2F%3E%3Crect%20x%3D%22187%22%20y%3D%2214%22%20width%3D%22145%22%20height%3D%22102%22%20rx%3D%227%22%20stroke%3D%22%2364748b%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.08%22%2F%3E%3Ctext%20x%3D%2280%22%20y%3D%2232%22%20font-size%3D%2212%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-weight%3D%22600%22%3EWorker%20A%3C%2Ftext%3E%3Ctext%20x%3D%22260%22%20y%3D%2232%22%20font-size%3D%2212%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-weight%3D%22600%22%3EWorker%20B%3C%2Ftext%3E%3Crect%20x%3D%2220%22%20y%3D%2250%22%20width%3D%2223%22%20height%3D%2225%22%20rx%3D%223%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.24%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Crect%20x%3D%2250%22%20y%3D%2250%22%20width%3D%2223%22%20height%3D%2225%22%20rx%3D%223%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.24%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Crect%20x%3D%2280%22%20y%3D%2250%22%20width%3D%2223%22%20height%3D%2225%22%20rx%3D%223%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.24%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Crect%20x%3D%22110%22%20y%3D%2250%22%20width%3D%2223%22%20height%3D%2225%22%20rx%3D%223%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.24%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Crect%20x%3D%22206%22%20y%3D%2250%22%20width%3D%2223%22%20height%3D%2225%22%20rx%3D%223%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.24%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Ctext%20x%3D%2281%22%20y%3D%2296%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E%D0%95%D1%81%D1%82%D1%8C%20%D0%B7%D0%B0%D0%B4%D0%B0%D1%87%D0%B8%3C%2Ftext%3E%3Ctext%20x%3D%22261%22%20y%3D%2296%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E%D0%9D%D0%B5%D1%82%20%D0%B7%D0%B0%D0%B4%D0%B0%D1%87%3C%2Ftext%3E%3Cpath%20d%3D%22M%2031%2050%20C%2043%201%2C%20206%201%2C%20218%2050%22%20stroke%3D%22%233b82f6%22%20stroke-width%3D%222%22%20fill%3D%22none%22%20stroke-dasharray%3D%225%203%22%2F%3E%3Cpath%20d%3D%22M%20212%2042%20L%20218%2050%20L%20223%2041%22%20stroke%3D%22%233b82f6%22%20stroke-width%3D%222%22%20fill%3D%22none%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22134%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ESteal%20task%3C%2Ftext%3E%3C%2Fsvg%3E)

Преимущества: автоматическая балансировка, хорошая масштабируемость для CPU-bound задач.

Используется в планировщиках параллельных вычислений, в том числе в механизмах .NET ThreadPool.

**Senior-level нюанс:** work stealing не гарантирует идеальную справедливость. Большие блокирующие операции ухудшают балансировку; подход лучше подходит для относительно небольших независимых задач.

---

## 8. Consistent Hashing

Consistent Hashing — алгоритм распределения ключей между узлами с минимальным перераспределением при изменении количества узлов.

Применяется в:

- Distributed cache.

- Sharding.

- Distributed storage.

- Load balancing.

При обычном hashing:

`node = hash(key) % N`

Изменение N может перераспределить большинство ключей.

При consistent hashing узлы и ключи размещаются на логическом кольце. Ключ обычно назначается ближайшему узлу по часовой стрелке.

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20320%20210%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Ccircle%20cx%3D%22160%22%20cy%3D%22103%22%20r%3D%2269%22%20fill%3D%22none%22%20stroke%3D%22%2394a3b8%22%20stroke-width%3D%228%22%20stroke-opacity%3D%22.22%22%2F%3E%3Ccircle%20cx%3D%22160%22%20cy%3D%22103%22%20r%3D%2269%22%20fill%3D%22none%22%20stroke%3D%22%233b82f6%22%20stroke-width%3D%222.2%22%20stroke-dasharray%3D%223%206%22%2F%3E%3Ccircle%20cx%3D%22160%22%20cy%3D%2234%22%20r%3D%228%22%20fill%3D%22%233b82f6%22%20stroke%3D%22%23dbeafe%22%20stroke-width%3D%222%22%2F%3E%3Ctext%20x%3D%22160%22%20y%3D%2219%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3ENode%20A%3C%2Ftext%3E%3Ccircle%20cx%3D%22226%22%20cy%3D%22124%22%20r%3D%228%22%20fill%3D%22%233b82f6%22%20stroke%3D%22%23dbeafe%22%20stroke-width%3D%222%22%2F%3E%3Ctext%20x%3D%22226%22%20y%3D%22147%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3ENode%20B%3C%2Ftext%3E%3Ccircle%20cx%3D%22104%22%20cy%3D%22144%22%20r%3D%228%22%20fill%3D%22%233b82f6%22%20stroke%3D%22%23dbeafe%22%20stroke-width%3D%222%22%2F%3E%3Ctext%20x%3D%22104%22%20y%3D%22167%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3ENode%20C%3C%2Ftext%3E%3Ccircle%20cx%3D%22208%22%20cy%3D%2251%22%20r%3D%225%22%20fill%3D%22%23eab308%22%2F%3E%3Ctext%20x%3D%22221%22%20y%3D%2254%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EK1%3C%2Ftext%3E%3Ccircle%20cx%3D%22187%22%20cy%3D%22168%22%20r%3D%225%22%20fill%3D%22%23eab308%22%2F%3E%3Ctext%20x%3D%22200%22%20y%3D%22171%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EK2%3C%2Ftext%3E%3Ccircle%20cx%3D%2294%22%20cy%3D%2268%22%20r%3D%225%22%20fill%3D%22%23eab308%22%2F%3E%3Ctext%20x%3D%2281%22%20y%3D%2271%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EK3%3C%2Ftext%3E%3Cpath%20d%3D%22M%20160%2026%20A%2077%2077%200%200%201%20234%2091%22%20stroke%3D%22%233b82f6%22%20fill%3D%22none%22%20stroke-width%3D%221.5%22%2F%3E%3Cpath%20d%3D%22M%20230%2085%20L%20234%2092%20L%20237%2084%22%20stroke%3D%22%233b82f6%22%20stroke-width%3D%221.5%22%20fill%3D%22none%22%2F%3E%3C%2Fsvg%3E)Логическое кольцо с узлами и хешами ключей

Ключевые моменты:

- Добавление узла перераспределяет преимущественно часть ключей соседнего диапазона.

- **Virtual nodes** помогают равномерно распределять нагрузку.

- **Weighted nodes** учитывают разную мощность серверов.

- Replication factor определяет количество реплик данных.

- Consistent hashing сам по себе не устраняет проблему hot keys.

При равномерном hashing добавление одного узла к N существующим перемещает в среднем около `1 / (N + 1)` ключей.

---

## 9. Distributed Deduplication

Задача — предотвратить повторный эффект от обработки одного и того же сообщения или запроса.

Особенно актуально для брокеров с **at-least-once delivery**, где повторная доставка ожидаема.

Популярные подходы:

- **Idempotency Key** — уникальный идентификатор операции.

- **Redis SET NX** — атомарное создание ключа только при его отсутствии.

- **Database UNIQUE constraint** — дедупликация на уровне БД.

- **Inbox Pattern** — хранение идентификаторов уже обработанных сообщений.

- **TTL** — ограничение срока хранения идентификаторов.

Пример:

SQL

```sql
INSERT INTO processed_messages(message_id)
VALUES (@id)
ON CONFLICT DO NOTHING;
```

**Главная ловушка:** записать идентификатор как обработанный до выполнения бизнес-операции опасно. При падении процесса операция может оказаться навсегда пропущенной.

Если бизнес-изменение и запись deduplication marker происходят в одной БД, их можно объединить в одну транзакцию.

Exactly-once delivery и exactly-once business effect — не одно и то же.

---

## 10. Distributed Rate Limiting

Ограничение количества операций в распределённой системе.

Основные алгоритмы:

| Алгоритм | Идея | Особенности |
| --- | --- | --- |
| Fixed Window | N запросов за фиксированный интервал | Всплески на границе окон |
| Sliding Window | Подсчёт за скользящий интервал | Более точное ограничение, дополнительные затраты |
| Token Bucket | Токены пополняются с определённой скоростью | Допускает burst |
| Leaky Bucket | Выравнивание скорости обработки | Сглаживает всплески |

В распределённой системе важно, чтобы все инстансы учитывали общий лимит.

Типичная реализация: Redis с атомарными операциями или Lua-скриптом.

Проблемы:

- Race conditions при отдельных GET/SET.

- Clock skew между серверами.

- Дополнительная latency из-за обращения к Redis.

- Решение о поведении при недоступности Redis: fail-open или fail-closed.

- Hot keys при глобальных лимитах.

**Senior-level нюанс:** локальный rate limiter на каждом из 10 инстансов с лимитом 100 RPS фактически может пропускать до 1000 RPS суммарно.

---

## 11. Leader Election

Алгоритм выбора единственного лидера среди нескольких узлов распределённой системы.

Применяется для:

- Scheduled jobs.

- Управления кластерами.

- Координации распределённых операций.

- Primary/replica архитектур.

Распространённый подход — **lease-based leadership**.

Узел получает временное право быть лидером и должен периодически продлевать lease.

Используемые системы: etcd, ZooKeeper, Consul.

Основные сложности:

- Network partitions.

- Split-brain.

- Истечение lease во время длительной GC pause.

- Старый лидер продолжает выполнять работу после потери лидерства.

- Согласованность состояния после failover.

**Ключевой Senior-level термин — Fencing Token.**

Каждому новому лидеру выдаётся монотонно возрастающий token. Система, выполняющая защищаемые операции, должна отклонять запросы со старым token.

Это помогает предотвратить изменение данных бывшим лидером, который ошибочно считает себя действующим.

---

## 12. Approximate Counting

При очень больших объёмах данных точный подсчёт может требовать значительной памяти или синхронизации.

Approximate algorithms позволяют получить оценку с известной или вероятностной погрешностью.

Основные структуры:

**HyperLogLog (HLL)**

- Оценивает количество уникальных элементов — cardinality.

- Использует очень мало памяти по сравнению с хранением всех уникальных ключей.

- Стандартная относительная ошибка приблизительно `1.04 / √m`, где m — количество регистров.

- Поддерживает объединение оценок множеств.

В Redis существуют `PFADD`, `PFCOUNT`, `PFMERGE`.

**Count-Min Sketch**

- Оценивает частоту появления конкретных элементов.

- Использует несколько hash functions и массив счётчиков.

- В стандартной модели вставок без удаления оценка не меньше истинной частоты.

- Возникают завышения из-за hash collisions.

**Senior-level нюанс:** HyperLogLog подходит для оценки уникальных пользователей, но не для точной финансовой отчётности. Count-Min Sketch полезен для поиска часто встречающихся ключей, но сам по себе не хранит их список.

---

## 13. Bloom Filters

Bloom Filter — вероятностная структура данных для быстрой проверки принадлежности элемента множеству.

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%20126%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%229%22%20y%3D%229%22%20width%3D%2282%22%20height%3D%2231%22%20rx%3D%226%22%20stroke%3D%22%2394a3b8%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.1%22%2F%3E%3Ctext%20x%3D%2250%22%20y%3D%2228%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3EKey%3A%20ABC%3C%2Ftext%3E%3Cpath%20d%3D%22M%2091%2024%20L%20121%2024%22%20stroke%3D%22%2394a3b8%22%20stroke-width%3D%221.5%22%20fill%3D%22none%22%2F%3E%3Crect%20x%3D%22121%22%20y%3D%2211%22%20width%3D%2242%22%20height%3D%2224%22%20rx%3D%224%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.15%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Ctext%20x%3D%22142%22%20y%3D%2227%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3Eh1%3C%2Ftext%3E%3Cpath%20d%3D%22M%20163%2023%20L%20191%20104%22%20stroke%3D%22%233b82f6%22%20fill%3D%22none%22%20stroke-width%3D%221.5%22%2F%3E%3Cpath%20d%3D%22M%2091%2024%20L%20121%2052%22%20stroke%3D%22%2394a3b8%22%20stroke-width%3D%221.5%22%20fill%3D%22none%22%2F%3E%3Crect%20x%3D%22121%22%20y%3D%2239%22%20width%3D%2242%22%20height%3D%2224%22%20rx%3D%224%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.15%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Ctext%20x%3D%22142%22%20y%3D%2255%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3Eh2%3C%2Ftext%3E%3Cpath%20d%3D%22M%20163%2051%20L%20251%20104%22%20stroke%3D%22%233b82f6%22%20fill%3D%22none%22%20stroke-width%3D%221.5%22%2F%3E%3Cpath%20d%3D%22M%2091%2024%20L%20121%2080%22%20stroke%3D%22%2394a3b8%22%20stroke-width%3D%221.5%22%20fill%3D%22none%22%2F%3E%3Crect%20x%3D%22121%22%20y%3D%2267%22%20width%3D%2242%22%20height%3D%2224%22%20rx%3D%224%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.15%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Ctext%20x%3D%22142%22%20y%3D%2283%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3Eh3%3C%2Ftext%3E%3Cpath%20d%3D%22M%20163%2079%20L%20311%20104%22%20stroke%3D%22%233b82f6%22%20fill%3D%22none%22%20stroke-width%3D%221.5%22%2F%3E%3Crect%20x%3D%229%22%20y%3D%22101%22%20width%3D%2231%22%20height%3D%2221%22%20rx%3D%222%22%20stroke%3D%22%2364748b%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.12%22%2F%3E%3Ctext%20x%3D%2224%22%20y%3D%22115%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E0%3C%2Ftext%3E%3Crect%20x%3D%2245%22%20y%3D%22101%22%20width%3D%2231%22%20height%3D%2221%22%20rx%3D%222%22%20stroke%3D%22%2364748b%22%20fill%3D%22%233b82f6%22%20fill-opacity%3D%220.65%22%2F%3E%3Ctext%20x%3D%2260%22%20y%3D%22115%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E1%3C%2Ftext%3E%3Crect%20x%3D%2281%22%20y%3D%22101%22%20width%3D%2231%22%20height%3D%2221%22%20rx%3D%222%22%20stroke%3D%22%2364748b%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.12%22%2F%3E%3Ctext%20x%3D%2296%22%20y%3D%22115%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E0%3C%2Ftext%3E%3Crect%20x%3D%22117%22%20y%3D%22101%22%20width%3D%2231%22%20height%3D%2221%22%20rx%3D%222%22%20stroke%3D%22%2364748b%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.12%22%2F%3E%3Ctext%20x%3D%22132%22%20y%3D%22115%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E0%3C%2Ftext%3E%3Crect%20x%3D%22153%22%20y%3D%22101%22%20width%3D%2231%22%20height%3D%2221%22%20rx%3D%222%22%20stroke%3D%22%2364748b%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.12%22%2F%3E%3Ctext%20x%3D%22168%22%20y%3D%22115%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E0%3C%2Ftext%3E%3Crect%20x%3D%22189%22%20y%3D%22101%22%20width%3D%2231%22%20height%3D%2221%22%20rx%3D%222%22%20stroke%3D%22%2364748b%22%20fill%3D%22%233b82f6%22%20fill-opacity%3D%220.65%22%2F%3E%3Ctext%20x%3D%22204%22%20y%3D%22115%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E1%3C%2Ftext%3E%3Crect%20x%3D%22225%22%20y%3D%22101%22%20width%3D%2231%22%20height%3D%2221%22%20rx%3D%222%22%20stroke%3D%22%2364748b%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.12%22%2F%3E%3Ctext%20x%3D%22240%22%20y%3D%22115%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E0%3C%2Ftext%3E%3Crect%20x%3D%22261%22%20y%3D%22101%22%20width%3D%2231%22%20height%3D%2221%22%20rx%3D%222%22%20stroke%3D%22%2364748b%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.12%22%2F%3E%3Ctext%20x%3D%22276%22%20y%3D%22115%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E0%3C%2Ftext%3E%3Crect%20x%3D%22297%22%20y%3D%22101%22%20width%3D%2231%22%20height%3D%2221%22%20rx%3D%222%22%20stroke%3D%22%2364748b%22%20fill%3D%22%233b82f6%22%20fill-opacity%3D%220.65%22%2F%3E%3Ctext%20x%3D%22312%22%20y%3D%22115%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E1%3C%2Ftext%3E%3C%2Fsvg%3E)Несколько hash functions устанавливают биты в общем массиве

Принцип:

- При добавлении элемента вычисляются несколько хешей.

- Соответствующие биты устанавливаются в 1.

- При проверке вычисляются те же хеши.

- Если хотя бы один бит равен 0 — элемента точно нет.

- Если все биты равны 1 — элемент, возможно, существует.

Свойства стандартного Bloom Filter:

- **False positives возможны.**

- **False negatives отсутствуют** при корректном добавлении и отсутствии некорректного удаления.

- Не хранит исходные элементы.

- Стандартная реализация не поддерживает безопасное удаление.

Применение: предотвращение лишних обращений к БД, предварительная проверка существования ключей, распределённые хранилища.

Для удаления существует Counting Bloom Filter, который вместо битов использует счётчики.

---

## 14. Алгоритмы обработки событий с нарушенным порядком доставки

В распределённых системах порядок получения событий может отличаться от порядка их возникновения.

Пример:

Обычный текст`Event 1: OrderCreated
Event 2: OrderPaid
Event 3: OrderCancelled

Фактическая доставка:
OrderCancelled → OrderCreated → OrderPaid`

Причины: параллельная обработка, retries, несколько partitions, network delays, восстановление consumers.

Основные решения:

**Sequence Numbers / Versioning**

Каждое событие содержит монотонно возрастающий номер в пределах объекта.

Consumer может обнаруживать старые события и пропуски в последовательности.

**Reordering Buffer**

События временно накапливаются, пока не появятся недостающие события или не истечёт timeout.

**Watermarks**

Используются в stream processing для оценки того, насколько далеко продвинулось event-time.

Позволяют обрабатывать события с допустимым опозданием.

**Idempotent Processing**

Повторное применение события не должно приводить к повторному нежелательному эффекту.

**Commutative Operations / CRDT**

Операции проектируются так, чтобы их результат не зависел от порядка применения там, где это возможно.

Например, добавления к счётчику коммутативны, но операции присваивания произвольных значений — нет.

**Senior-level нюансы:** Kafka гарантирует порядок только в пределах конкретной partition. Использование одного partition key для событий одного aggregate помогает сохранить их порядок в логе, но не гарантирует последовательное применение при произвольной параллельной обработке.

---

## Что особенно важно помнить на Senior-собеседовании

| Область | Ключевой вопрос |
| --- | --- |
| Thread safety | Чем атомарность отдельной операции отличается от атомарности бизнес-процесса? |
| ConcurrentDictionary | Почему `GetOrAdd` может вызвать factory несколько раз? |
| Lock-free | В чём разница между lock-free и wait-free? |
| CAS | Что такое ABA problem? |
| Atomic Counters | Как уменьшить contention на одном счётчике? |
| Producer-Consumer | Что происходит, когда producers быстрее consumers? |
| Work Stealing | Почему используются локальные очереди? |
| Consistent Hashing | Что происходит с ключами при добавлении узла? |
| Deduplication | Как обеспечить атомарность обработки сообщения и записи его ID? |
| Rate Limiting | Как обеспечить глобальный лимит на 20 инстансах API? |
| Leader Election | Как предотвратить запись от старого лидера? |
| Approximate Counting | Когда стоит использовать HyperLogLog вместо HashSet? |
| Bloom Filter | Почему false positives допустимы, а false negatives нет? |
| Event Ordering | Как корректно обработать событие версии 12, если версия 11 ещё не пришла? |

Главный акцент на уровне Senior — понимать не только алгоритм, но и его **гарантии корректности, поведение под contention, отказоустойчивость, стоимость синхронизации и компромиссы между consistency, latency и throughput**.
