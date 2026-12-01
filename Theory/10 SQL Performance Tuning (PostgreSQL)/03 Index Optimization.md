# SQL Performance Tuning (PostgreSQL) — Index Optimization

Шпаргалка для технического собеседования Senior .NET Developer.

Главная идея: **индекс не ускоряет запрос автоматически. Он предоставляет PostgreSQL альтернативный способ доступа к данным, а Query Planner решает, выгодно ли его использовать.**

Оптимизация индексов — это баланс между скоростью чтения, стоимостью записи, потреблением памяти и дискового пространства.

## 1. Выбор индекса под Query Patterns

Индекс нужно проектировать под реальные запросы, а не просто создавать на каждом столбце, который встречается в `WHERE`.

Основные факторы:

- `WHERE` — по каким столбцам фильтруем.

- `JOIN` — по каким ключам соединяем таблицы.

- `ORDER BY` — требуется ли сортировка.

- `LIMIT` — можно ли быстро получить первые N записей.

- `SELECT` — можно ли выполнить запрос без чтения heap.

- Частота запросов и соотношение чтения/записи.

Пример:

SQL

```sql
SELECT id, amount
FROM orders
WHERE customer_id = 42
  AND status = 'paid'
ORDER BY created_at DESC
LIMIT 20;
```

Потенциально подходящий индекс:

SQL

```sql
CREATE INDEX idx_orders_customer_status_created
ON orders (customer_id, status, created_at DESC)
INCLUDE (amount);
```

Он позволяет искать по клиенту и статусу, получать записи в нужном порядке и потенциально использовать Index Only Scan.

**Senior-level нюанс:** оптимальность такого индекса зависит от реального распределения данных, частоты запросов, размеров таблицы и стоимости поддержки индекса. Проверять через `EXPLAIN (ANALYZE, BUFFERS)`.

## 2. Column Order в Composite Indexes

Порядок столбцов составного B-Tree индекса критичен.

SQL

```sql
CREATE INDEX idx_orders
ON orders (customer_id, status, created_at);
```

B-Tree упорядочен сначала по `customer_id`, затем по `status`, затем по `created_at`.

| Условие запроса | Эффективность |
| --- | --- |
| `customer_id = 10` | Хорошо |
| `customer_id = 10 AND status = 'paid'` | Хорошо |
| `customer_id = 10 AND status = 'paid' AND created_at > ...` | Хорошо |
| `status = 'paid'` | Обычно хуже |
| `created_at > ...` | Обычно хуже |

Основное правило для B-Tree: equality predicates на ведущих столбцах, затем range predicates. Дальнейшие столбцы могут быть полезны для фильтрации или сортировки, но не обязательно сокращают диапазон сканирования индекса.

SQL

```sql
WHERE customer_id = 10
  AND created_at > '2026-01-01'
```

Если `status` находится между ними, PostgreSQL не всегда сможет эффективно ограничить сканирование по `created_at`.

Нюансы:

- Для равенств `a = ? AND b = ?` порядок двух столбцов часто не принципиален именно для этого запроса.

- Selectivity сама по себе не означает, что самый селективный столбец обязательно должен стоять первым.

- Важно учитывать `ORDER BY`, prefix usage и дополнительные query patterns.

- PostgreSQL также может применять skip scan, поэтому правило leftmost prefix не абсолютно.

**На собеседовании:** не утверждать, что самый селективный столбец всегда должен идти первым. Это распространённое упрощение.

## 3. Index Selectivity

Selectivity показывает, насколько условие ограничивает множество строк.

Например, таблица содержит миллион записей:

- `id = 100` возвращает одну строку — высокая селективность.

- `status = 'active'` возвращает 900 000 строк — низкая селективность.

Высокая селективность часто делает Index Scan выгодным, поскольку требуется прочитать небольшое число строк.

Низкая селективность может привести к выбору Sequential Scan: последовательное чтение таблицы дешевле большого количества случайных обращений к heap.

SQL

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM users
WHERE status = 'active';
```

PostgreSQL оценивает селективность по статистике, которую поддерживает `ANALYZE`: most common values, histograms, null fraction, distinct values.

**Senior-level нюанс:** селективность зависит не только от столбца, но и от конкретного значения. При skewed distribution два запроса по одному столбцу могут получить разные планы.

## 4. Partial Indexes

Partial Index содержит только строки, удовлетворяющие предикату.

SQL

```sql
CREATE INDEX idx_active_orders
ON orders (customer_id, created_at DESC)
WHERE status = 'active';
```

Подходит для:

SQL

```sql
SELECT *
FROM orders
WHERE customer_id = 42
  AND status = 'active'
ORDER BY created_at DESC;
```

Преимущества:

- Меньший размер индекса.

- Меньше затрат на поддержку по сравнению с полным индексом, если индексируемая часть таблицы небольшая.

- Выгоден для frequently queried subsets.

Применения: активные заказы, необработанные задачи, записи без soft delete.

SQL

```sql
CREATE INDEX idx_users_active_email
ON users (email)
WHERE deleted_at IS NULL;
```

Ограничение: PostgreSQL должен на этапе планирования распознать, что `WHERE` запроса подразумевает предикат индекса. Параметризованные условия могут этому мешать.

Например, `WHERE status = $1` не гарантирует использование partial index с `WHERE status = 'active'`.

**Senior-level нюанс:** partial indexes эффективны для небольших, устойчиво определяемых подмножеств, но не заменяют универсальную стратегию индексирования.

## 5. Covering Indexes / INCLUDE

Covering Index содержит дополнительные столбцы, необходимые запросу.

SQL

```sql
CREATE INDEX idx_orders_customer
ON orders (customer_id)
INCLUDE (amount, status);
```

Разница:

- `customer_id` — key column, участвует в поиске.

- `amount`, `status` — included columns, хранятся в индексе, но не являются поисковыми ключами.

Пример:

SQL

```sql
SELECT amount, status
FROM orders
WHERE customer_id = 42;
```

Все необходимые столбцы есть в индексе, поэтому возможен Index Only Scan.

Однако:

- `INCLUDE` увеличивает размер индекса.

- Увеличиваются расходы на хранение и обслуживание.

- Included columns не помогают ограничивать поиск.

- Для B-Tree кортежи с included columns не используют deduplication.

- Index Only Scan всё равно зависит от visibility map.

**Senior-level нюанс:** covering index не гарантирует отсутствие heap reads.

## 6. Expression Indexes

Индекс можно создать не только на столбец, но и на выражение.

SQL

```sql
CREATE INDEX idx_users_lower_email
ON users (lower(email));
```

Для запроса:

SQL

```sql
SELECT *
FROM users
WHERE lower(email) = 'admin@example.com';
```

Обычный индекс по `email` не обеспечивает такой же прямой поиск по результату `lower(email)`.

Другой пример:

SQL

```sql
CREATE INDEX idx_orders_created_date
ON orders ((created_at::date));
```

Но выражение должно быть допустимо для индекса (в частности, immutable). Для `timestamptz::date` преобразование зависит от часового пояса сессии, поэтому напрямую такой индекс создать нельзя.

Trade-offs:

- Вычисление выражения при INSERT/UPDATE.

- Дополнительное пространство.

- Требования к совпадению выражения в запросе с индексируемым выражением.

**Senior-level нюанс:** иногда лучше переписать запрос, чем создавать expression index.

Например, для timestamp-диапазона:

SQL

```sql
WHERE created_at >= '2026-01-01'
  AND created_at <  '2026-01-02'
```

Обычный B-Tree по `created_at` часто предпочтительнее индекса по извлечённой дате.

## 7. Index Only Scan и Visibility Map

Обычный `Index Scan`:

1. Находит запись в индексе.

2. Получает ссылку на heap tuple.

3. Читает heap для получения данных и проверки MVCC visibility.

`Index Only Scan` потенциально позволяет избежать обращения к heap.

Но PostgreSQL использует MVCC, а индекс сам по себе не содержит полной информации о видимости строк.

Для этого существует **Visibility Map** — структура, которая хранит информацию о страницах heap.

- `all-visible = true` — все tuples страницы видимы всем транзакциям; можно не читать heap для проверки видимости.

- `all-visible = false` — требуется проверка в heap.

- `VACUUM` может устанавливать all-visible bits.

- Изменения строк сбрасывают соответствующий all-visible bit.

Пример диагностики:

SQL

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT customer_id, amount
FROM orders
WHERE customer_id = 42;
```

В плане:

Обычный текст`Index Only Scan using idx_orders_customer
  Index Cond: (customer_id = 42)
  Heap Fetches: 0`

`Heap Fetches: 0` означает, что при этом выполнении не потребовались обращения к heap для проверки видимости.

Если `Heap Fetches` высокий, выигрыш от Index Only Scan может оказаться небольшим. ![](https://www.google.com/s2/favicons?domain=https://www.postgresql.org&sz=32)PostgreSQL+1

**Senior-level нюанс:** Index Only Scan особенно полезен для редко изменяемых данных. На активно обновляемой таблице он может быть значительно менее эффективен.

## 8. Over-indexing

Over-indexing — создание избыточного количества индексов.

Например:

SQL

```sql
CREATE INDEX idx_a ON orders (customer_id);

CREATE INDEX idx_b ON orders (customer_id, status);

CREATE INDEX idx_c
ON orders (customer_id, status, created_at);
```

Первый и второй индексы потенциально могут быть избыточными, поскольку третий поддерживает поиск по ведущим столбцам.

Однако удалять их автоматически нельзя: узкие индексы меньше, могут лучше помещаться в cache и быть дешевле для некоторых запросов.

Проблемы избыточного индексирования:

- Более медленные `INSERT`, `UPDATE`, `DELETE`.

- Больше WAL.

- Увеличение объёма хранения.

- Рост I/O и расходов на VACUUM.

- Увеличение времени построения и обслуживания индексов.

- Возможное ухудшение HOT-update eligibility.

**Senior-level нюанс:** индекс нужно оценивать не изолированно, а по суммарному влиянию на workload.

## 9. Write Amplification

Write Amplification — ситуация, когда одно логическое изменение данных вызывает множество физических операций.

SQL

```sql
UPDATE orders
SET status = 'completed'
WHERE id = 100;
```

Если `status` участвует в нескольких индексах, PostgreSQL должен поддерживать соответствующие index entries.

В PostgreSQL `UPDATE` создаёт новую версию heap tuple.

Есть два важных случая:

- **HOT Update** — возможно обновление без новых записей в индексах, когда соблюдены условия, в частности не меняются столбцы, участвующие в соответствующих индексах, и на странице хватает места.

- **Non-HOT Update** — требуется создание новых index entries, что увеличивает write amplification.

Избыточные индексы особенно вредны для write-heavy таблиц.

Что измерять:

- TPS и latency записей.

- WAL generation rate.

- HOT update ratio.

- Индексный и табличный bloat.

- I/O utilization.

Пример:

SQL

```sql
SELECT
    relname,
    n_tup_upd,
    n_tup_hot_upd
FROM pg_stat_user_tables;
```

**Senior-level нюанс:** добавление индекса на часто изменяемый столбец способно существенно снизить throughput записи даже тогда, когда сам индекс маленький.

## 10. Missing / Unused Indexes

### Missing Indexes

PostgreSQL не предоставляет универсальную систему автоматических рекомендаций индексов.

Признаки возможного отсутствия индекса:

- Частые Seq Scan на больших таблицах с избирательными предикатами.

- Большое количество `Rows Removed by Filter`.

- Медленные JOIN.

- Дорогие Sort.

- Высокие `shared_blks_read` для повторяющихся запросов.

Источники диагностики:

SQL

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM orders
WHERE customer_id = 42;
```

И `pg_stat_statements` для определения наиболее затратных запросов.

Важно: Seq Scan сам по себе не является проблемой. Иногда это оптимальный план.

### Unused Indexes

SQL

```sql
SELECT
    schemaname,
    relname,
    indexrelname,
    idx_scan,
    pg_size_pretty(
        pg_relation_size(indexrelid)
    ) AS index_size
FROM pg_stat_user_indexes
ORDER BY idx_scan ASC;
```

`idx_scan = 0` означает, что с момента сброса статистики не зарегистрировано сканирований этого индекса.

Это не значит, что индекс можно безопасно удалить.

Он может:

- Обеспечивать `UNIQUE` или `PRIMARY KEY`.

- Использоваться редкими критическими запросами.

- Быть нужен для периодических операций.

- Быть задействован в другом сезонном workload.

**Senior-level нюанс:** прежде чем удалять индекс, нужно учитывать полный бизнес-цикл использования системы и ограничения целостности данных.

---

## Что особенно важно на Senior-собеседовании

| Вопрос интервьюера | Ключевой тезис |
| --- | --- |
| Почему PostgreSQL не использует индекс? | Planner оценивает стоимость, селективность, статистику, I/O и число возвращаемых строк. |
| Как выбирать порядок столбцов? | Equality, range, sorting, prefix usage и реальные query patterns. |
| Почему covering index не ускорил запрос? | Возможны heap fetches из-за visibility map, рост размера индекса или выбор другого плана. |
| Почему INSERT стал медленнее? | Дополнительное обслуживание индексов, WAL и write amplification. |
| Почему после UPDATE производительность ухудшилась? | HOT может перестать работать, растёт количество index entries и bloat. |
| Почему индекс по `status` бесполезен? | Если условие возвращает большую долю таблицы, Seq Scan может быть дешевле. |
| Можно ли удалить индекс с `idx_scan = 0`? | Нельзя без анализа периода статистики, ограничений и редких запросов. |
| Когда использовать partial index? | Когда запросы регулярно обращаются к небольшому подмножеству таблицы с предсказуемым предикатом. |

## Практический сценарий

Есть таблица `orders` на 50 млн строк. Частый запрос:

SQL

```sql
SELECT id, total, created_at
FROM orders
WHERE tenant_id = 100
  AND status = 'pending'
ORDER BY created_at DESC
LIMIT 50;
```

Вариант индекса:

SQL

```sql
CREATE INDEX CONCURRENTLY idx_orders_pending
ON orders (tenant_id, created_at DESC)
INCLUDE (id, total)
WHERE status = 'pending';
```

Почему именно так:

1. `tenant_id` — equality predicate, сужает поиск.

2. `created_at DESC` — обеспечивает нужный порядок для `ORDER BY`.

3. `LIMIT 50` — позволяет остановиться после получения первых 50 подходящих записей.

4. `WHERE status = 'pending'` — уменьшает индекс, если pending-заказов относительно мало.

5. `INCLUDE` — даёт возможность Index Only Scan, если visibility map позволяет избежать heap reads.

6. `CONCURRENTLY` — позволяет строить индекс без обычной блокировки параллельных INSERT/UPDATE/DELETE, хотя операция имеет свои ограничения и накладные расходы.

Проверка:

SQL

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, total, created_at
FROM orders
WHERE tenant_id = 100
  AND status = 'pending'
ORDER BY created_at DESC
LIMIT 50;
```

Сравнивать нужно фактическое время, buffer hits/reads, количество прочитанных строк, heap fetches, а также изменения производительности записи.

**Главное для Senior:** уметь объяснить не только почему индекс ускоряет SELECT, но и какой ценой это достигается, как подтвердить эффект измерениями и при каких изменениях workload решение перестанет быть оптимальным.
