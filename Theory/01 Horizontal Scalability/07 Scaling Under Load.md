# Horizontal Scalability — Scaling Under Load

Конспект для технического собеседования Senior Fullstack .NET Developer. Основной акцент — механизмы масштабирования, поведение системы под нагрузкой, ограничения и практические сценарии.

## 1. Horizontal Pod Autoscaling (HPA)

**HPA** — механизм Kubernetes, который автоматически изменяет количество реплик приложения в зависимости от наблюдаемых метрик.

Основные тезисы:

- HPA масштабирует количество Pod'ов, но не увеличивает ресурсы конкретного Pod'а. За это отвечает Vertical Pod Autoscaler (VPA).

- Метрики собираются через Metrics Server, Custom Metrics API или External Metrics API.

- HPA периодически рассчитывает необходимое количество реплик.

- Масштабирование ограничено `minReplicas`, `maxReplicas` и настройками поведения HPA.

- HPA не гарантирует мгновенную реакцию на нагрузку: есть задержки измерения, принятия решения, планирования Pod'ов и запуска приложения.

Приблизительная формула расчёта:

$$
desiredReplicas = \left\lceil currentReplicas \times \frac{currentMetric}{targetMetric} \right\rceil
$$

Например, 4 реплики работают со средней CPU utilization 80%, целевое значение — 50%.

$$
\left\lceil 4 \times 80/50 \right\rceil = 7
$$

HPA будет стремиться увеличить количество реплик до 7 с учётом ограничений и настроек.

**Senior-level нюанс:** увеличение числа Pod'ов не гарантирует увеличение пропускной способности системы. Если bottleneck находится в PostgreSQL, рост числа реплик API может увеличить количество соединений и конкуренцию за ресурсы БД.

---

## 2. CPU-based vs Custom Metrics Scaling

Масштабировать приложение можно по CPU, памяти, количеству запросов, длине очереди или другим метрикам.

| Метрика | Когда применять | Ограничения |
| --- | --- | --- |
| CPU utilization | CPU-bound сервисы | Плохо отражает ожидание I/O |
| Memory utilization | Некоторые memory-bound workloads | Высокая память не всегда означает высокую нагрузку |
| Requests per second | HTTP API | Не учитывает стоимость запроса |
| Active requests | API с длительными запросами | Требует корректных метрик |
| Queue length | Background workers | Не учитывает длительность обработки |
| Queue age | Асинхронные системы | Может быть более полезна для контроля задержек |

**Главный принцип:** масштабирование должно опираться на метрики, коррелирующие с реальным ограничивающим ресурсом или целевым SLO.

Например, ASP.NET Core API может иметь CPU 15%, но при этом отвечать за 5 секунд из-за ожидания PostgreSQL. CPU-based autoscaling в этом случае проблему не решит.

Для .NET-приложений полезно контролировать:

- ThreadPool queue length.

- Active HTTP requests.

- Request duration P95/P99.

- DB connection pool utilization.

- CPU usage.

- GC pauses и allocation rate.

Не каждая метрика пригодна непосредственно для autoscaling. Например, высокая latency может быть следствием перегруженной БД, а не недостатка реплик API.

---

## 3. Queue-based Autoscaling

Принцип — масштабировать consumers на основании количества ожидающих сообщений или задержки их обработки.

Типичные технологии: RabbitMQ, Kafka, Azure Service Bus, Kubernetes Event-driven Autoscaling (KEDA).

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%20136%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%229%22%20y%3D%2251%22%20width%3D%2217%22%20height%3D%2228%22%20rx%3D%223%22%20fill%3D%22%2364748b%22%20opacity%3D%220.5%22%2F%3E%3Crect%20x%3D%2232%22%20y%3D%2251%22%20width%3D%2217%22%20height%3D%2228%22%20rx%3D%223%22%20fill%3D%22%2364748b%22%20opacity%3D%220.7%22%2F%3E%3Crect%20x%3D%2255%22%20y%3D%2251%22%20width%3D%2217%22%20height%3D%2228%22%20rx%3D%223%22%20fill%3D%22%2364748b%22%20opacity%3D%220.9%22%2F%3E%3Cpath%20d%3D%22M83%2065%20H108%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.8%22%20fill%3D%22none%22%2F%3E%3Cpath%20d%3D%22M103%2060%20L109%2065%20L103%2070%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.8%22%20fill%3D%22none%22%2F%3E%3Crect%20x%3D%22111%22%20y%3D%2230%22%20width%3D%2292%22%20height%3D%2269%22%20rx%3D%228%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%2364748b%22%2F%3E%3Crect%20x%3D%22122%22%20y%3D%2252%22%20width%3D%2214%22%20height%3D%2225%22%20rx%3D%223%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.3%22%20stroke%3D%22%2364748b%22%2F%3E%3Crect%20x%3D%22141%22%20y%3D%2252%22%20width%3D%2214%22%20height%3D%2225%22%20rx%3D%223%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.43%22%20stroke%3D%22%2364748b%22%2F%3E%3Crect%20x%3D%22160%22%20y%3D%2252%22%20width%3D%2214%22%20height%3D%2225%22%20rx%3D%223%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.56%22%20stroke%3D%22%2364748b%22%2F%3E%3Crect%20x%3D%22179%22%20y%3D%2252%22%20width%3D%2214%22%20height%3D%2225%22%20rx%3D%223%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.69%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22157%22%20y%3D%2219%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20fill%3D%22currentColor%22%3EQueue%3C%2Ftext%3E%3Cpath%20d%3D%22M205%2065%20H233%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.8%22%2F%3E%3Cpath%20d%3D%22M228%2060%20L234%2065%20L228%2070%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.8%22%20fill%3D%22none%22%2F%3E%3Crect%20x%3D%22241%22%20y%3D%2217%22%20width%3D%2286%22%20height%3D%2229%22%20rx%3D%225%22%20fill%3D%22%230d9488%22%20fill-opacity%3D%22.16%22%20stroke%3D%22%230d9488%22%2F%3E%3Ctext%20x%3D%22284%22%20y%3D%2236%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%3EWorker%201%3C%2Ftext%3E%3Crect%20x%3D%22241%22%20y%3D%2254%22%20width%3D%2286%22%20height%3D%2229%22%20rx%3D%225%22%20fill%3D%22%230d9488%22%20fill-opacity%3D%22.16%22%20stroke%3D%22%230d9488%22%2F%3E%3Ctext%20x%3D%22284%22%20y%3D%2273%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%3EWorker%202%3C%2Ftext%3E%3Crect%20x%3D%22241%22%20y%3D%2291%22%20width%3D%2286%22%20height%3D%2229%22%20rx%3D%225%22%20fill%3D%22%230d9488%22%20fill-opacity%3D%22.16%22%20stroke%3D%22%230d9488%22%2F%3E%3Ctext%20x%3D%22284%22%20y%3D%22110%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%3EWorker%203%3C%2Ftext%3E%3Ctext%20x%3D%2239%22%20y%3D%2296%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%3EProducers%3C%2Ftext%3E%3C%2Fsvg%3E)Очередь отделяет скорость поступления задач от скорости их обработки. Количество workers можно менять независимо от producers.

Основные тезисы:

- KEDA может использовать внешние метрики для управления масштабированием workloads, включая scale-to-zero в поддерживаемых сценариях.

- Важны не только количество сообщений, но и скорость поступления и скорость обработки.

- Увеличение consumers эффективно, пока не достигнут bottleneck downstream-систем.

- Для Kafka параллелизм внутри consumer group ограничивается количеством partitions.

- Необходимо учитывать retries, poison messages, DLQ и повторную доставку.

Приблизительная модель:

$$
workers \geq \frac{\lambda \times t}{u}
$$

Где:

- $\lambda$ — количество входящих сообщений в секунду.

- $t$ — среднее время обработки сообщения одним worker.

- $u$ — целевая загрузка worker, например 0.7.

Пример: поступает 100 сообщений/с, каждое занимает 0.2 с, желаемая загрузка — 70%.

$$
workers \geq 100 \times 0.2 / 0.7 \approx 29
$$

Это упрощённая оценка при последовательной обработке одним worker.

**Senior-level нюанс:** очередь из 10 000 сообщений сама по себе не говорит, сколько нужно consumers. Важно учитывать arrival rate, processing rate и допустимое время ожидания.

---

## 4. Backpressure

**Backpressure** — механизм, позволяющий потребителю или перегруженному компоненту ограничивать скорость поступления работы.

Представим, что API принимает 10 000 запросов/с, а downstream-сервис способен обработать только 3 000 запросов/с.

Без backpressure:

- Растёт количество ожидающих задач.

- Увеличивается использование памяти.

- Растёт latency.

- Возникают timeouts.

- Возможны cascading failures.

Основные техники:

- Bounded queues.

- Ограничение concurrency через `SemaphoreSlim`.

- `System.Threading.Channels` с ограниченной ёмкостью.

- Flow control в streaming-протоколах.

- Отказ от приёма новой работы при перегрузке.

Пример в .NET:

C#

```csharp
var channel = Channel.CreateBounded<Job>(
    new BoundedChannelOptions(1000)
    {
        FullMode = BoundedChannelFullMode.Wait
    });
```

При заполнении очереди `WriteAsync` будет асинхронно ожидать освобождения места.

**Senior-level нюанс:** backpressure не обязательно означает отказ в обслуживании. Можно замедлять producers, ограничивать concurrency или явно возвращать ошибку при достижении лимита.

---

## 5. Rate Limiting

**Rate Limiting** — ограничение скорости поступления запросов или операций.

Основные алгоритмы:

| Алгоритм | Суть | Особенности |
| --- | --- | --- |
| Fixed Window | N запросов за фиксированный интервал | Burst на границе окон |
| Sliding Window | Лимит с учётом скользящего периода | Более равномерный контроль |
| Token Bucket | Запрос расходует токен, токены пополняются | Допускает контролируемые bursts |
| Concurrency Limiter | Ограничивает одновременно выполняемые операции | Не ограничивает RPS напрямую |

В ASP.NET Core есть встроенный Rate Limiting Middleware.

C#

```csharp
builder.Services.AddRateLimiter(options =>
{
    options.AddConcurrencyLimiter("api", limiter =>
    {
        limiter.PermitLimit = 100;
        limiter.QueueLimit = 0;
    });

    options.RejectionStatusCode = 429;
});
```

Важные моменты:

- Rate limiting можно применять по user ID, API key, IP address или endpoint.

- In-memory rate limiter работает в пределах конкретного экземпляра приложения.

- Для глобального лимита на несколько реплик необходима координация — например, через API Gateway или распределённое хранилище.

- HTTP `429 Too Many Requests` может сопровождаться `Retry-After`.

- Concurrency limiting и rate limiting защищают от разных типов перегрузки.

**Senior-level нюанс:** rate limiting защищает систему от неконтролируемой нагрузки, но не увеличивает её capacity.

---

## 6. Load Shedding

**Load Shedding** — преднамеренный отказ от части запросов, когда система приближается к перегрузке.

Разница с Rate Limiting:

- Rate limiting ограничивает заранее определённую скорость.

- Load shedding реагирует на текущее состояние ресурсов системы.

Примеры условий:

- Слишком много in-flight requests.

- Заполнена внутренняя очередь.

- Исчерпан connection pool.

- Превышен latency threshold.

- Downstream-система перегружена.

Возможные действия:

- Возвращать `503 Service Unavailable`.

- Отклонять низкоприоритетные операции.

- Отключать необязательные функции.

- Использовать cached/stale responses, если допустимо.

- Не принимать работу, которую невозможно завершить в пределах deadline.

**Senior-level нюанс:** лучше быстро отклонить часть запросов, чем принять все и допустить деградацию всей системы.

---

## 7. Queue Buffering

Очереди сглаживают кратковременную разницу между скоростью поступления и обработки работы.

Например, сервис обрабатывает 1 000 задач/с, но в течение 10 секунд получает 3 000 задач/с.

За это время накопится:

$$
(3000-1000)\times10=20000
$$

20 000 дополнительных задач.

Очередь позволяет принять этот burst без немедленного увеличения количества consumers, если есть достаточная ёмкость и допустима задержка обработки.

Однако:

- Очередь не увеличивает processing capacity.

- Если arrival rate постоянно превышает processing rate, backlog будет расти бесконечно без ограничений.

- Нужны ограничения размера очереди и политики переполнения.

- Важно контролировать message age, а не только queue length.

- Для надёжной обработки нужны durable storage, acknowledgments и retries.

**Senior-level нюанс:** очередь переносит нагрузку во времени. Она не решает проблему недостаточной постоянной пропускной способности.

---

## 8. Burst Traffic Handling

**Burst traffic** — резкое кратковременное увеличение нагрузки.

Примеры: начало распродажи, массовая отправка уведомлений, запуск рекламной кампании.

Основные механизмы:

- Rate limiting и admission control.

- Queue buffering.

- Кэширование горячих данных.

- Предварительное масштабирование при прогнозируемых пиках.

- Autoscaling.

- CDN для статического контента.

- Ограничение concurrency.

- Load shedding.

Ключевая проблема — **autoscaling имеет задержку**.

Если traffic увеличивается за 2 секунды, а новая реплика становится готова за 30 секунд, HPA не успеет предотвратить кратковременную перегрузку.

Практическое решение — сочетание предварительно доступной capacity, очередей, кэширования и механизмов защиты.

---

## 9. Cold Starts

**Cold Start** — задержка, возникающая при запуске нового экземпляра приложения до момента, когда оно готово обслуживать нагрузку.

Для ASP.NET Core причины могут включать:

- Запуск процесса и инициализацию CLR.

- JIT compilation.

- DI container initialization.

- Загрузку конфигурации.

- Инициализацию зависимостей.

- Установление соединений.

- Прогрев кэшей.

Подходы к оптимизации:

- Ready-to-Run и Native AOT, когда применимо.

- Уменьшение тяжёлой startup-логики.

- Lazy initialization для необязательных ресурсов.

- Прогрев критичных путей выполнения.

- Поддержание минимального количества реплик.

- Корректные startup/readiness probes.

**Senior-level нюанс:** startup probe, readiness probe и liveness probe решают разные задачи. Readiness должна показывать готовность обслуживать запросы, а liveness — необходимость перезапуска зависшего контейнера. Не следует делать liveness зависимой от каждой внешней системы.

---

## 10. Load Testing

**Load Testing** — проверка поведения приложения под ожидаемой нагрузкой.

Что измерять:

- RPS / throughput.

- Latency P50/P95/P99.

- Error rate.

- CPU и memory utilization.

- GC pauses.

- ThreadPool queue length.

- DB query latency.

- DB connection utilization.

- Queue depth / message age.

Инструменты: k6, NBomber, JMeter, Grafana, Prometheus, OpenTelemetry.

Важно тестировать не только HTTP API, но и downstream-системы: PostgreSQL, Redis, message brokers и внешние зависимости.

### Типы нагрузочного тестирования

**Load Test** — проверка при ожидаемой рабочей нагрузке.

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20320%2057%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cpath%20d%3D%22M8%2047%20H312%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.3%22%2F%3E%3Cpath%20d%3D%22M8%2046%20L55%2046%20L90%2020%20L280%2020%20L310%2046%22%20stroke%3D%22%230d9488%22%20stroke-width%3D%222.6%22%20stroke-linejoin%3D%22round%22%20fill%3D%22none%22%2F%3E%3C%2Fsvg%3E)

**Stress Test** — повышение нагрузки до предела capacity и проверка поведения при отказе.

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20320%2057%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cpath%20d%3D%22M8%2047%20H312%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.3%22%2F%3E%3Cpath%20d%3D%22M8%2045%20L50%2040%20L95%2032%20L140%2023%20L185%2014%20L230%207%20L260%207%20L280%2030%20L309%2045%22%20stroke%3D%22%230d9488%22%20stroke-width%3D%222.6%22%20stroke-linejoin%3D%22round%22%20fill%3D%22none%22%2F%3E%3Cpath%20d%3D%22M8%2015%20H312%22%20stroke%3D%22%23e58b32%22%20stroke-dasharray%3D%224%204%22%20opacity%3D%22.75%22%2F%3E%3C%2Fsvg%3E)

**Spike Test** — резкий всплеск нагрузки и оценка времени восстановления.

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20320%2057%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cpath%20d%3D%22M8%2047%20H312%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.3%22%2F%3E%3Cpath%20d%3D%22M8%2043%20H105%20L117%205%20H203%20L215%2043%20H312%22%20stroke%3D%22%230d9488%22%20stroke-width%3D%222.6%22%20stroke-linejoin%3D%22round%22%20fill%3D%22none%22%2F%3E%3C%2Fsvg%3E)

**Soak Test** — длительная нагрузка, позволяющая обнаружить утечки и деградацию.

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20320%2057%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cpath%20d%3D%22M8%2047%20H312%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.3%22%2F%3E%3Cpath%20d%3D%22M8%2044%20L36%2021%20H312%22%20stroke%3D%22%230d9488%22%20stroke-width%3D%222.6%22%20stroke-linejoin%3D%22round%22%20fill%3D%22none%22%2F%3E%3C%2Fsvg%3E)Схематическое изменение интенсивности нагрузки во времени.

**Senior-level нюанс:** нагрузочный тест должен учитывать think time, realistic request distribution, hot endpoints, размер данных и поведение реальных клиентов. Иначе результаты могут быть нерепрезентативными.

---

## 11. Как темы связаны между собой

Предположим, ASP.NET Core API получает 20 000 RPS вместо обычных 2 000.

**Traffic Spike — 20 000 RPS**

**Rate Limiting / Load Shedding**

Контроль входящей нагрузки

**Load Balancer + ASP.NET Core Pods**

HPA масштабирует реплики по метрикам

**Redis / PostgreSQL**

Контроль connection pools и нагрузки

**Queue + Workers**

Buffering, backpressure, KEDA

**Metrics / OpenTelemetry**

P95/P99, error rate, saturation, queue age

Правильная архитектура использует несколько защитных механизмов одновременно. HPA добавляет вычислительные ресурсы, очереди сглаживают пики, backpressure не позволяет бесконтрольно накапливать работу, а rate limiting и load shedding защищают ограниченные ресурсы.

## 12. Типичные вопросы на Senior-интервью

**Ключевой тезис для Senior:** горизонтальная масштабируемость — это не просто увеличение количества экземпляров приложения. Это способность всей системы увеличивать полезный throughput, сохраняя целевые latency и error rate, без переноса bottleneck в общие зависимости.
