# .NET / C# — Memory Management & Garbage Collector

Конспект для технического интервью **Senior .NET Developer**. По каждой теме — основные механизмы, важные нюансы и типичные вопросы на собеседовании.

## 1. Garbage Collector: Generations, LOH, POH

Garbage Collector автоматически освобождает память, занятую managed-объектами, которые больше не достижимы из GC roots.

**Основные принципы:**

- **Gen 0** — новые объекты. Собирается чаще остальных.

- **Gen 1** — промежуточное поколение, буфер между короткоживущими и долгоживущими объектами.

- **Gen 2** — долгоживущие объекты. Полная сборка дороже.

- **LOH (Large Object Heap)** — объекты размером примерно от 85 000 байт. Логически относится к Gen 2.

- **POH (Pinned Object Heap)** — отдельная область для специально выделенных pinned-объектов, появившаяся в .NET 5.

GC использует поколенческую гипотезу: большинство объектов умирает молодыми.

**Как происходит сборка:**

1. GC определяет корни (GC roots): стеки потоков, статические ссылки, GC handles и другие runtime roots.

2. Находит достижимые объекты.

3. Считает остальные объекты мусором.

4. Освобождает память, при необходимости перемещает живые объекты.

5. Обновляет ссылки на перемещённые объекты.

Не каждый GC обязательно выполняет compaction.

**Важные нюансы:**

- Объект попадает в следующее поколение, если переживает соответствующую сборку.

- LOH по умолчанию обычно не компактизируется, но может быть компактизирован явно или runtime в определённых режимах.

- POH не компактизируется.

- Pinned-объекты в обычной куче затрудняют compaction и могут вызывать фрагментацию.

- GC не гарантирует немедленное освобождение памяти после потери последней ссылки.

**Senior-вопрос:** Почему frequent Gen 2 GC — потенциальная проблема?

Потому что полные сборки затрагивают долгоживущие объекты, могут увеличивать паузы и потребление CPU. Нужно выяснить причину: allocation rate, LOH allocations, retention, fragmentation или давление памяти.

---

## 2. GC Modes: Workstation vs Server

.NET поддерживает два основных режима GC.

| Характеристика | Workstation GC | Server GC |
| --- | --- | --- |
| Основная цель | Отзывчивость приложения | Высокий throughput |
| GC heaps | Обычно одна | Несколько |
| GC threads | Меньше параллелизма | Выделенные GC threads |
| Потребление памяти | Обычно меньше | Обычно больше |
| Сценарий | Desktop, небольшие приложения | Backend, высоконагруженные сервисы |

Дополнительно существует разделение на:

- **Background GC** — часть сборки Gen 2 выполняется конкурентно с managed-кодом.

- **Non-concurrent GC** — сборка выполняется с остановкой managed-потоков на соответствующих фазах.

Background GC не означает полного отсутствия Stop-The-World пауз.

**Senior-нюанс:** Server GC не всегда быстрее. Для небольших контейнеров с ограниченным CPU и RAM дополнительный параллелизм может увеличить overhead.

При анализе нужно учитывать CPU quota, доступную память, heap count и фактическую нагрузку.

---

## 3. GC Pauses и влияние на Latency

GC может временно приостанавливать managed-потоки, чтобы безопасно анализировать и изменять граф объектов.

Это называется **Stop-The-World (STW)**.

Наиболее важные метрики:

- **Allocation rate** — сколько байт приложение выделяет в секунду.

- **GC frequency** — частота сборок по поколениям.

- **Pause duration** — длительность GC-пауз.

- **% Time in GC** — доля времени, затраченного на GC.

- **Heap size / fragmentation** — размер кучи и фрагментация.

Пример влияния на latency:

0 ms → 70 ms → 140 ms → 210 ms → 280 ms

- P50: Latency 20 ms

- P95: Latency 45 ms

- P99: Latency 250 ms

Условный пример распределения HTTP latency, мс; не реальные измерения

Даже при хорошем P50 периодические GC-паузы могут ухудшать P99. Однако высокий P99 не доказывает, что причина именно в GC.

**Как снижать влияние:**

- Уменьшать allocation rate на hot paths.

- Избегать частых больших временных массивов.

- Использовать pooling для подходящих буферов.

- Не вызывать `GC.Collect()` без обоснованной необходимости.

- Рассматривать `GCLatencyMode` для специальных latency-sensitive сценариев, понимая ограничения режима.

**Senior-вопрос:** Почему API периодически отвечает за 500 мс вместо 20 мс?

Нужно сопоставить timestamps медленных запросов с GC events, CPU, ThreadPool, lock contention и I/O. Одних метрик GC недостаточно.

---

## 4. Allocation Patterns и Memory Pressure

В .NET выделение небольшого объекта в managed heap обычно очень дешёвое: часто достаточно сдвига указателя выделения.

Но **дешёвая allocation не означает бесплатную memory management**.

Каждый объект создаёт потенциальную дополнительную работу GC.

Типичные источники allocations:

- Создание временных объектов в циклах.

- Boxing value types.

- Closures и захваченные переменные.

- LINQ iterators и промежуточные коллекции.

- Конкатенация строк.

- Serialization/deserialization.

- Буферизация больших HTTP payload.

Пример:

C#

```csharp
foreach (var item in items)
{
    var bytes = new byte[100_000];
    Process(item, bytes);
}
```

Здесь каждый проход создаёт новый массив в LOH (для массива байт такого размера), что может существенно увеличивать GC pressure.

Возможная оптимизация:

C#

```csharp
var buffer = ArrayPool<byte>.Shared.Rent(100_000);

try
{
    foreach (var item in items)
    {
        Process(item, buffer);
    }
}
finally
{
    ArrayPool<byte>.Shared.Return(buffer);
}
```

Это корректно только если `Process` не сохраняет буфер и повторное использование не создаёт проблем с данными.

**Senior-нюанс:** Не нужно устранять все allocations. Оптимизировать следует подтверждённые hot paths, учитывая сложность кода, lifetime буферов и безопасность повторного использования.

---

## 5. IDisposable, IAsyncDisposable, Finalizers

GC управляет managed memory, но не гарантирует своевременное освобождение внешних ресурсов.

Например:

- File handles.

- Network sockets.

- Database connections.

- Native memory.

- OS handles.

### IDisposable

Предназначен для детерминированного освобождения ресурсов.

C#

```csharp
using var stream = File.OpenRead("data.bin");
```

`Dispose()` вызывается при выходе из области действия, включая выход через исключение.

### IAsyncDisposable

Используется, когда освобождение ресурсов требует асинхронных операций.

C#

```csharp
await using var stream = new FileStream(
    "data.bin",
    FileMode.Open,
    FileAccess.Read,
    FileShare.Read,
    bufferSize: 4096,
    useAsync: true);
```

### Finalizer

Finalizer — резервный механизм cleanup, если объект не был корректно освобождён.

Особенности:

- Не гарантирует конкретное время выполнения.

- Усложняет lifecycle объекта.

- Может увеличивать время удержания памяти.

- Не следует полагаться на порядок финализации.

- Обычно предпочтительны `SafeHandle` и корректный `Dispose`.

**Senior-вопрос:** Нужен ли finalizer каждому классу с `IDisposable`?

Нет. Если класс владеет только managed `IDisposable`-объектами, собственный finalizer обычно не нужен.

---

## 6. Memory Leaks в Managed-приложениях

В .NET memory leak обычно означает, что приложение продолжает удерживать ссылки на объекты, которые больше логически не нужны.

GC не может удалить достижимый объект.

Распространённые причины:

- Статические коллекции без очистки.

- Неограниченные caches.

- Event subscriptions.

- Таймеры.

- Долгоживущие background tasks.

- Неправильное использование Singleton.

- Замыкания, удерживающие большие объекты.

- Неправильные lifetime в DI.

Пример:

C#

```csharp
public class Subscriber
{
    public Subscriber(Publisher publisher)
    {
        publisher.Changed += OnChanged;
    }

    private void OnChanged(object? sender, EventArgs e)
    {
    }
}
```

Если `publisher` живёт долго, он удерживает `Subscriber` через delegate события.

Отписка:

C#

```csharp
publisher.Changed -= OnChanged;
```

**Важное отличие:**

- **Memory leak** — объекты остаются достижимыми без необходимости.

- **High allocation rate** — приложение создаёт много объектов, но они успешно собираются.

- **High memory usage** — не обязательно leak: GC может сохранять зарезервированные сегменты памяти.

**Senior-вопрос:** У сервиса постоянно растёт RSS. Значит ли это, что есть memory leak?

Нет. Нужно исследовать managed heap, native allocations, committed memory, fragmentation, GC behavior и контейнерные метрики.

---

## 7. Strong / Weak References и Object Lifetime

### Strong reference

Обычная ссылка, учитываемая GC при определении достижимости объекта.

C#

```csharp
var customer = new Customer();
```

Пока объект достижим через сильные ссылки от GC roots, GC не должен его удалять.

### Weak reference

Ссылка, которая сама по себе не препятствует сборке объекта.

C#

```csharp
var weak = new WeakReference<Customer>(customer);

if (weak.TryGetTarget(out var target))
{
    Console.WriteLine(target.Name);
}
```

Объект может быть удалён GC, если больше нет сильных ссылок.

Применение:

- Некоторые виды кешей.

- Связи с объектами, lifetime которых не должен продлеваться.

- Специальные инфраструктурные сценарии.

**Важный нюанс:** `WeakReference<T>` не гарантирует, что объект останется доступным между двумя обращениями к weak reference.

Также полезно знать `ConditionalWeakTable<TKey, TValue>`, который позволяет связывать данные с объектом без обычного сильного удержания ключа самой таблицей.

**Senior-вопрос:** Почему обычный `Dictionary<TKey, TValue>` может вызывать утечку?

Потому что хранит сильные ссылки на ключи и значения (если это reference types) и продолжает удерживать их, пока записи не будут удалены либо сам словарь не станет недостижимым.

---

## 8. ArrayPool и ObjectPool

Pooling позволяет уменьшить число allocations за счёт повторного использования объектов или буферов.

### ArrayPool

C#

```csharp
byte[] buffer = ArrayPool<byte>.Shared.Rent(4096);

try
{
    Process(buffer.AsSpan(0, 4096));
}
finally
{
    ArrayPool<byte>.Shared.Return(buffer);
}
```

Нюансы:

- `Rent(4096)` возвращает массив длиной не меньше 4096, иногда больше.

- Массив может содержать данные предыдущего использования.

- После `Return()` обращаться к нему нельзя.

- Пул не гарантирует сохранение возвращённого массива.

- Пул не является заменой правильного управления lifetime.

### ObjectPool

Применяется к объектам, повторное создание которых достаточно дорого, например к некоторым reusable builders и buffers.

Object pooling оправдан, когда стоимость переиспользования ниже стоимости создания и сборки новых объектов.

**Senior-нюанс:** Pooling способен ухудшить приложение:

- Увеличить retained memory.

- Удерживать большие объекты.

- Создать contention.

- Привести к ошибкам при повторном использовании.

- Усложнить управление состоянием.

Поэтому `new` иногда оказывается быстрее и безопаснее, чем pooling.

---

## 9. Диагностика памяти: Heap Dumps и Allocation Profiling

Для Senior важно не только знать работу GC, но и уметь расследовать production-проблемы.

### Основные инструменты

| Инструмент | Для чего используется |
| --- | --- |
| `dotnet-counters` | GC heap size, allocation rate, GC collections и runtime metrics |
| `dotnet-gcdump` | Анализ managed heap и удерживаемых объектов |
| `dotnet-dump` | Сбор дампа и анализ heap / GC roots |
| `dotnet-trace` | Runtime events, GC pauses, allocation sampling |
| PerfView | Подробный анализ ETW/runtime events |
| Visual Studio Profiler | Анализ allocations и памяти |

### Типичный сценарий диагностики

В production ASP.NET Core сервисе потребление памяти выросло с 500 МБ до 4 ГБ.

Порядок действий:

1. Проверить RSS, managed heap size, GC committed memory, allocation rate.

2. Проверить Gen 2 collections и LOH.

3. Определить, растёт ли managed heap после полных GC.

4. Снять heap dump или gcdump.

5. Найти наиболее крупные типы объектов и их количество.

6. Исследовать retention paths и GC roots.

7. Выяснить, кто удерживает объекты.

8. Устранить причину и проверить результат нагрузочным тестом.

**Пример:** В дампе обнаружено 2 млн объектов `OrderDto`, удерживаемых статическим `ConcurrentDictionary`.

Решение — не принудительный GC, а изменение стратегии хранения: bounded cache, TTL, eviction или отказ от кеширования.

---

## 10. Что особенно важно на Senior-собеседовании

Знания терминов обычно недостаточно. Проверяют способность объяснить поведение runtime и принять обоснованное инженерное решение.

| Типичный вопрос | Ключевой тезис ответа |
| --- | --- |
| Почему GC не удаляет объект? | Объект достижим из GC roots либо ещё не собран |
| Почему Gen 2 collection дорогой? | Более широкий граф живых объектов и более дорогая работа по сборке |
| Почему LOH может ухудшать performance? | Большие allocations, Gen 2 pressure, fragmentation |
| Почему `GC.Collect()` обычно плохая идея? | Нарушает эвристики GC и может вызвать ненужные паузы |
| Почему `Dispose()` не вызывается GC автоматически? | `Dispose()` — явный контракт детерминированного cleanup |
| Как найти memory leak? | Heap dump, retained objects, GC roots, сравнение snapshots |
| Почему pooling не всегда полезен? | Retained memory, contention, сложность lifetime |
| Почему высокий RSS не означает leak? | Managed heap, native memory, reserved/committed segments |
| Как уменьшить P99 из-за GC? | Установить связь по traces, снизить allocations и дорогостоящие сборки |
| Что опаснее: частые Gen 0 или Gen 2? | Зависит от длительности пауз, CPU overhead и требований к latency |

## Краткая схема для запоминания

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%20214%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%228%22%20y%3D%2215%22%20width%3D%22100%22%20height%3D%2256%22%20rx%3D%227%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Ctext%20x%3D%2258%22%20y%3D%2236%22%20font-size%3D%2213%22%20font-weight%3D%22600%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3EGen%200%3C%2Ftext%3E%3Ctext%20x%3D%2258%22%20y%3D%2253%22%20font-size%3D%229%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3E%D0%9D%D0%BE%D0%B2%D1%8B%D0%B5%20%D0%BE%D0%B1%D1%8A%D0%B5%D0%BA%D1%82%D1%8B%3C%2Ftext%3E%3Crect%20x%3D%22120%22%20y%3D%2215%22%20width%3D%22100%22%20height%3D%2256%22%20rx%3D%227%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%2236%22%20font-size%3D%2213%22%20font-weight%3D%22600%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3EGen%201%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%2253%22%20font-size%3D%229%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3E%D0%9F%D0%B5%D1%80%D0%B5%D0%B6%D0%B8%D0%B2%D1%88%D0%B8%D0%B5%20GC%3C%2Ftext%3E%3Crect%20x%3D%22232%22%20y%3D%2215%22%20width%3D%22100%22%20height%3D%2256%22%20rx%3D%227%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Ctext%20x%3D%22282%22%20y%3D%2236%22%20font-size%3D%2213%22%20font-weight%3D%22600%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3EGen%202%3C%2Ftext%3E%3Ctext%20x%3D%22282%22%20y%3D%2253%22%20font-size%3D%229%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3E%D0%94%D0%BE%D0%BB%D0%B3%D0%BE%D0%B6%D0%B8%D0%B2%D1%83%D1%89%D0%B8%D0%B5%3C%2Ftext%3E%3Cg%20stroke%3D%22%2364748b%22%20stroke-width%3D%221.5%22%20fill%3D%22none%22%3E%3Cpath%20d%3D%22M108%2043%20H118%22%2F%3E%3Cpath%20d%3D%22M220%2043%20H230%22%2F%3E%3Cpath%20d%3D%22M58%2071%20V103%20H170%20V117%22%20stroke-dasharray%3D%223%203%22%2F%3E%3Cpath%20d%3D%22M282%2071%20V103%20H170%22%2F%3E%3C%2Fg%3E%3Crect%20x%3D%2299%22%20y%3D%22117%22%20width%3D%22142%22%20height%3D%2229%22%20rx%3D%226%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.16%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22136%22%20font-size%3D%2212%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EGarbage%20Collector%3C%2Ftext%3E%3Cg%20stroke%3D%22%2364748b%22%20fill%3D%22none%22%20stroke-width%3D%221.5%22%3E%3Cpath%20d%3D%22M170%20146%20V166%20H89%20V177%22%2F%3E%3Cpath%20d%3D%22M170%20166%20H252%20V177%22%2F%3E%3C%2Fg%3E%3Crect%20x%3D%2222%22%20y%3D%22177%22%20width%3D%22132%22%20height%3D%2230%22%20rx%3D%226%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.1%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Crect%20x%3D%22186%22%20y%3D%22177%22%20width%3D%22132%22%20height%3D%2230%22%20rx%3D%226%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.1%22%20stroke%3D%22%2394a3b8%22%2F%3E%3Ctext%20x%3D%2288%22%20y%3D%22196%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ELOH%20(Gen%202)%3C%2Ftext%3E%3Ctext%20x%3D%22252%22%20y%3D%22196%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EPOH%3C%2Ftext%3E%3C%2Fsvg%3E)Упрощённая схема поколений managed heap. LOH логически относится к Gen 2; POH — отдельная область для pinned allocations.

**Главная мысль для интервью:** GC оптимизирует автоматическое управление памятью, но не заменяет управление lifetime объектов и внешних ресурсов. Производительность зависит не просто от количества выделений, а от allocation rate, object survival, retention, фрагментации, GC pauses и характера нагрузки.
