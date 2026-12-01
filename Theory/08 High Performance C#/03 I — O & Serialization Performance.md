# High Performance C# — I/O & Serialization Performance

Основные тезисы по всем 9 темам для подготовки к Senior .NET Developer интервью. Акцент на механизмах работы, производительности, ограничениях и типичных вопросах.

## 1. Stream Buffering

**Buffering** — использование промежуточного буфера для уменьшения количества операций чтения и записи в underlying stream.

- `Stream` — абстракция последовательного чтения и записи данных.

- `FileStream`, `NetworkStream`, `MemoryStream` — разные реализации с разной стоимостью I/O.

- `BufferedStream` накапливает данные и выполняет чтение/запись более крупными блоками.

- Маленькие операции чтения и записи могут приводить к избыточным системным вызовам.

- `FileStream` уже имеет механизмы буферизации, поэтому дополнительный `BufferedStream` не всегда полезен.

- `Flush()` сбрасывает буферизированные данные в underlying stream, но не обязательно гарантирует физическую запись на диск.

- `ReadAsync()` и `WriteAsync()` позволяют не блокировать поток на ожидании I/O, если реализация поддерживает настоящие асинхронные операции.

**Senior-level нюанс:** увеличение буфера не всегда улучшает производительность. Необходимо учитывать размер данных, количество одновременных операций, memory footprint и стоимость копирования.

## 2. System.IO.Pipelines

`System.IO.Pipelines` — API для высокопроизводительной обработки потоковых данных с минимизацией копирований и эффективным управлением буферами.

Основные компоненты:

- `PipeReader` — чтение данных.

- `PipeWriter` — запись данных.

- `ReadOnlySequence<byte>` — представление данных, которые могут находиться в нескольких сегментах памяти.

- `SequenceReader<T>` — последовательный разбор данных, включая границы сегментов.

- `AdvanceTo(consumed, examined)` — сообщает, какие байты обработаны и какие просмотрены.

- `FlushAsync()` — предоставляет записанные байты читателю и учитывает backpressure.

Пример: обработка TCP-протокола, где одно логическое сообщение может прийти несколькими сетевыми пакетами.

Важные моменты:

- Нельзя предполагать, что сообщение целиком находится в одном непрерывном массиве.

- Неправильное использование `AdvanceTo()` может приводить к бесконечному циклу, повторной обработке или удержанию памяти.

- Buffers могут переиспользоваться после продвижения reader.

- Pipelines уменьшают необходимость вручную управлять частичными чтениями и буферами.

**Когда использовать:** сетевые протоколы, потоковые парсеры, high-throughput I/O. Для простого чтения небольших файлов обычного `Stream` обычно достаточно.

## 3. High-Performance JSON Serialization

`System.Text.Json` — стандартный механизм JSON-сериализации в современном .NET.

Ключевые тезисы:

- Обычно эффективнее по allocations и throughput, чем reflection-heavy альтернативы в типичных сценариях, но результат зависит от модели и настроек.

- `JsonSerializer.Serialize()` и `Deserialize()` удобны для объектов.

- `Utf8JsonReader` — низкоуровневый forward-only JSON-парсер.

- `Utf8JsonWriter` — низкоуровневая запись JSON.

- Работа непосредственно с UTF-8 помогает избегать промежуточных строк UTF-16.

- `DeserializeAsync()` позволяет читать JSON из потока без обязательного предварительного создания строки.

- Переиспользование `JsonSerializerOptions` уменьшает затраты на создание и прогрев metadata/cache.

Пример лишних аллокаций:

C#

```csharp
var json = await reader.ReadToEndAsync();
var data = JsonSerializer.Deserialize<MyDto>(json);
```

Для потокового чтения:

C#

```csharp
var data = await JsonSerializer.DeserializeAsync<MyDto>(
    stream,
    cancellationToken: cancellationToken);
```

Второй вариант не требует материализовать весь JSON в строку, хотя сам объектный граф всё равно создаётся в памяти.

**Senior-level нюанс:** выбор между DOM (`JsonDocument`, `JsonNode`), POCO-десериализацией и `Utf8JsonReader` зависит от структуры данных, потребности в произвольном доступе и ограничений памяти.

## 4. System.Text.Json Source Generation

Source Generation позволяет генерировать метаданные сериализации на этапе компиляции.

C#

```csharp
[JsonSerializable(typeof(MyDto))]
internal partial class AppJsonContext : JsonSerializerContext
{
}
```

Использование:

C#

```csharp
var json = JsonSerializer.Serialize(
    dto,
    AppJsonContext.Default.MyDto);
```

Преимущества:

- Снижение runtime reflection.

- Меньше затрат на инициализацию сериализатора.

- Улучшение совместимости с trimming и Native AOT.

- Возможность оптимизации сериализации через fast-path generation.

Различия режимов:

- **Metadata mode** — генерирует описание типов и поддерживает более широкий набор сценариев, включая десериализацию.

- **Serialization optimization mode** — генерирует специализированную логику записи JSON для поддерживаемых типов и сценариев.

**Важно:** Source Generation не означает автоматическое ускорение каждого запроса. После прогрева reflection-based serializer разница может быть небольшой, а fast-path имеет ограничения.

## 5. HTTP Connection Pooling

Создание нового TCP/TLS-соединения для каждого HTTP-запроса — дорогостоящая операция.

В .NET за управление соединениями обычно отвечает `SocketsHttpHandler`.

Основные механизмы:

- Connection reuse — повторное использование открытых соединений.

- Keep-Alive — сохранение соединений между запросами.

- HTTP/2 multiplexing — несколько параллельных HTTP-запросов через одно соединение.

- `PooledConnectionLifetime` — максимальное время жизни соединения перед его заменой после завершения использования.

- `PooledConnectionIdleTimeout` — ограничение времени простоя соединений.

- `MaxConnectionsPerServer` — ограничение количества HTTP/1.x-соединений к серверу; для HTTP/2 действуют особенности multiplexing.

Через `IHttpClientFactory`:

C#

```csharp
builder.Services
    .AddHttpClient("external-api")
    .ConfigurePrimaryHttpMessageHandler(() =>
        new SocketsHttpHandler
        {
            PooledConnectionLifetime =
                TimeSpan.FromMinutes(5)
        });
```

**Senior-level нюанс:** `IHttpClientFactory` переиспользует handlers, а не обязательно сами объекты `HttpClient`. Кроме того, длительное удержание typed client может нарушить ожидаемую ротацию handlers.

## 6. Socket Exhaustion

Socket exhaustion возникает, когда приложение исчерпывает доступные сетевые ресурсы.

Распространённый сценарий:

C#

```csharp
using var client = new HttpClient();
await client.GetAsync(url);
```

Если такой код постоянно создаёт новые `HttpClient` вместе с собственными handlers, это может приводить к накоплению TCP-соединений и портов в `TIME_WAIT`.

Ключевые тезисы:

- TCP-соединения потребляют ресурсы ОС и ephemeral ports.

- Закрытие соединения не всегда означает мгновенное освобождение локального порта.

- Частое создание новых connection pools увеличивает накладные расходы.

- `IHttpClientFactory` и долгоживущий `HttpClient` с правильно настроенным handler решают большинство типичных проблем.

- Долгоживущие соединения требуют учёта DNS changes.

- Connection limits и bounded concurrency защищают downstream-сервисы от перегрузки.

**Вопрос на интервью:** почему `HttpClient` реализует `IDisposable`, но его не рекомендуют создавать и уничтожать для каждого запроса?

Ответ: `Dispose()` освобождает ресурсы, но частое уничтожение handler и его соединений мешает повторному использованию connection pool.

## 7. Buffer Reuse

Повторное использование буферов уменьшает количество allocations и нагрузку на GC.

Варианты:

- `ArrayPool<T>.Shared`.

- `MemoryPool<T>.Shared`.

- Reusable buffers в `System.IO.Pipelines`.

- Буферизация через `Span<T>` и `Memory<T>`.

Пример:

C#

```csharp
byte[] buffer = ArrayPool<byte>.Shared.Rent(8192);

try
{
    int read = await stream.ReadAsync(buffer);
    // Обработка buffer[..read]
}
finally
{
    ArrayPool<byte>.Shared.Return(buffer);
}
```

Ключевые нюансы:

- `Rent(8192)` может вернуть массив большего размера.

- Буфер после `Rent()` содержит неопределённые для вашего кода предыдущие данные.

- После `Return()` использовать массив нельзя.

- Возвращённый буфер может содержать чувствительные данные — при необходимости используется `clearArray: true`.

- Pooling удерживает память ради повторного использования, поэтому не всегда сокращает общий memory footprint.

**Senior-level нюанс:** pooling выгоден, когда стоимость аллокаций и сборки мусора действительно существенна. Для маленьких объектов и редких операций он может усложнить код без измеримого выигрыша.

## 8. Streaming vs Buffering Large Payloads

Главное различие — сколько данных приложение одновременно удерживает в памяти.

| Критерий | Buffering | Streaming |
| --- | --- | --- |
| Память | Часто O(N) | Обычно O(buffer size) |
| Простота | Проще | Сложнее |
| Первый результат | После получения данных | Может поступать сразу |
| Большие payloads | Риск высоких allocations | Обычно предпочтительнее |
| Повторное чтение | Удобно | Может потребовать повторного источника |

Пример buffering:

C#

```csharp
var bytes = await httpClient.GetByteArrayAsync(url);
```

Пример streaming:

C#

```csharp
using var response = await httpClient.GetAsync(
    url,
    HttpCompletionOption.ResponseHeadersRead,
    cancellationToken);

response.EnsureSuccessStatusCode();

await using var stream =
    await response.Content.ReadAsStreamAsync(cancellationToken);

// Поэтапная обработка потока
```

Важные моменты:

- `ResponseHeadersRead` позволяет начать обработку до полного получения тела.

- Streaming снижает пиковое потребление памяти.

- Slow consumer может создавать backpressure.

- Cancellation и timeout должны охватывать чтение response body.

- Размер payload необходимо ограничивать даже при streaming.

- Для JSON-массивов `JsonSerializer.DeserializeAsyncEnumerable<T>()` позволяет получать элементы последовательно, без материализации всей коллекции.

**Senior-level нюанс:** streaming не всегда быстрее по общему времени обработки, но обычно обеспечивает более предсказуемое потребление памяти под высокой конкурентной нагрузкой.

## 9. Batch Processing

Batch processing — объединение множества отдельных операций в группы.

Примеры:

- Вставка 1000 записей в БД вместо 1000 отдельных запросов.

- Отправка сообщений брокеру пакетами.

- Обработка файлов блоками.

- Массовые HTTP-операции, если API поддерживает batching.

Преимущества:

- Меньше network round trips.

- Меньше per-operation overhead.

- Выше потенциальный throughput.

- Возможность более эффективной работы с I/O.

Ограничения:

- Большие batches повышают latency отдельных элементов.

- Увеличивается потребление памяти.

- Ошибка одного элемента усложняет обработку всего пакета.

- Длительные транзакции могут усиливать lock contention.

- Нужны механизмы partial failure handling, retry и idempotency.

Обычно выбирают ограничения одновременно по размеру и времени:

- Max batch size.

- Max batch wait time.

- Max concurrency.

**Senior-level нюанс:** максимальный batch size редко является оптимальным. Необходимо измерять throughput, latency, memory usage и влияние на downstream.

---

## Ключевые вопросы Senior-интервью

Нажмите на вопрос, чтобы проверить ответ.

---

---

---

---

---

---

---

Главный принцип для Senior: **сначала определить bottleneck измерениями, затем выбрать оптимизацию**. Снижение allocations, увеличение размера буфера, pooling и batching сами по себе не гарантируют улучшения P95/P99 latency или throughput.
