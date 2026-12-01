# SQL Transactions & Locks — Deadlocks & Contention

Основные тезисы для технического интервью Senior .NET Developer с акцентом на PostgreSQL: механизмы работы, типовые проблемы, диагностика и практические решения.

## 1. Причины возникновения Deadlocks

**Deadlock (взаимная блокировка)** — ситуация, когда две или более транзакции ожидают освобождения ресурсов друг другом. Ни одна из них не может продолжить выполнение.

Классический пример:

SQL

```sql
-- Transaction A
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
-- Получена блокировка строки id = 1

UPDATE accounts SET balance = balance + 100 WHERE id = 2;
-- Ожидание Transaction B
```

SQL

```sql
-- Transaction B
BEGIN;
UPDATE accounts SET balance = balance - 50 WHERE id = 2;
-- Получена блокировка строки id = 2

UPDATE accounts SET balance = balance + 50 WHERE id = 1;
-- Ожидание Transaction A
```

Получается циклическая зависимость:

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20330%20145%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%2212%22%20y%3D%229%22%20width%3D%22134%22%20height%3D%2246%22%20rx%3D%228%22%20fill%3D%22%232471A3%22%20fill-opacity%3D%220.13%22%20stroke%3D%22%232471A3%22%2F%3E%3Crect%20x%3D%22184%22%20y%3D%229%22%20width%3D%22134%22%20height%3D%2246%22%20rx%3D%228%22%20fill%3D%22%232471A3%22%20fill-opacity%3D%220.13%22%20stroke%3D%22%232471A3%22%2F%3E%3Cg%20font-size%3D%2212%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3E%3Ctext%20x%3D%2279%22%20y%3D%2228%22%20font-weight%3D%22600%22%3ETransaction%20A%3C%2Ftext%3E%3Ctext%20x%3D%2279%22%20y%3D%2244%22%3E%D0%B4%D0%B5%D1%80%D0%B6%D0%B8%D1%82%20row%201%3C%2Ftext%3E%3Ctext%20x%3D%22251%22%20y%3D%2228%22%20font-weight%3D%22600%22%3ETransaction%20B%3C%2Ftext%3E%3Ctext%20x%3D%22251%22%20y%3D%2244%22%3E%D0%B4%D0%B5%D1%80%D0%B6%D0%B8%D1%82%20row%202%3C%2Ftext%3E%3C%2Fg%3E%3Cpath%20d%3D%22M146%2020%20H178%22%20stroke%3D%22%23D97706%22%20stroke-width%3D%222%22%20fill%3D%22none%22%2F%3E%3Cpath%20d%3D%22M172%2015%20L180%2020%20L172%2025%22%20stroke%3D%22%23D97706%22%20stroke-width%3D%222%22%20fill%3D%22none%22%2F%3E%3Cpath%20d%3D%22M184%2044%20H152%22%20stroke%3D%22%23D97706%22%20stroke-width%3D%222%22%20fill%3D%22none%22%2F%3E%3Cpath%20d%3D%22M158%2039%20L150%2044%20L158%2049%22%20stroke%3D%22%23D97706%22%20stroke-width%3D%222%22%20fill%3D%22none%22%2F%3E%3Cg%20font-size%3D%2211%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3E%3Ctext%20x%3D%22165%22%20y%3D%2275%22%3E%D0%A6%D0%B8%D0%BA%D0%BB%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%BE%D0%B5%20%D0%BE%D0%B6%D0%B8%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5%3C%2Ftext%3E%3C%2Fg%3E%3Crect%20x%3D%2257%22%20y%3D%2293%22%20width%3D%22216%22%20height%3D%2240%22%20rx%3D%228%22%20fill%3D%22%23C2410C%22%20fill-opacity%3D%220.10%22%20stroke%3D%22%23C2410C%22%2F%3E%3Ctext%20x%3D%22165%22%20y%3D%22109%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20font-weight%3D%22600%22%20fill%3D%22currentColor%22%3EPostgreSQL%20%D0%BE%D0%B1%D0%BD%D0%B0%D1%80%D1%83%D0%B6%D0%B8%D0%B2%D0%B0%D0%B5%D1%82%3C%2Ftext%3E%3Ctext%20x%3D%22165%22%20y%3D%22124%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20fill%3D%22currentColor%22%3Edeadlock%20%D0%B8%20%D0%BE%D1%82%D0%BC%D0%B5%D0%BD%D1%8F%D0%B5%D1%82%20%D1%82%D1%80%D0%B0%D0%BD%D0%B7%D0%B0%D0%BA%D1%86%D0%B8%D1%8E%3C%2Ftext%3E%3C%2Fsvg%3E)

Важные моменты:

- Deadlock может возникнуть при `UPDATE`, `DELETE`, `SELECT FOR UPDATE`, работе с внешними ключами, DDL и advisory locks.

- Обычное ожидание блокировки — ещё не deadlock. Deadlock требует цикла ожидания.

- PostgreSQL автоматически обнаруживает deadlock и прерывает одну из транзакций.

- SQLSTATE ошибки — `40P01` (`deadlock_detected`).

**На интервью:** Deadlock — не обязательно признак ошибки PostgreSQL или высокого уровня изоляции. Обычно это следствие несовместимых порядков захвата блокировок конкурентными транзакциями.

## 2. Deadlock Detection

PostgreSQL использует механизм обнаружения циклов в графе ожидания блокировок (wait-for graph).

Как работает:

1. Транзакция запрашивает блокировку, которую невозможно немедленно получить.

2. PostgreSQL ожидает в течение `deadlock_timeout`.

3. Если ожидание сохраняется, запускается проверка на deadlock.

4. При обнаружении неразрешимого цикла PostgreSQL отменяет одну транзакцию.

5. Её блокировки освобождаются, позволяя другим транзакциям продолжить работу.

По умолчанию:

SQL

```sql
SHOW deadlock_timeout;
-- 1s
```

Важные нюансы:

- `deadlock_timeout` — не максимальная длительность ожидания блокировки.

- Проверка может не запускаться, если блокировка освободилась раньше.

- PostgreSQL может обнаружить deadlock, затрагивающий более двух транзакций.

- После ошибки транзакция переходит в aborted state и требует `ROLLBACK` (либо отката к savepoint, если ошибка произошла внутри него).

**На интервью:** PostgreSQL использует deadlock detection, а не гарантированное предотвращение deadlock. На стороне приложения всё равно необходима корректная стратегия повторения транзакций.

## 3. Lock Ordering

**Lock Ordering** — дисциплина захвата блокировок в одинаковом порядке во всех транзакциях.

Например, при переводе денег между счетами всегда сначала блокировать счёт с меньшим ID, затем с большим.

SQL

```sql
BEGIN;

SELECT id
FROM accounts
WHERE id = 1
FOR UPDATE;

SELECT id
FROM accounts
WHERE id = 2
FOR UPDATE;

-- Обновления счетов

COMMIT;
```

При обратном переводе порядок блокировок должен остаться таким же: `1 → 2`, а не `2 → 1`.

Практические правила:

- Определить глобальный порядок по ключу, например `account_id`.

- Следовать ему при каждом пути выполнения бизнес-операции.

- Учитывать не только явно блокируемые строки, но и блокировки, возникающие при проверках FK, триггерах и индексных операциях.

- Минимизировать количество захватываемых ресурсов.

Нюанс PostgreSQL: для строгого порядка в сложных сценариях надёжнее явно захватывать строки последовательно. Не следует безусловно полагаться на порядок строк из произвольного `UPDATE`.

**На интервью:** Consistent Lock Ordering — один из наиболее эффективных методов предотвращения классических deadlock между несколькими ресурсами.

## 4. Lock Timeout

`lock_timeout` ограничивает максимальное время ожидания получения блокировки.

SQL

```sql
BEGIN;

SET LOCAL lock_timeout = '2s';

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

COMMIT;
```

Если блокировка не получена за две секунды:

Обычный текст`ERROR: canceling statement due to lock timeout
SQLSTATE: 55P03`

Сравнение параметров:

| Параметр | Назначение |
| --- | --- |
| `lock_timeout` | Ограничивает ожидание блокировки |
| `statement_timeout` | Ограничивает длительность выполнения statement |
| `idle_in_transaction_session_timeout` | Прерывает сессию, простаивающую внутри транзакции |
| `deadlock_timeout` | Задержка перед проверкой deadlock |

Нюансы:

- `lock_timeout` применяется к попыткам получения блокировок, а не ко всей транзакции.

- При `lock_timeout` statement завершается ошибкой, и транзакция обычно требует rollback.

- `statement_timeout` может сработать независимо от наличия блокировок.

- Если `statement_timeout` меньше либо равен `lock_timeout`, последний зачастую не имеет практического эффекта.

**На интервью:** Timeout защищает систему от бесконечного ожидания, но не устраняет первопричину contention.

## 5. Blocking Chains

**Blocking Chain** — цепочка транзакций, ожидающих ресурсы, удерживаемые другими транзакциями.

Пример:

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20330%2094%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%225%22%20y%3D%2210%22%20width%3D%2299%22%20height%3D%2241%22%20rx%3D%227%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.12%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%2254.5%22%20y%3D%2227%22%20font-size%3D%2213%22%20font-weight%3D%22600%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3ET3%3C%2Ftext%3E%3Ctext%20x%3D%2254.5%22%20y%3D%2242%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3E%D0%BE%D0%B6%D0%B8%D0%B4%D0%B0%D0%B5%D1%82%3C%2Ftext%3E%3Crect%20x%3D%22115%22%20y%3D%2210%22%20width%3D%2299%22%20height%3D%2241%22%20rx%3D%227%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.12%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22164.5%22%20y%3D%2227%22%20font-size%3D%2213%22%20font-weight%3D%22600%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3ET2%3C%2Ftext%3E%3Ctext%20x%3D%22164.5%22%20y%3D%2242%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3E%D0%BE%D0%B6%D0%B8%D0%B4%D0%B0%D0%B5%D1%82%3C%2Ftext%3E%3Crect%20x%3D%22225%22%20y%3D%2210%22%20width%3D%2299%22%20height%3D%2241%22%20rx%3D%227%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.12%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22274.5%22%20y%3D%2227%22%20font-size%3D%2213%22%20font-weight%3D%22600%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3ET1%3C%2Ftext%3E%3Ctext%20x%3D%22274.5%22%20y%3D%2242%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3E%D0%B4%D0%B5%D1%80%D0%B6%D0%B8%D1%82%20lock%3C%2Ftext%3E%3Cg%20stroke%3D%22%23D97706%22%20stroke-width%3D%222%22%20fill%3D%22none%22%3E%3Cpath%20d%3D%22M104%2030%20H112%20M109%2026%20L113%2030%20L109%2034%22%2F%3E%3Cpath%20d%3D%22M214%2030%20H222%20M219%2026%20L223%2030%20L219%2034%22%2F%3E%3C%2Fg%3E%3Ctext%20x%3D%22165%22%20y%3D%2276%22%20font-size%3D%2212%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3E%D0%9D%D0%B5%D1%82%20%D1%86%D0%B8%D0%BA%D0%BB%D0%B0%20%E2%80%94%20%D1%8D%D1%82%D0%BE%20%D0%B1%D0%BB%D0%BE%D0%BA%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5%2C%20%D0%BD%D0%B5%20deadlock%3C%2Ftext%3E%3C%2Fsvg%3E)

Здесь T1 блокирует T2, а T2 — T3. Если T1 долго не завершает транзакцию, задержки распространяются на остальные запросы.

Последствия:

- Увеличение P95/P99 latency.

- Рост количества активных соединений.

- Исчерпание connection pool.

- Рост очереди ожидающих запросов.

- Снижение throughput даже при невысокой загрузке CPU.

В PostgreSQL полезна функция:

SQL

```sql
SELECT pg_blocking_pids(pid)
FROM pg_stat_activity
WHERE pid = 12345;
```

Она возвращает PID процессов, мешающих выбранной сессии получить блокировку.

**На интервью:** Один long-running transaction способен вызвать деградацию всего API, хотя CPU и дисковая подсистема при этом могут оставаться практически незагруженными.

## 6. Диагностика через pg_locks и pg_stat_activity

Основные системные представления PostgreSQL:

- `pg_stat_activity` — информация о текущих сессиях, запросах и ожиданиях.

- `pg_locks` — информация о блокировках, удерживаемых и ожидаемых сессиями.

- `pg_blocking_pids()` — позволяет определить, какие сессии блокируют конкретную сессию.

### Найти запросы, ожидающие блокировку

SQL

```sql
SELECT
    pid,
    usename,
    state,
    wait_event_type,
    wait_event,
    now() - query_start AS query_duration,
    now() - xact_start AS transaction_duration,
    query
FROM pg_stat_activity
WHERE wait_event_type = 'Lock'
ORDER BY query_start;
```

Обрати внимание:

- `state = 'active'` и `wait_event_type = 'Lock'` — запрос выполняется, но ожидает блокировку.

- `state = 'idle in transaction'` — сессия не выполняет запрос, но её транзакция остаётся открытой и может удерживать блокировки.

- `query_start` показывает начало текущего или последнего запроса; `xact_start` — начало транзакции.

- `wait_event` помогает понять, какой именно ресурс ожидается.

### Найти блокирующие запросы

SQL

```sql
SELECT
    blocked.pid AS blocked_pid,
    blocked.query AS blocked_query,
    blocker.pid AS blocker_pid,
    blocker.state AS blocker_state,
    blocker.query AS blocker_query,
    now() - blocker.xact_start AS blocker_xact_age
FROM pg_stat_activity blocked
CROSS JOIN LATERAL unnest(
    pg_blocking_pids(blocked.pid)
) AS blocking(blocker_pid)
JOIN pg_stat_activity blocker
    ON blocker.pid = blocking.blocker_pid;
```

Это один из наиболее полезных запросов при production troubleshooting.

### Посмотреть блокировки

SQL

```sql
SELECT
    pid,
    locktype,
    relation::regclass AS relation,
    mode,
    granted
FROM pg_locks
WHERE pid IS NOT NULL;
```

`granted = true` означает, что блокировка уже получена, `false` — ожидается.

Нюанс: row-level locks обычно не отображаются как отдельные записи о каждой заблокированной строке в `pg_locks`. Ожидание конкурентного изменения строки часто проявляется как ожидание `transactionid`.

### Дополнительные средства

Для production-диагностики полезны:

- `log_lock_waits = on` — логирование длительного ожидания блокировок.

- `deadlock_timeout` — определяет порог для таких сообщений.

- `pg_stat_statements` — помогает анализировать статистику выполнения запросов, но не показывает непосредственно граф блокировок.

- `pg_cancel_backend(pid)` — отменяет текущий запрос.

- `pg_terminate_backend(pid)` — завершает сессию и откатывает её незавершённую транзакцию.

**На интервью:** Сначала найти root blocker, а не пытаться отменить все ожидающие запросы. Особенно важно проверить сессии `idle in transaction`.

## 7. Transaction Retry Policies

В PostgreSQL существуют ошибки конкурентного доступа, при которых имеет смысл повторить транзакцию.

| SQLSTATE | Ошибка | Retry |
| --- | --- | --- |
| `40P01` | Deadlock detected | Да |
| `40001` | Serialization failure | Да |
| `55P03` | Lock not available / timeout | Иногда |
| `23505` | Unique violation | Зависит от бизнес-логики |

Ключевые требования:

- Повторять **всю транзакцию**, включая чтение и вычисление новых значений, а не только последний `UPDATE`.

- Использовать ограниченное количество повторов.

- Добавлять exponential backoff и jitter.

- Учитывать `CancellationToken` и общий deadline операции.

- Не повторять бездумно внешние побочные эффекты: HTTP-вызовы, отправку сообщений и платежи.

- Для uncertain commit outcomes предусматривать идемпотентность.

### Пример retry в C# / Npgsql

C#

```csharp
static async Task ExecuteWithRetryAsync(
    Func<CancellationToken, Task> operation,
    CancellationToken ct)
{
    const int maxAttempts = 3;

    for (int attempt = 1; ; attempt++)
    {
        ct.ThrowIfCancellationRequested();

        try
        {
            await operation(ct);
            return;
        }
        catch (PostgresException ex)
            when (
                ex.SqlState is "40P01" or "40001"
                && attempt < maxAttempts)
        {
            var delay = TimeSpan.FromMilliseconds(
                50 * Math.Pow(2, attempt - 1)
                + Random.Shared.Next(0, 100));

            await Task.Delay(delay, ct);
        }
    }
}
```

Здесь предполагается, что `operation` создаёт новую транзакцию на каждой попытке и корректно освобождает её ресурсы при ошибке. Для EF Core следует учитывать execution strategy и её правила работы с пользовательскими транзакциями.

**На интервью:** Retry помогает восстановиться после конкурентного конфликта, но под высокой нагрузкой агрессивные retries могут ещё сильнее увеличить contention.

## 8. Lock Contention под высокой нагрузкой

**Lock Contention** — ситуация, когда большое количество транзакций конкурируют за одни и те же ресурсы.

Типичный пример — счётчик:

SQL

```sql
UPDATE counters
SET value = value + 1
WHERE id = 1;
```

Сам запрос атомарен и корректен. Однако при тысячах конкурентных обновлений одной строки все операции будут вынуждены конкурировать за её блокировку.

Результат:

- Операции сериализуются на hot row.

- Рост числа параллельных запросов перестаёт увеличивать throughput.

- Увеличивается P95/P99 latency.

- Возрастает нагрузка на connection pool.

- Могут появиться таймауты и накопление очередей.

Типовые способы оптимизации:

| Подход | Когда применять |
| --- | --- |
| Sharded counters | Высокая частота обновлений одного счётчика |
| Batching | Можно объединять несколько операций |
| Queue + single consumer | Допустима асинхронная последовательная обработка |
| `SKIP LOCKED` | Несколько workers конкурентно выбирают задания |
| Optimistic concurrency | Конфликты относительно редкие |
| `NOWAIT` | Лучше быстро отказать, чем ожидать |
| Уменьшение transaction scope | Блокировки удерживаются слишком долго |

Например, в очереди заданий:

SQL

```sql
SELECT id
FROM jobs
WHERE status = 'pending'
ORDER BY id
LIMIT 10
FOR UPDATE SKIP LOCKED;
```

Несколько workers могут выбирать разные доступные задания без ожидания строк, уже заблокированных другими workers.

Но `SKIP LOCKED` не гарантирует строгий FIFO и не подходит для произвольных сценариев, требующих согласованного полного набора данных.

**На интервью:** Не всякое contention решается индексом или увеличением числа соединений. Если bottleneck — одна горячая строка, добавление параллелизма может только ухудшить ситуацию.

## 9. Минимизация времени удержания блокировок

Основной принцип: **транзакция должна выполнять только операции, которым действительно требуется общая атомарность**.

Плохой пример:

C#

```csharp
await using var transaction =
    await db.Database.BeginTransactionAsync(ct);

var order = await db.Orders.FindAsync([orderId], ct);

// Внешний HTTP-вызов внутри транзакции
var result = await paymentClient.ProcessAsync(order!, ct);

order!.Status = "Paid";

await db.SaveChangesAsync(ct);
await transaction.CommitAsync(ct);
```

Транзакция остаётся открытой во время внешнего вызова. Если до HTTP-вызова уже были получены блокировки, они могут удерживаться на протяжении всего сетевого ожидания.

Более правильный подход — разделить внешнее взаимодействие и атомарное изменение состояния. При этом необходимо отдельно обеспечить согласованность между платёжной системой и БД: через idempotency keys, state machine, Outbox или Saga.

Практические рекомендации:

- Не делать внешние HTTP-вызовы внутри транзакции без крайней необходимости.

- Сначала выполнять валидацию, не требующую блокировок.

- Захватывать блокировки как можно позже.

- Завершать транзакции сразу после необходимых изменений.

- Использовать атомарные SQL-операции вместо read-modify-write, где это возможно.

- Не выполнять длительную обработку данных между `SELECT FOR UPDATE` и `COMMIT`.

- Следить за `idle in transaction` и длительными транзакциями.

- Использовать `SET LOCAL` для транзакционных timeout-настроек.

**На интервью:** Минимизация длительности транзакций уменьшает вероятность конфликтов и повышает пропускную способность, но не заменяет корректного управления конкурентным доступом.

---

## Быстрая проверка перед собеседованием

---

---

---

---

---

---

---

---

---

0 из 9 ответов открыто

Главный Senior-level тезис: при проблемах с блокировками важно уметь отличать **deadlock, lock contention, медленное выполнение SQL и исчерпание connection pool**. Эти проблемы могут выглядеть одинаково со стороны API (высокая latency и timeout), но требуют разных способов диагностики и устранения.
