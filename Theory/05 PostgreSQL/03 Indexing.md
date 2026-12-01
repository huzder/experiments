# PostgreSQL — Indexing: подготовка к Senior .NET Interview

Разберём все 11 тем. Для каждой — принцип работы, особенности PostgreSQL, ограничения и нюансы, о которых часто спрашивают на Senior-собеседованиях.

## 1. B-Tree Index

**B-Tree — основной и наиболее универсальный тип индекса PostgreSQL.** Используется по умолчанию при `CREATE INDEX`.

Основные тезисы:

- PostgreSQL использует реализацию B+Tree: данные индексных записей находятся на leaf pages, внутренние страницы служат для навигации.

- Дерево сбалансировано: путь от корня до листьев примерно одинаковой длины.

- Поддерживает `=`, `<`, `>`, `<=`, `>=`, `BETWEEN`, `IN`, а также определённые операции поиска по префиксу.

- Может использоваться для `ORDER BY`, `MIN`, `MAX`.

- Поиск имеет сложность порядка `O(log N)`, но реальная стоимость зависит от чтения страниц индекса и таблицы.

- Поддерживает уникальные индексы (`UNIQUE`).

SQL

```sql
CREATE INDEX idx_users_email ON users(email);

SELECT *
FROM users
WHERE email = 'test@example.com';
```

**Senior-level нюансы:**

- Index Scan не обязательно быстрее Sequential Scan. При низкой селективности и большом количестве случайных обращений к heap последовательное чтение может быть дешевле.

- B-Tree может использоваться для сортировки без отдельного `Sort`.

- PostgreSQL поддерживает B-Tree deduplication для уменьшения хранения дублирующихся ключей при соблюдении определённых условий.

- Index page splits при вставках и обновлениях могут увеличивать fragmentation и стоимость обслуживания.

- На индексах влияют collation и operator class.

**Типичный вопрос:** Почему PostgreSQL не использует индекс для `WHERE status = 'active'`?

Потому что, если 95% записей имеют `status = 'active'`, Sequential Scan может оказаться дешевле чтения большого количества записей через индекс.

---

## 2. Hash Indexes

Hash index хранит хешированные значения ключей и предназначен для equality lookups.

SQL

```sql
CREATE INDEX idx_users_email_hash
ON users USING HASH(email);
```

Основные тезисы:

- Поддерживает только сравнение `=`.

- Не поддерживает range queries и сортировку.

- Не поддерживает `UNIQUE`.

- Хранит хеш ключа, а не исходное значение.

- Возможны hash collisions, поэтому PostgreSQL выполняет дополнительную проверку соответствия по heap.

- В современных PostgreSQL hash indexes поддерживают WAL и crash recovery.

**Когда использовать:**

Для специфических equality-only workloads, когда измерения показывают преимущество перед B-Tree.

На практике **B-Tree обычно предпочтительнее**, поскольку поддерживает больше операций и часто обеспечивает сопоставимую производительность.

**Типичный вопрос:** Почему Hash Index не заменяет B-Tree для поиска по `email`?

Hash Index поддерживает только equality, не обеспечивает уникальность и не помогает с сортировкой или диапазонами.

---

## 3. GIN / GiST / BRIN

Это специализированные типы индексов под разные структуры данных и способы поиска.

### GIN — Generalized Inverted Index

Инвертированный индекс. Сопоставляет элементу набор строк, в которых он встречается.

Типичные сценарии:

- `JSONB`.

- Массивы.

- Full-text search.

- Поиск по отдельным токенам.

SQL

```sql
CREATE INDEX idx_docs_metadata
ON documents USING GIN(metadata);

SELECT *
FROM documents
WHERE metadata @> '{"type":"invoice"}';
```

Нюансы:

- Хорош для containment и membership queries.

- Может быть существенно больше B-Tree.

- Вставки и обновления могут быть дорогими.

- `fastupdate` позволяет накапливать изменения в pending list, однако её очистка способна создавать всплески latency.

- Выбор operator class критичен: например, `jsonb_ops` vs `jsonb_path_ops`.

### GiST — Generalized Search Tree

Расширяемая индексная структура для сложных типов данных и отношений.

Применяется для:

- Геометрических и пространственных данных.

- Range types.

- Overlap, containment и proximity queries.

- Nearest-neighbor search при наличии соответствующего operator class.

SQL

```sql
CREATE INDEX idx_bookings_period
ON bookings USING GIST(period);

SELECT *
FROM bookings
WHERE period && tstzrange(
    '2026-10-01',
    '2026-10-03'
);
```

GiST часто применяется также для exclusion constraints, например для запрета пересекающихся бронирований.

### BRIN — Block Range Index

Хранит компактную сводную информацию о диапазонах физических блоков таблицы.

SQL

```sql
CREATE INDEX idx_logs_created
ON logs USING BRIN(created_at);
```

Особенности:

- Очень маленький размер индекса.

- Хорош для огромных таблиц, где значения коррелируют с физическим расположением.

- Типичный сценарий — append-only таблица логов с возрастающим `created_at`.

- BRIN обычно возвращает кандидатов на уровне диапазонов блоков, которые затем перепроверяются.

- Если данные случайно распределены по таблице, эффективность резко снижается.

| Тип | Основное назначение | Ограничения |
| --- | --- | --- |
| B-Tree | Equality, range, sorting | Не оптимален для многих сложных типов поиска |
| Hash | Equality | Только `=` |
| GIN | JSONB, arrays, full-text | Дороже изменения |
| GiST | Geometry, ranges, proximity | Зависит от operator class |
| BRIN | Огромные коррелированные таблицы | Неточный отбор, зависит от физического порядка |

---

## 4. Composite Indexes

Composite index содержит несколько колонок.

SQL

```sql
CREATE INDEX idx_orders_customer_status_date
ON orders(customer_id, status, created_at);
```

**Порядок колонок критически важен.**

Для B-Tree максимально эффективен поиск по ведущим колонкам.

SQL

```sql
-- Хорошо подходит
WHERE customer_id = 10;

-- Хорошо подходит
WHERE customer_id = 10 AND status = 'paid';

-- Хорошо подходит
WHERE customer_id = 10
  AND status = 'paid'
  AND created_at >= '2026-01-01';

-- Обычно значительно менее эффективно
WHERE created_at >= '2026-01-01';
```

Важно понимать:

- Equality predicates обычно стоит располагать перед range predicates.

- Учитываются также `ORDER BY`, селективность и частота запросов.

- В B-Tree равенство по ведущим колонкам и первое условие диапазона ограничивают сканируемый участок наиболее эффективно.

- Условия по остальным колонкам могут проверяться внутри индекса, даже когда не сокращают диапазон сканирования.

- PostgreSQL умеет использовать skip scan при подходящих условиях, поэтому правило leftmost prefix не является абсолютным запретом.

**Типичный вопрос:** Что лучше — `(user_id, created_at)` или `(created_at, user_id)`?

Зависит от query patterns:

SQL

```sql
WHERE user_id = 10
ORDER BY created_at DESC
LIMIT 20;
```

Для этого запроса обычно лучше `(user_id, created_at DESC)`.

---

## 5. Partial Indexes

Partial Index индексирует только строки, удовлетворяющие условию.

SQL

```sql
CREATE INDEX idx_orders_pending
ON orders(created_at)
WHERE status = 'pending';
```

Преимущества:

- Уменьшение размера индекса.

- Снижение стоимости обслуживания индекса для строк, не входящих в него.

- Улучшение производительности частых запросов по небольшому подмножеству данных.

SQL

```sql
SELECT *
FROM orders
WHERE status = 'pending'
ORDER BY created_at;
```

**Ключевой нюанс:** PostgreSQL должен доказать, что условие запроса подразумевает предикат partial index.

Например, параметризованный запрос:

SQL

```sql
WHERE status = $1
```

может не использовать partial index в generic plan, поскольку `$1` не обязательно равен `'pending'`.

Другой практический сценарий:

SQL

```sql
CREATE UNIQUE INDEX idx_users_email_active
ON users(email)
WHERE deleted_at IS NULL;
```

Это позволяет гарантировать уникальность email только среди неудалённых пользователей.

---

## 6. Expression Indexes

Индекс строится не по колонке напрямую, а по результату выражения.

SQL

```sql
CREATE INDEX idx_users_lower_email
ON users(LOWER(email));
```

Позволяет эффективно выполнять:

SQL

```sql
SELECT *
FROM users
WHERE LOWER(email) = LOWER('Test@Example.com');
```

Основные тезисы:

- Обычный индекс по `email` не обязательно поможет запросу `LOWER(email)`.

- Expression index хранит вычисленный индексный ключ.

- При изменениях соответствующих данных PostgreSQL должен пересчитывать выражение.

- Функции, используемые в index expressions, должны отвечать требованиям PostgreSQL по неизменяемости (`IMMUTABLE`).

- Выражение запроса должно соответствовать индексируемому выражению с точки зрения planner.

Примеры:

SQL

```sql
CREATE INDEX idx_users_email_domain
ON users ((split_part(email, '@', 2)));
```

**Senior-level нюанс:** Expression index ускоряет чтение за счёт дополнительной стоимости записи и хранения. Иногда правильнее изменить схему, добавить generated column или использовать подходящий тип данных.

---

## 7. Covering Indexes / INCLUDE

Covering index позволяет включить дополнительные колонки, которые нужны для результата запроса, но не должны участвовать в поисковом ключе.

SQL

```sql
CREATE INDEX idx_orders_customer
ON orders(customer_id)
INCLUDE (status, total);
```

Запрос:

SQL

```sql
SELECT status, total
FROM orders
WHERE customer_id = 10;
```

Потенциально может выполняться через Index Only Scan.

Различие:

- `customer_id` — key column.

- `status`, `total` — non-key payload columns.

INCLUDE-колонки:

- Не участвуют в определении диапазона поиска по индексу.

- Не используются для порядка сортировки.

- Не входят в проверку уникальности уникального индекса.

- Увеличивают размер индекса и стоимость его обслуживания.

**Важно:** Covering Index не гарантирует Index Only Scan. Необходимо также учитывать MVCC и visibility map.

---

## 8. Index Selectivity

**Selectivity — характеристика того, насколько эффективно условие отбирает небольшую долю строк.**

Например, таблица содержит 10 миллионов записей.

Доля строк, удовлетворяющих условию

email = X

~0%

status = active

95%

Иллюстративный пример. Поиск одного email гораздо избирательнее, чем поиск распространённого статуса.

Основные тезисы:

- Высокая избирательность условия обычно делает индексный доступ более привлекательным.

- Низкая избирательность часто делает Sequential Scan выгоднее.

- Количество различных значений (`n_distinct`) — один из факторов оценки.

- Planner учитывает не только селективность, но также размер таблицы, стоимость I/O, корреляцию данных и статистику распределения.

- Селективность отдельного столбца не определяет автоматически правильный порядок колонок составного индекса.

Статистика:

SQL

```sql
SELECT
    attname,
    n_distinct,
    correlation,
    most_common_vals
FROM pg_stats
WHERE tablename = 'orders';
```

**Senior-level нюанс:** Даже условие с низкой селективностью может эффективно использовать индекс, если запросу нужен `LIMIT 10` и индекс обеспечивает нужную сортировку.

---

## 9. Index-Only Scans

Обычный Index Scan:

**B-Tree Index**

Поиск ключа и TID строки

**Heap**

Чтение строки и проверка MVCC visibility

Index Only Scan позволяет избежать чтения heap, когда все необходимые данные есть в индексе и страница таблицы помечена как all-visible.

Основные условия:

1. Индекс поддерживает Index Only Scan.

2. Все необходимые для запроса данные доступны в индексе.

3. Visibility map позволяет избежать heap fetches для соответствующих страниц.

SQL

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT customer_id, status
FROM orders
WHERE customer_id = 42;
```

Пример характерной части плана:

Обычный текст`Index Only Scan using idx_orders_customer
  Index Cond: (customer_id = 42)
  Heap Fetches: 0`

Особенности:

- `Heap Fetches: 0` означает отсутствие обращений к heap для проверки видимости в этом узле.

- При большом количестве UPDATE visibility map может часто терять all-visible bits.

- VACUUM помогает восстанавливать all-visible marking, когда это возможно.

- На активно изменяемых таблицах Index Only Scan может иметь существенно больше heap fetches.

- GIN не поддерживает Index Only Scan в обычном понимании, поскольку хранит элементы индексируемых значений, а не полные значения. ![](https://www.google.com/s2/favicons?domain=https://www.postgresql.org&sz=32)PostgreSQL+1

**Типичный вопрос:** Почему Index Only Scan показывает `Heap Fetches: 50000`?

Потому что значительная часть страниц heap не помечена как all-visible. PostgreSQL вынужден проверять видимость строк непосредственно в таблице.

---

## 10. Index Maintenance Overhead

Индексы ускоряют чтение, но делают изменение данных дороже.

### INSERT

При вставке PostgreSQL должен добавить соответствующие записи в индексы таблицы.

Чем больше индексов, тем больше:

- Работы CPU.

- Записей в WAL.

- Изменённых страниц индексов.

- Давления на buffer cache.

### UPDATE

Зависит от изменяемых колонок и возможности HOT update.

**HOT — Heap-Only Tuple update.**

PostgreSQL может избежать создания новых индексных записей, если соблюдены необходимые условия, включая отсутствие изменений колонок, от которых зависят обычные индексы, и наличие места на heap-странице.

SQL

```sql
UPDATE users
SET last_seen_at = NOW()
WHERE id = 42;
```

Если `last_seen_at` не индексирован, HOT update потенциально возможен.

Но если добавить:

SQL

```sql
CREATE INDEX idx_users_last_seen
ON users(last_seen_at);
```

Изменение `last_seen_at` будет препятствовать HOT update.

Важно: наличие колонки в `INCLUDE`, expression index или partial-index predicate также может влиять на возможность HOT.

### DELETE

Удаление строки не означает немедленное физическое удаление всех её индексных записей. Очистка происходит в рамках механизмов MVCC, VACUUM и обслуживания индексов.

**Senior-level вопрос:** Почему после добавления индекса SELECT ускорился, но общий throughput системы упал?

Потому что дополнительные затраты на INSERT/UPDATE/DELETE, WAL и обслуживание индексов могут превышать выигрыш в чтении.

---

## 11. Index Bloat

Index Bloat — избыточный объём индекса, который не приносит пропорциональной пользы.

Причины:

- Частые UPDATE и DELETE.

- Накопление устаревших индексных записей.

- Page splits.

- Неполное повторное использование свободного пространства.

- Длительные транзакции, мешающие очистке устаревших версий.

Последствия:

- Увеличение индекса.

- Дополнительные чтения страниц.

- Большее использование shared buffers.

- Повышение I/O.

- Потенциальная деградация производительности.

Проверить размеры индексов:

SQL

```sql
SELECT
    indexrelname,
    pg_size_pretty(pg_relation_size(indexrelid)) AS size,
    idx_scan
FROM pg_stat_user_indexes
WHERE relname = 'orders'
ORDER BY pg_relation_size(indexrelid) DESC;
```

`idx_scan` показывает количество начатых индексных сканирований, но не является исчерпывающим показателем полезности индекса.

Способы решения:

- Настроить autovacuum.

- Использовать `REINDEX CONCURRENTLY` для перестроения индекса с минимизацией блокирования обычных операций.

- Удалить действительно ненужные индексы.

- Рассмотреть `fillfactor` для подходящих write-heavy сценариев.

- Использовать `pgstattuple` для дополнительной диагностики физического состояния.

SQL

```sql
REINDEX INDEX CONCURRENTLY idx_orders_customer;
```

**Важный нюанс:** Обычный VACUUM очищает и позволяет повторно использовать пространство, но не обязательно сокращает физический размер файла индекса. REINDEX перестраивает его.

---

## Что особенно важно запомнить для Senior-интервью

| Вопрос | Ключевой ответ |
| --- | --- |
| Почему PostgreSQL игнорирует индекс? | Cost-based planner считает альтернативный план дешевле |
| Когда B-Tree лучше Hash? | Почти всегда как универсальный вариант, особенно для диапазонов и сортировки |
| GIN vs GiST? | GIN — инвертированный поиск элементов; GiST — расширяемые поисковые структуры |
| Когда BRIN эффективен? | Большие таблицы с высокой корреляцией значений и физического порядка |
| Почему порядок колонок composite index важен? | Определяет эффективность ограничения диапазона поиска |
| Когда нужен Partial Index? | Частые запросы по ограниченному подмножеству строк |
| Зачем Expression Index? | Для индексирования результатов выражений и функций |
| INCLUDE vs key columns? | INCLUDE хранит дополнительные данные, но не участвует в поисковом ключе |
| Почему Index Only Scan обращается к heap? | MVCC visibility и отсутствие all-visible bit |
| Как индексы влияют на UPDATE? | Дополнительное обслуживание и возможная потеря HOT optimization |
| Чем опасен Index Bloat? | Лишние страницы, I/O и потребление cache |

## Практический Senior-кейс

Есть таблица `orders` на 50 миллионов строк:

SQL

```sql
CREATE TABLE orders (
    id bigint PRIMARY KEY,
    customer_id bigint NOT NULL,
    status text NOT NULL,
    total numeric(12,2) NOT NULL,
    created_at timestamptz NOT NULL
);
```

Частый запрос:

SQL

```sql
SELECT id, total, created_at
FROM orders
WHERE customer_id = 100
  AND status = 'paid'
ORDER BY created_at DESC
LIMIT 20;
```

Возможное решение:

SQL

```sql
CREATE INDEX CONCURRENTLY idx_orders_paid_customer_date
ON orders(customer_id, created_at DESC)
INCLUDE (id, total)
WHERE status = 'paid';
```

Почему:

- `Partial Index` хранит только оплаченные заказы.

- `customer_id` позволяет быстро найти заказы клиента.

- `created_at DESC` обеспечивает нужный порядок.

- `LIMIT 20` позволяет остановиться после получения нужного количества строк.

- `INCLUDE` делает потенциально возможным Index Only Scan.

Но перед внедрением нужно проверить распределение данных, частоту изменения `status`, размер индекса, планы запросов и выигрыш относительно обычного composite index.

Именно способность **объяснить выбор индекса, его ограничения и доказать эффективность через `EXPLAIN (ANALYZE, BUFFERS)`** отличает уверенный Senior-level ответ от простого перечисления типов индексов.

Официальная документация: [PostgreSQL — Indexes](https://www.postgresql.org/docs/current/indexes.html?utm_source=chatgpt.com).
