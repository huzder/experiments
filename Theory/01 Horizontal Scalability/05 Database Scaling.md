# Horizontal Scalability — Database Scaling

Основные тезисы по всем 11 темам для технического интервью Senior Fullstack .NET Developer. Акцент на механизмах работы, ограничениях, trade-offs и типичных production-проблемах.

## 1. Read Replicas

Read Replicas — дополнительные экземпляры БД, которые получают изменения с primary и обслуживают запросы чтения.

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%20145%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%22110%22%20y%3D%228%22%20width%3D%22120%22%20height%3D%2239%22%20rx%3D%228%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.13%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%2224%22%20font-size%3D%2212%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-weight%3D%22600%22%3EPrimary%20DB%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%2238%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EReads%20%2B%20Writes%3C%2Ftext%3E%3Cpath%20d%3D%22M170%2047%20V65%20H56%20V88%22%20stroke%3D%22%2364748b%22%20fill%3D%22none%22%20stroke-width%3D%221.5%22%2F%3E%3Cpath%20d%3D%22M52%2083%20L56%2089%20L60%2083%22%20stroke%3D%22%2364748b%22%20fill%3D%22none%22%20stroke-width%3D%221.5%22%2F%3E%3Crect%20x%3D%2210%22%20y%3D%2291%22%20width%3D%2292%22%20height%3D%2237%22%20rx%3D%227%22%20fill%3D%22%230d9488%22%20fill-opacity%3D%22.11%22%20stroke%3D%22%230d9488%22%2F%3E%3Ctext%20x%3D%2256%22%20y%3D%22106%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-weight%3D%22600%22%3EReplica%3C%2Ftext%3E%3Ctext%20x%3D%2256%22%20y%3D%22119%22%20font-size%3D%229%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ERead%20only%3C%2Ftext%3E%3Cpath%20d%3D%22M170%2047%20V65%20H170%20V88%22%20stroke%3D%22%2364748b%22%20fill%3D%22none%22%20stroke-width%3D%221.5%22%2F%3E%3Cpath%20d%3D%22M166%2083%20L170%2089%20L174%2083%22%20stroke%3D%22%2364748b%22%20fill%3D%22none%22%20stroke-width%3D%221.5%22%2F%3E%3Crect%20x%3D%22124%22%20y%3D%2291%22%20width%3D%2292%22%20height%3D%2237%22%20rx%3D%227%22%20fill%3D%22%230d9488%22%20fill-opacity%3D%22.11%22%20stroke%3D%22%230d9488%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22106%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-weight%3D%22600%22%3EReplica%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%22119%22%20font-size%3D%229%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ERead%20only%3C%2Ftext%3E%3Cpath%20d%3D%22M170%2047%20V65%20H284%20V88%22%20stroke%3D%22%2364748b%22%20fill%3D%22none%22%20stroke-width%3D%221.5%22%2F%3E%3Cpath%20d%3D%22M280%2083%20L284%2089%20L288%2083%22%20stroke%3D%22%2364748b%22%20fill%3D%22none%22%20stroke-width%3D%221.5%22%2F%3E%3Crect%20x%3D%22238%22%20y%3D%2291%22%20width%3D%2292%22%20height%3D%2237%22%20rx%3D%227%22%20fill%3D%22%230d9488%22%20fill-opacity%3D%22.11%22%20stroke%3D%22%230d9488%22%2F%3E%3Ctext%20x%3D%22284%22%20y%3D%22106%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20font-weight%3D%22600%22%3EReplica%3C%2Ftext%3E%3Ctext%20x%3D%22284%22%20y%3D%22119%22%20font-size%3D%229%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3ERead%20only%3C%2Ftext%3E%3C%2Fsvg%3E)

- Primary принимает изменения; реплики воспроизводят их через механизм репликации.

- В PostgreSQL физическая streaming replication обычно основана на передаче и воспроизведении WAL.

- Реплики увеличивают общую пропускную способность чтения, но **не масштабируют запись в primary**.

- Репликация может быть asynchronous или synchronous. Синхронная репликация влияет на задержку commit и не обязательно гарантирует немедленную видимость данных для запросов на standby.

- Реплики могут использоваться для аналитических запросов, отчетности и отказоустойчивости.

**Senior-level нюанс:** добавление реплик не всегда улучшает производительность. Они создают дополнительную нагрузку на primary, сеть, WAL и инфраструктуру. Особенно важно различать реплики для чтения и механизмы failover.

## 2. Read/Write Splitting

Разделение запросов чтения и записи между primary и replicas.

- `INSERT`, `UPDATE`, `DELETE` направляются на primary.

- Подходящие `SELECT` направляются на replicas.

- Routing может выполняться на уровне приложения, ORM, proxy или инфраструктуры.

- Не все `SELECT` безопасно отправлять на реплику: запрос может требовать актуальных данных или участвовать в транзакции.

- В .NET часто используются отдельные `DbContext` или настроенные источники соединений для чтения и записи.

Главная проблема — **Read-Your-Writes Consistency**.

Обычный текст`1. POST /orders
   -> Primary: INSERT order

2. GET /orders/123
   -> Replica: SELECT order

3. Replica ещё не получила изменение
   -> 404 Not Found`

Возможные решения: выполнять критичные чтения через primary, использовать sticky routing на ограниченный период либо отслеживать позицию репликации и ждать ее применения.

**Senior-level нюанс:** нельзя автоматически отправлять все `SELECT` на реплики. Решение определяется consistency requirements конкретной бизнес-операции.

## 3. Replication Lag

Replication lag — отставание реплики от primary.

Причины:

- Задержки сети.

- Высокая интенсивность записи.

- Медленное применение WAL.

- Длительные запросы на реплике и конфликты с recovery.

- Недостаточные CPU, RAM или disk I/O.

Последствия:

- Stale reads — чтение устаревших данных.

- Нарушение Read-Your-Writes.

- Некорректное поведение UI после успешного сохранения.

- Увеличение RPO при асинхронной репликации и аварии primary.

В PostgreSQL полезны `pg_stat_replication`, LSN-позиции, `pg_wal_lsn_diff()`, а на standby — `pg_last_wal_replay_lsn()`.

**Senior-level нюанс:** replication lag нельзя считать просто фиксированной задержкой в миллисекундах. Нужно отличать задержку передачи, записи WAL и его применения. Временные метрики не всегда точно отражают актуальное отставание.

## 4. Sharding

Sharding — горизонтальное разделение набора данных между независимыми узлами БД.

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%20152%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%22103%22%20y%3D%225%22%20width%3D%22134%22%20height%3D%2234%22%20rx%3D%227%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.13%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%2226%22%20fill%3D%22currentColor%22%20font-size%3D%2212%22%20text-anchor%3D%22middle%22%20font-weight%3D%22600%22%3EShard%20Router%3C%2Ftext%3E%3Cpath%20d%3D%22M170%2039%20V56%20H56%20V76%22%20stroke%3D%22%2364748b%22%20stroke-width%3D%221.5%22%20fill%3D%22none%22%2F%3E%3Cpath%20d%3D%22M52%2071%20l4%206%204%20-6%22%20stroke%3D%22%2364748b%22%20stroke-width%3D%221.5%22%20fill%3D%22none%22%2F%3E%3Crect%20x%3D%227%22%20y%3D%2279%22%20width%3D%2298%22%20height%3D%2251%22%20rx%3D%227%22%20fill%3D%22%230d9488%22%20fill-opacity%3D%22.1%22%20stroke%3D%22%230d9488%22%2F%3E%3Ctext%20x%3D%2256%22%20y%3D%2298%22%20font-size%3D%2212%22%20fill%3D%22currentColor%22%20font-weight%3D%22600%22%20text-anchor%3D%22middle%22%3EShard%201%3C%2Ftext%3E%3Ctext%20x%3D%2256%22%20y%3D%22116%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3EA%E2%80%93H%3C%2Ftext%3E%3Cpath%20d%3D%22M170%2039%20V56%20H170%20V76%22%20stroke%3D%22%2364748b%22%20stroke-width%3D%221.5%22%20fill%3D%22none%22%2F%3E%3Cpath%20d%3D%22M166%2071%20l4%206%204%20-6%22%20stroke%3D%22%2364748b%22%20stroke-width%3D%221.5%22%20fill%3D%22none%22%2F%3E%3Crect%20x%3D%22121%22%20y%3D%2279%22%20width%3D%2298%22%20height%3D%2251%22%20rx%3D%227%22%20fill%3D%22%230d9488%22%20fill-opacity%3D%22.1%22%20stroke%3D%22%230d9488%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%2298%22%20font-size%3D%2212%22%20fill%3D%22currentColor%22%20font-weight%3D%22600%22%20text-anchor%3D%22middle%22%3EShard%202%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%22116%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3EI%E2%80%93P%3C%2Ftext%3E%3Cpath%20d%3D%22M170%2039%20V56%20H284%20V76%22%20stroke%3D%22%2364748b%22%20stroke-width%3D%221.5%22%20fill%3D%22none%22%2F%3E%3Cpath%20d%3D%22M280%2071%20l4%206%204%20-6%22%20stroke%3D%22%2364748b%22%20stroke-width%3D%221.5%22%20fill%3D%22none%22%2F%3E%3Crect%20x%3D%22235%22%20y%3D%2279%22%20width%3D%2298%22%20height%3D%2251%22%20rx%3D%227%22%20fill%3D%22%230d9488%22%20fill-opacity%3D%22.1%22%20stroke%3D%22%230d9488%22%2F%3E%3Ctext%20x%3D%22284%22%20y%3D%2298%22%20font-size%3D%2212%22%20fill%3D%22currentColor%22%20font-weight%3D%22600%22%20text-anchor%3D%22middle%22%3EShard%203%3C%2Ftext%3E%3Ctext%20x%3D%22284%22%20y%3D%22116%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3EQ%E2%80%93Z%3C%2Ftext%3E%3C%2Fsvg%3E)

Основные стратегии:

- Range-based — распределение по диапазонам ключей.

- Hash-based — распределение по хешу ключа.

- Directory-based — отдельная таблица или сервис маршрутизации.

- Consistent Hashing — уменьшает объем перераспределения ключей при изменении числа узлов по сравнению с простым `hash(key) % N`.

Преимущества: распределение записи, хранения и вычислений.

Недостатки: усложняются JOIN, транзакции, миграции данных, уникальность, операции обслуживания и изменение количества шардов.

**Senior-level нюанс:** шардирование — не первый инструмент масштабирования. Обычно сначала оптимизируют запросы, индексы, connection pooling, caching и вертикальные ресурсы.

## 5. Partitioning vs Sharding

Обе техники разделяют данные, но на разных уровнях.

| Характеристика | Partitioning | Sharding |
| --- | --- | --- |
| Размещение | Обычно одна логическая БД | Несколько независимых БД |
| Управление | СУБД | Приложение или распределённая СУБД |
| Масштабирование записи | Ограничено одним узлом | Между узлами |
| JOIN | Обычно обычный SQL | Cross-shard JOIN сложнее |
| Транзакции | В пределах одной БД | Могут требовать координации |
| Основное назначение | Управляемость больших таблиц | Распределение нагрузки и данных |

Partitioning в PostgreSQL позволяет использовать partition pruning: исключать ненужные разделы при выполнении запроса.

Например, таблица `events` разделена по месяцам. Запрос за октябрь может обращаться только к нужным partitions.

**Senior-level нюанс:** partitioning сам по себе не решает проблему ограниченного CPU одной БД. При этом sharding может включать partitioning внутри каждого shard.

## 6. Shard Key Selection

Shard key — поле или комбинация полей, по которым определяется расположение данных.

Хороший shard key обладает следующими свойствами:

- Высокая cardinality.

- Равномерное распределение данных и нагрузки.

- Стабильность во времени.

- Частое присутствие в запросах.

- Возможность локализовать связанные бизнес-операции.

Примеры:

| Shard key | Преимущество | Проблема |
| --- | --- | --- |
| `TenantId` | Tenant-local операции | Крупные tenants |
| `UserId` | Равномерность при подходящем hashing | Cross-user операции |
| `CreatedAt` | Удобство временных диапазонов | Hot shard при последовательной записи |
| `OrderId` | Хорошее распределение при hashing | Поиск заказов по другим признакам |

Типичная ошибка — распределять данные по полю, которое имеет низкую cardinality, например `CountryCode`.

**Senior-level нюанс:** правильный shard key выбирают с учетом **query patterns и transaction boundaries**, а не только статистического распределения строк.

## 7. Hot Partitions

Hot partition или hot shard — часть данных, на которую приходится непропорционально большая нагрузка.

Примеры:

- Один tenant генерирует 60% запросов.

- Большинство операций обращается к текущему месяцу.

- Один популярный пользователь или товар получает огромное количество обновлений.

Последствия — CPU saturation, lock contention, рост latency и неравномерная утилизация узлов.

Способы решения:

- Изменение ключа распределения.

- Выделение крупных tenants.

- Расщепление горячих ключей при допустимости такой модели.

- Кеширование частых чтений.

- Batch processing и агрегация операций.

- Перераспределение нагрузки.

**Senior-level нюанс:** consistent hashing не устраняет hot keys. Он распределяет ключи, но не гарантирует равномерную нагрузку, если популярность отдельных ключей сильно различается.

## 8. Distributed Queries

Distributed queries — запросы, затрагивающие несколько шардов.

Например:

SQL

```sql
SELECT *
FROM Orders
WHERE Status = 'Pending';
```

Если данные распределены по `TenantId`, а фильтра по tenant нет, запрос потенциально должен обратиться ко всем шардам.

Типичный механизм — **Scatter-Gather**:

1. Router отправляет запрос на необходимые shards.

2. Каждый shard выполняет локальную часть.

3. Результаты объединяются.

4. Выполняется глобальная сортировка, агрегация или pagination.

Проблемы:

- Network overhead.

- Высокая стоимость cross-shard JOIN.

- Увеличение tail latency из-за медленного шарда.

- Сложность глобальных `ORDER BY`, `LIMIT` и агрегатов.

- Необходимость согласованного снимка данных для строгой консистентности.

Оптимизации: shard-aware запросы, денормализация, CQRS, precomputed aggregations, отдельное аналитическое хранилище.

**Senior-level нюанс:** latency распределённого запроса часто зависит от самого медленного участника, а не от средней производительности всех шардов.

## 9. Cross-Shard Transactions

Транзакции между несколькими шардами сложнее локальных ACID-транзакций.

Основные подходы:

**Two-Phase Commit (2PC)**

- Prepare — участники подготавливают транзакцию.

- Commit — координатор подтверждает выполнение.

- Позволяет обеспечить атомарное подтверждение при корректной реализации протокола.

- Повышает latency, усложняет recovery и может удерживать блокировки при сбоях.

**Saga**

- Операция разделяется на локальные транзакции.

- Результаты связываются событиями или командами.

- Ошибки обрабатываются компенсирующими действиями.

- Не обеспечивает автоматического эквивалента глобальной ACID-транзакции.

**Изменение модели данных**

Часто лучше расположить данные, участвующие в одной транзакции, на одном шарде.

**Senior-level нюанс:** для финансовых операций важно различать бизнес-компенсацию и настоящий rollback. Компенсация не всегда возвращает систему в исходное состояние без наблюдаемых промежуточных эффектов.

## 10. Database Connection Limits

Количество соединений с БД — один из наиболее частых bottlenecks при горизонтальном масштабировании API.

Пример:

Потенциальное число подключений

API instances

# 20

Pool / instance

# 100

Итого

# 2 000

Условный расчет при одном пуле на экземпляр и полном заполнении пулов.

Важно понимать:

- Каждый процесс приложения обычно имеет собственные pools соединений.

- В .NET/Npgsql connection pooling включен по умолчанию.

- `Max Pool Size` — верхняя граница, а не количество постоянно открытых соединений.

- `DbContext pooling` и `database connection pooling` — разные механизмы.

- PostgreSQL использует отдельный backend process для каждого клиентского соединения.

- Большое количество соединений увеличивает расход памяти и накладные расходы на обслуживание.

Решения: ограничение параллелизма, короткие транзакции, корректное освобождение соединений, PgBouncer, настройка размеров пулов.

**Senior-level нюанс:** увеличение `max_connections` не эквивалентно увеличению пропускной способности. Часто это только откладывает saturation.

## 11. Database Bottlenecks при масштабировании приложений

Горизонтальное масштабирование application layer не гарантирует рост производительности всей системы.

Например:

Обычный текст`2 API instances
    |
    v
PostgreSQL
CPU: 40%

Добавляем ещё 8 API instances
    |
    v
PostgreSQL
CPU: 100%
Connection waits растут
P99 latency увеличивается`

Типичные причины:

- Connection pool saturation.

- Lock contention.

- Большое количество конкурентных транзакций.

- N+1 queries.

- Недостаточные индексы.

- WAL / disk I/O saturation.

- Чрезмерные retries.

- Hot rows и hot keys.

- Длительные транзакции.

Диагностика:

| Симптом | Что проверять |
| --- | --- |
| CPU 100% | `pg_stat_statements`, execution plans |
| Рост latency | P95/P99, lock waits, connection waits |
| Много активных запросов | `pg_stat_activity` |
| Частые блокировки | `pg_locks`, `pg_blocking_pids()` |
| Высокий disk I/O | `EXPLAIN (ANALYZE, BUFFERS)`, I/O metrics |
| Медленная запись | WAL, checkpoints, индексы, contention |
| После масштабирования стало хуже | Пулы соединений, конкуренция, saturation |

**Senior-level нюанс:** нужно определять ограничивающий ресурс, а не просто добавлять экземпляры API. Когда общая база уже достигла предела, увеличение количества клиентов может снизить throughput и увеличить latency.

---

## Что особенно важно знать на Senior-собеседовании

**Read replicas vs Sharding**

Реплики масштабируют чтение. Sharding распределяет хранение и потенциально чтение и запись, но усложняет архитектуру.

---

**Consistency vs Scalability**

Масштабирование через асинхронные реплики и независимые шарды усложняет гарантии согласованности.

---

**Shard key важнее количества шардов**

Неудачное распределение данных создает hotspots, cross-shard transactions и дорогие distributed queries.

---

**Throughput vs Latency**

Увеличение параллелизма после достижения saturation способно ухудшить обе метрики.

## Самопроверка перед собеседованием

---

---

---

---

---

**Главная мысль:** на Senior-уровне недостаточно знать, как добавить реплику или shard. Важно объяснить, какое ограничение это устраняет, какие новые проблемы создает, как меняются consistency guarantees и по каким метрикам проверяется результат.
