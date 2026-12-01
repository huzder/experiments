# PostgreSQL — Database Operations

Шпаргалка для Senior .NET Developer interview. По каждой из 10 тем — основные механизмы, практические нюансы, ограничения и моменты, на которых часто проверяют глубину понимания.

## 1. Streaming vs Logical Replication

В PostgreSQL есть два основных подхода к репликации.

### Physical Streaming Replication

- Реплицирует изменения на физическом уровне через WAL (Write-Ahead Log).

- Primary отправляет WAL records на standby, который воспроизводит изменения.

- Реплицируется весь кластер PostgreSQL, а не отдельные таблицы.

- Standby обычно работает в режиме read-only (Hot Standby).

- Требует совместимости физических форматов и одинаковой major-версии PostgreSQL.

- Используется для High Availability, Disaster Recovery, Read Replicas.

**Режимы подтверждения:**

- Asynchronous — primary не ждёт подтверждения от standby. Быстрее, но при аварии возможна потеря последних подтверждённых транзакций.

- Synchronous — в зависимости от `synchronous_commit` primary ждёт подтверждения WAL от синхронной standby (получения, записи, flush или применения). Увеличивает commit latency, но позволяет усилить гарантии сохранности данных.

### Logical Replication

- Реплицирует логические изменения данных: `INSERT`, `UPDATE`, `DELETE`, а также `TRUNCATE`.

- Использует модель Publisher → Subscriber.

- Можно реплицировать выбранные таблицы и определённые подмножества данных.

- Подходит для миграции между major-версиями PostgreSQL, интеграций, частичной репликации.

- DDL (например, `ALTER TABLE`) автоматически не реплицируется.

- Для корректной репликации `UPDATE` и `DELETE` необходима подходящая replica identity.

- Последовательности (sequence state) обычной логической репликацией не синхронизируются.

| Критерий | Physical | Logical |
| --- | --- | --- |
| Уровень | WAL / физические изменения | Изменения строк |
| Отдельные таблицы | Нет | Да |
| Репликация DDL | Да, физически | Нет |
| Major-версии | Должны совпадать | Могут различаться |
| HA / Failover | Типичный вариант | Требует дополнительных решений |
| Миграция версий | Не между major-версиями | Подходит |

**Senior-нюанс:** ни физическая, ни логическая репликация автоматически не решают failover и split-brain. Для HA нужны механизмы выбора primary, fencing и управления переключением.

---

## 2. Read Replicas

Read Replica — копия базы, на которую можно перенаправлять запросы чтения.

Основная цель — масштабирование read-heavy нагрузки и, иногда, изоляция аналитических запросов от primary.

**Ключевые тезисы:**

- Primary обслуживает запись, replica — чтение.

- Реплики не увеличивают write capacity основного сервера.

- Read Replica не гарантирует актуальность данных относительно primary.

- При асинхронной репликации возможна eventual consistency.

- Сложные запросы на replica могут конфликтовать с применением WAL и отменяться.

- Дополнительные реплики увеличивают затраты на инфраструктуру, WAL retention и мониторинг.

### Read-after-write consistency

Типичная проблема:

1. Пользователь обновляет профиль через primary.

2. API отвечает `200 OK`.

3. Следующий GET попадает на replica.

4. Replica ещё не получила изменение.

5. Пользователь видит старые данные.

**Варианты решения:**

- Читать с primary после критичных записей.

- Использовать sticky routing на определённое время.

- Отслеживать WAL LSN и ждать, пока replica применит нужный LSN.

- Допускать eventual consistency там, где это приемлемо.

**Senior-нюанс:** нельзя безусловно отправлять все `SELECT` на реплики. Некоторые операции чтения должны видеть актуальное состояние транзакционных данных.

---

## 3. Replication Lag

Replication lag — отставание реплики от primary.

Причины:

- Network latency и ограниченная пропускная способность.

- Высокая интенсивность записи.

- Медленный диск replica.

- CPU bottleneck.

- Долгие запросы на Hot Standby, конфликтующие с WAL replay.

- Перегрузка инфраструктуры репликации.

### Как мониторить

На primary:

SQL

```sql
SELECT
    application_name,
    state,
    sync_state,
    sent_lsn,
    write_lsn,
    flush_lsn,
    replay_lsn,
    write_lag,
    flush_lag,
    replay_lag
FROM pg_stat_replication;
```

На replica:

SQL

```sql
SELECT
    pg_is_in_recovery(),
    pg_last_wal_receive_lsn(),
    pg_last_wal_replay_lsn(),
    pg_last_xact_replay_timestamp();
```

Важно понимать разницу:

- **Transport lag** — WAL ещё не доставлен.

- **Write/flush lag** — WAL доставлен, но ещё не записан или не сброшен на диск.

- **Replay lag** — WAL получен, но изменения ещё не применены.

`pg_last_xact_replay_timestamp()` не всегда позволяет определить настоящее отставание: при отсутствии новых транзакций timestamp может быть старым даже у полностью синхронизированной реплики.

**Senior-нюанс:** replication lag — не только operational metric. Это часть consistency model приложения. Иногда допустимо отставание в секунды, а иногда даже десятки миллисекунд неприемлемы.

---

## 4. Backup / Restore / PITR

Главная идея: **репликация не заменяет резервное копирование**.

Если на primary ошибочно удалить таблицу, это удаление распространится и на реплики.

### Основные способы резервного копирования

| Способ | Особенности |
| --- | --- |
| `pg_dump` | Логический backup отдельной БД, позволяет выборочное восстановление объектов |
| `pg_dumpall` | Логический backup всех БД и глобальных объектов кластера |
| `pg_basebackup` | Физическая базовая копия кластера |
| Base backup + WAL | Основа для Point-in-Time Recovery |
| pgBackRest / Barman | Автоматизация backup, WAL archiving, retention и восстановления |

### PITR — Point-in-Time Recovery

Позволяет восстановить базу до конкретного момента времени.

Пример: в 14:05 случайно выполнили `DELETE FROM orders` без `WHERE`. Требуется восстановить состояние до удаления.

Механизм:

1. Восстановить base backup.

2. Предоставить архивные WAL-файлы.

3. Настроить recovery target перед ошибочной транзакцией.

4. PostgreSQL воспроизведёт WAL до указанной точки.

Для PITR нужна непрерывная доступная цепочка WAL от соответствующего backup до целевой точки.

### RPO и RTO

- **RPO (Recovery Point Objective)** — сколько данных бизнес может позволить себе потерять.

- **RTO (Recovery Time Objective)** — сколько времени может занять восстановление.

Например:

- RPO = 5 минут.

- RTO = 30 минут.

Это означает, что архитектура должна обеспечивать потерю не более пяти минут данных и восстановление сервиса в пределах 30 минут при оговорённых сценариях отказа.

**Senior-нюанс:** успешное создание backup не означает, что восстановление действительно возможно. Необходимы регулярные restore drills, проверка целостности и мониторинг WAL archiving.

---

## 5. High Availability / Failover

High Availability — способность системы продолжать работу при отказе отдельных компонентов.

Типичная архитектура:

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%20212%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%22111%22%20y%3D%228%22%20width%3D%22118%22%20height%3D%2234%22%20rx%3D%227%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.14%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%2229%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20font-weight%3D%22600%22%3E.NET%20API%3C%2Ftext%3E%3Cpath%20d%3D%22M170%2042V62%22%20stroke%3D%22%2364748b%22%20stroke-width%3D%221.7%22%2F%3E%3Cpath%20d%3D%22M166%2057L170%2063L174%2057%22%20fill%3D%22none%22%20stroke%3D%22%2364748b%22%20stroke-width%3D%221.7%22%2F%3E%3Crect%20x%3D%2291%22%20y%3D%2264%22%20width%3D%22158%22%20height%3D%2236%22%20rx%3D%227%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.14%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%2286%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%3EHAProxy%20%2F%20PgBouncer%3C%2Ftext%3E%3Cpath%20d%3D%22M170%20100V121H85V135%22%20stroke%3D%22%2364748b%22%20stroke-width%3D%221.6%22%20fill%3D%22none%22%2F%3E%3Cpath%20d%3D%22M170%20121H255V135%22%20stroke%3D%22%2364748b%22%20stroke-width%3D%221.6%22%20fill%3D%22none%22%20stroke-dasharray%3D%224%203%22%2F%3E%3Crect%20x%3D%2213%22%20y%3D%22136%22%20width%3D%22144%22%20height%3D%2245%22%20rx%3D%227%22%20fill%3D%22%2316a34a%22%20fill-opacity%3D%22.09%22%20stroke%3D%22%2316a34a%22%2F%3E%3Ctext%20x%3D%2285%22%20y%3D%22155%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20font-weight%3D%22600%22%3EPrimary%3C%2Ftext%3E%3Ctext%20x%3D%2285%22%20y%3D%22170%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%3ERead%20%2F%20Write%3C%2Ftext%3E%3Crect%20x%3D%22183%22%20y%3D%22136%22%20width%3D%22144%22%20height%3D%2245%22%20rx%3D%227%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22255%22%20y%3D%22155%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20font-weight%3D%22600%22%3EStandby%3C%2Ftext%3E%3Ctext%20x%3D%22255%22%20y%3D%22170%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%3ERead%20%2F%20Replay%20WAL%3C%2Ftext%3E%3Cpath%20d%3D%22M157%20158H181%22%20stroke%3D%22%2364748b%22%20stroke-width%3D%221.6%22%2F%3E%3Cpath%20d%3D%22M176%20154L182%20158L176%20162%22%20stroke%3D%22%2364748b%22%20stroke-width%3D%221.6%22%20fill%3D%22none%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22200%22%20font-size%3D%2210%22%20fill%3D%22%2364748b%22%20text-anchor%3D%22middle%22%3EReplication%20%2F%20automatic%20failover%3C%2Ftext%3E%3C%2Fsvg%3E)Упрощённая схема: механизм HA (например, Patroni) управляет ролями и переключением, а proxy направляет подключения.

### Failover

При отказе primary:

1. Система обнаруживает проблему.

2. Определяет наиболее подходящую standby.

3. Исключает возможность возвращения старого primary как активного writer.

4. Выполняет promotion standby.

5. Переключает клиентские соединения.

6. Восстанавливает необходимое количество реплик.

Инструменты:

- Patroni — управление HA с использованием distributed consensus/DCS.

- etcd / Consul — могут использоваться для координации и leader election.

- HAProxy — маршрутизация соединений.

- PgBouncer — connection pooling, но не полноценный HA orchestrator.

### Split-brain

Самый опасный сценарий — два экземпляра одновременно считают себя primary и принимают запись.

Это может привести к расхождению истории данных.

**Senior-нюансы:**

- Automatic failover без надёжного fencing опасен.

- При async replication существует ненулевой риск потери подтверждённых транзакций.

- Synchronous replication повышает гарантии, но может ухудшать availability при отказах.

- Failover должен проверяться на практике.

- После переключения приложениям обычно нужно переподключиться; часть транзакций завершится ошибками.

---

## 6. Partition Maintenance

Partitioning — разделение большой логической таблицы на физические части (partitions).

Основные виды в PostgreSQL:

- `RANGE` — диапазоны, например по дате.

- `LIST` — фиксированные значения, например регион.

- `HASH` — распределение по хешу ключа.

### Пример

SQL

```sql
CREATE TABLE orders (
    id bigint,
    created_at timestamp NOT NULL,
    amount numeric
) PARTITION BY RANGE (created_at);

CREATE TABLE orders_2026_10
PARTITION OF orders
FOR VALUES FROM ('2026-10-01')
TO ('2026-11-01');
```

### Зачем нужно

- Partition pruning — исключение ненужных партиций при выполнении запроса.

- Упрощение удаления старых данных через `DROP` / `DETACH PARTITION`.

- Более удобное обслуживание индексов и отдельных частей данных.

- Уменьшение объёма данных, обрабатываемого некоторыми запросами.

### Важные ограничения

- Partitioning не гарантирует ускорение любых запросов.

- Неправильный partition key может привести к сканированию множества partitions.

- В PostgreSQL уникальные ограничения на partitioned table должны включать все столбцы ключа партиционирования.

- Слишком большое количество partitions увеличивает overhead планирования и обслуживания.

- Нет автоматического глобального индекса, охватывающего все partitions.

### Partition maintenance

В production обычно автоматизируют:

1. Создание partitions заранее.

2. Контроль появления новых диапазонов.

3. Удаление или архивирование старых partitions.

4. Мониторинг размеров и индексов.

5. Проверку partition pruning.

**Senior-нюанс:** partitioning и sharding — разные понятия. Partitioning обычно разделяет данные внутри одного PostgreSQL-кластера, тогда как sharding распределяет их по разным серверам или кластерам.

---

## 7. Monitoring PostgreSQL

Мониторинг должен помогать ответить на четыре основных вопроса:

- Что ограничивает производительность?

- Почему растёт latency?

- Какие ресурсы приближаются к saturation?

- Есть ли риск потери доступности или данных?

### Основные инструменты

| Инструмент | Назначение |
| --- | --- |
| `pg_stat_activity` | Активные соединения, запросы, ожидания |
| `pg_stat_statements` | Агрегированная статистика SQL-запросов |
| `pg_locks` | Блокировки |
| `pg_stat_user_tables` | Статистика таблиц, dead tuples |
| `pg_stat_replication` | Состояние физических реплик |
| `pg_stat_database` | Общая статистика по БД |
| `pg_stat_io` | Детальная статистика I/O |
| Prometheus / Grafana | Метрики, dashboards и alerts |

### Что мониторить в production

**Infrastructure:**

- CPU utilization.

- RAM.

- Disk IOPS / throughput / latency.

- Free disk space.

**PostgreSQL:**

- Active / idle connections.

- Transactions per second.

- Query execution time.

- Lock waits и deadlocks.

- Dead tuples.

- Autovacuum activity.

- WAL generation rate.

- Replication lag.

- Cache hit ratio.

- Temporary file usage.

### Диагностика активных запросов

SQL

```sql
SELECT
    pid,
    state,
    wait_event_type,
    wait_event,
    now() - query_start AS duration,
    query
FROM pg_stat_activity
WHERE state = 'active'
ORDER BY duration DESC;
```

Нужно помнить: длительность активного запроса может включать ожидание блокировки, а не только фактическое выполнение.

**Senior-нюанс:** высокий CPU не означает, что причина проблемы именно в CPU. Это может быть симптом неэффективных query plans, большого количества concurrent queries или избыточной нагрузки со стороны приложения.

Важны не только средние значения, но и P95/P99 latency, количество ожиданий и динамика метрик.

---

## 8. Long-Running Transactions

Долгие транзакции — одна из распространённых причин деградации PostgreSQL.

### Почему опасны

PostgreSQL использует MVCC: при обновлении строки создаётся новая версия, а старая сохраняется до тех пор, пока её можно безопасно удалить.

Долгая транзакция может удерживать старый snapshot или `xmin`, препятствующий очистке устаревших версий строк.

Последствия:

- Рост dead tuples.

- Table / index bloat.

- Увеличение объёма диска.

- Рост нагрузки на VACUUM.

- Длительное удержание блокировок.

- Замедление запросов.

- Проблемы с transaction ID wraparound при длительном удержании старых XID.

Не всякая долгая транзакция одинаково мешает VACUUM: важны состояние транзакции и удерживаемый горизонт видимости.

### Особенно опасно: idle in transaction

Приложение начало транзакцию, выполнило SQL и оставило соединение открытым без `COMMIT` или `ROLLBACK`.

SQL

```sql
SELECT
    pid,
    state,
    now() - xact_start AS transaction_age,
    query
FROM pg_stat_activity
WHERE xact_start IS NOT NULL
ORDER BY transaction_age DESC;
```

### Как бороться

- Делать транзакции максимально короткими.

- Не выполнять HTTP-запросы внутри транзакции без необходимости.

- Не держать транзакцию во время долгих вычислений.

- Использовать `idle_in_transaction_session_timeout`.

- Настраивать `statement_timeout` и `lock_timeout` в соответствии с workload.

- Разбивать большие batch operations на управляемые части, если это допускает бизнес-логика.

### Пример плохого кода

C#

```csharp
await using var tx =
    await db.Database.BeginTransactionAsync();

var order = await db.Orders.FindAsync(orderId);

// Внешний вызов может выполняться несколько секунд
var result = await paymentClient.ProcessAsync(order);

order.Status = "Paid";

await db.SaveChangesAsync();
await tx.CommitAsync();
```

Проблема: транзакция удерживается во время сетевого вызова. Кроме того, такая структура сама по себе не обеспечивает атомарность оплаты и записи в БД.

**Senior-нюанс:** чем дольше транзакция, тем выше вероятность contention, конфликтов и проблем с VACUUM. Границы транзакций должны определяться необходимой атомарностью, а не просто границами метода.

---

## 9. Connection Saturation

PostgreSQL использует process-per-connection architecture: клиентские подключения обслуживаются отдельными backend-процессами.

Большое количество подключений потребляет память и другие ресурсы.

### Типичный production-сценарий

Допустим:

- 10 экземпляров ASP.NET Core API.

- У каждого connection pool с максимумом 100 подключений.

- Все экземпляры используют один PostgreSQL.

Теоретически приложение может попытаться открыть до 1000 подключений, если каждый пул достигнет своего лимита.

При этом PostgreSQL может иметь `max_connections = 200`.

Результат — ошибки подключения или ожидание свободных соединений на стороне пулов.

### Connection pooling

Важно различать два уровня:

**Npgsql Connection Pooling**

- Работает внутри .NET-приложения.

- Переиспользует физические соединения.

- Уменьшает стоимость открытия новых соединений.

- Обычно включён по умолчанию.

**PgBouncer**

- Внешний connection pooler.

- Позволяет множеству клиентских соединений использовать меньше PostgreSQL backend connections.

- Полезен при большом количестве экземпляров приложения.

### PgBouncer pooling modes

| Режим | Механизм | Особенности |
| --- | --- | --- |
| Session | Соединение закреплено на сессию | Высокая совместимость |
| Transaction | Соединение закреплено на транзакцию | Эффективный pooling, ограничения session state |
| Statement | Соединение на SQL statement | Самый ограниченный режим |

**Transaction pooling** часто используют при высокой конкурентности.

Но нужно учитывать:

- Session-level `SET`.

- Temporary tables.

- Session advisory locks.

- Prepared statements и их поддержку конкретной версией PgBouncer.

- Другие session-level features.

### Правильная конфигурация .NET

C#

```csharp
var builder = new NpgsqlDataSourceBuilder(
    connectionString);

await using var dataSource = builder.Build();

await using var connection =
    await dataSource.OpenConnectionAsync();
```

В production `NpgsqlDataSource` обычно создаётся один раз на приложение и переиспользуется через DI. В примере показано только открытие соединения; создавать data source при каждом запросе не следует.

**Senior-нюансы:**

- Увеличение `max_connections` не всегда решает проблему.

- Часто полезнее ограничить concurrency и применять pooling.

- Важна не только численность соединений, но и время их удержания.

- Горизонтальное масштабирование ASP.NET Core может перегрузить PostgreSQL, если суммарные размеры пулов не контролируются.

---

## 10. Database Migration Strategies без Downtime

Zero-downtime migrations — изменение схемы и данных без остановки приложения.

Основной принцип: **старый и новый код должны оставаться совместимыми со схемой БД во время rolling deployment.**

### Expand → Migrate → Contract

Допустим, нужно переименовать колонку `full_name` в `display_name`.

Плохой вариант:

SQL

```sql
ALTER TABLE users
RENAME COLUMN full_name TO display_name;
```

Если старые экземпляры API продолжают использовать `full_name`, они начнут получать ошибки.

### Безопасная стратегия

**Шаг 1. Expand**

Добавить новую колонку, сохранив старую:

SQL

```sql
ALTER TABLE users
ADD COLUMN display_name text;
```

**Шаг 2. Deploy compatible application**

Обновить приложение, чтобы оно могло работать с обеими колонками.

На переходном этапе может потребоваться dual-write.

**Шаг 3. Data migration**

Перенести исторические данные небольшими batch-операциями.

SQL

```sql
UPDATE users
SET display_name = full_name
WHERE display_name IS NULL
  AND id BETWEEN 1 AND 10000;
```

Batch-подход уменьшает размер отдельных транзакций, но требует контроля нагрузки и корректной обработки конкурентных изменений.

**Шаг 4. Switch reads**

Переключить чтение на `display_name`, предварительно проверив консистентность данных.

**Шаг 5. Contract**

После полного обновления приложения:

SQL

```sql
ALTER TABLE users
DROP COLUMN full_name;
```

### Опасные операции

- Изменение типа колонки, требующее table rewrite.

- Создание обычного индекса на большой таблице.

- Массовый `UPDATE` миллионов записей одной транзакцией.

- Добавление ограничений, требующее длительной проверки данных.

- DDL, ожидающий блокировки на занятой таблице.

### Полезные инструменты PostgreSQL

**Создание индекса без длительного блокирования DML:**

SQL

```sql
CREATE INDEX CONCURRENTLY idx_users_email
ON users(email);
```

`CREATE INDEX CONCURRENTLY` допускает конкурентную запись, но выполняется дольше, имеет дополнительные ограничения и не может запускаться внутри обычного transaction block.

**Добавление ограничения с отложенной проверкой:**

SQL

```sql
ALTER TABLE orders
ADD CONSTRAINT amount_positive
CHECK (amount > 0) NOT VALID;

ALTER TABLE orders
VALIDATE CONSTRAINT amount_positive;
```

Так можно отделить добавление ограничения от полной проверки исторических строк. Операции всё равно требуют определённых блокировок, но обычно позволяют уменьшить влияние на production.

### EF Core migrations

Важные моменты:

- Не стоит автоматически выполнять все production migrations при старте каждого экземпляра приложения.

- Миграции лучше запускать как отдельный контролируемый deployment step.

- EF Core migration code необходимо проверять на потенциально блокирующие операции.

- Rollback приложения не равен rollback схемы.

- Предпочтительны backward-compatible изменения и forward-fix стратегия.

**Senior-нюанс:** zero-downtime migration — это прежде всего задача управления совместимостью приложения и БД, а не просто способ выполнить `ALTER TABLE` быстрее.

---

## Быстрая самопроверка перед интервью

10 Senior-level вопросов

---

---

---

---

---

---

---

---

---

Для Senior-интервью особенно важно уверенно объяснять три взаимосвязанных сценария: **failover без потери согласованности, деградацию PostgreSQL после масштабирования .NET API и миграцию схемы без downtime**. В них проверяются не только знания PostgreSQL, но и понимание эксплуатации распределённой системы.
