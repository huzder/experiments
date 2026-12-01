# PostgreSQL — MVCC & Concurrency

Основные тезисы по всем 9 темам для технического интервью Senior Fullstack .NET Developer. Акцент на механизмах PostgreSQL, типичных ошибках и нюансах, которые часто проверяют на Senior-уровне.

## 1. Snapshot Isolation

**Snapshot Isolation** — механизм, при котором транзакция читает согласованное состояние данных, определяемое снимком (snapshot), не блокируя обычные операции записи.

- PostgreSQL реализует MVCC (Multi-Version Concurrency Control): несколько версий одной логической строки могут существовать одновременно.

- `READ COMMITTED` — каждый SQL statement получает новый snapshot.

- `REPEATABLE READ` — транзакция использует один snapshot, устанавливаемый при первом запросе, которому он нужен.

- `SERIALIZABLE` — дополнительно отслеживаются зависимости между транзакциями, чтобы предотвращать аномалии сериализации.

- Обычный `SELECT` не блокирует `UPDATE`, а `UPDATE` не блокирует обычный `SELECT`.

- Snapshot Isolation не гарантирует полную сериализуемость: возможен **Write Skew**.

**Важный нюанс:** PostgreSQL `REPEATABLE READ` фактически обеспечивает Snapshot Isolation, предотвращая в том числе phantom reads, но не все аномалии сериализации.

## 2. Tuple Versions

В PostgreSQL операция `UPDATE` обычно не изменяет существующий tuple на месте, а создаёт новую версию строки.

- `INSERT` создаёт tuple с идентификатором создающей транзакции — `xmin`.

- `UPDATE` создаёт новую версию tuple, а старую помечает как заменённую через `xmax`.

- `DELETE` помечает tuple как удалённый, но физически сразу его не уничтожает.

- Старые версии могут оставаться доступными транзакциям, использующим старые snapshots.

- `VACUUM` удаляет или переиспользует устаревшие версии, когда они больше никому не нужны.

- `HOT UPDATE` позволяет избежать обновления индексов при выполнении определённых условий.

Пример:

Логическая строка после UPDATE

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20330%20118%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%225%22%20y%3D%228%22%20width%3D%22145%22%20height%3D%2278%22%20rx%3D%228%22%20fill%3D%22%23777777%22%20fill-opacity%3D%22.09%22%20stroke%3D%22%239a9a9a%22%2F%3E%3Ctext%20x%3D%2217%22%20y%3D%2227%22%20font-size%3D%2212%22%20font-weight%3D%22600%22%20fill%3D%22currentColor%22%3EVersion%201%3C%2Ftext%3E%3Ctext%20x%3D%2217%22%20y%3D%2246%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3Ebalance%20%3D%20100%3C%2Ftext%3E%3Ctext%20x%3D%2217%22%20y%3D%2264%22%20font-size%3D%2210%22%20fill%3D%22%23999%22%3Exmin%20%3D%2010%2C%20xmax%20%3D%2020%3C%2Ftext%3E%3Ctext%20x%3D%2217%22%20y%3D%2276%22%20font-size%3D%2210%22%20fill%3D%22%23999%22%3EOld%20version%3C%2Ftext%3E%3Cpath%20d%3D%22M153%2045%20H175%22%20stroke%3D%22%23999%22%20stroke-width%3D%221.5%22%2F%3E%3Cpath%20d%3D%22M169%2039%20L175%2045%20L169%2051%22%20stroke%3D%22%23999%22%20stroke-width%3D%221.5%22%20fill%3D%22none%22%2F%3E%3Crect%20x%3D%22180%22%20y%3D%228%22%20width%3D%22145%22%20height%3D%2278%22%20rx%3D%228%22%20fill%3D%22%2316845b%22%20fill-opacity%3D%22.09%22%20stroke%3D%22%2316845b%22%2F%3E%3Ctext%20x%3D%22192%22%20y%3D%2227%22%20font-size%3D%2212%22%20font-weight%3D%22600%22%20fill%3D%22currentColor%22%3EVersion%202%3C%2Ftext%3E%3Ctext%20x%3D%22192%22%20y%3D%2246%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3Ebalance%20%3D%20150%3C%2Ftext%3E%3Ctext%20x%3D%22192%22%20y%3D%2264%22%20font-size%3D%2210%22%20fill%3D%22%2316845b%22%3Exmin%20%3D%2020%2C%20xmax%20%3D%200%3C%2Ftext%3E%3Ctext%20x%3D%22192%22%20y%3D%2276%22%20font-size%3D%2210%22%20fill%3D%22%2316845b%22%3ENew%20version%3C%2Ftext%3E%3Ctext%20x%3D%22165%22%20y%3D%22106%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E%D0%9E%D0%B1%D0%B5%20%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D0%B8%20%D0%B2%D1%80%D0%B5%D0%BC%D0%B5%D0%BD%D0%BD%D0%BE%20%D1%81%D1%83%D1%89%D0%B5%D1%81%D1%82%D0%B2%D1%83%D1%8E%D1%82%3C%2Ftext%3E%3C%2Fsvg%3E)

**Нюанс:** `xmax` не всегда буквально означает транзакцию удаления: поле также используется для блокировок строк и MultiXact. Видимость определяется не только этими двумя значениями.

## 3. Visibility Rules

PostgreSQL решает, какую версию строки показать транзакции, исходя из snapshot и состояния транзакций.

Основные правила:

- Если создающая tuple транзакция ещё не зафиксирована, другая транзакция обычно не видит эту версию.

- Если создание зафиксировано и версия подходит под snapshot, tuple может быть видим.

- Если удаляющая или изменяющая транзакция ещё активна, старая версия может оставаться видимой.

- Если удаление зафиксировано до snapshot, старая версия обычно невидима.

- Собственные изменения транзакции могут быть видимы ей до `COMMIT` с учётом command visibility.

Snapshot содержит информацию о границах Transaction ID и активных транзакциях.

**Вопрос на собеседовании:** почему транзакция не видит изменение, хотя другая транзакция уже выполнила `COMMIT`?

**Ответ:** при `REPEATABLE READ` snapshot зафиксирован ранее, поэтому последующий `COMMIT` другой транзакции не делает её изменения видимыми в рамках текущего snapshot.

## 4. Optimistic vs Pessimistic Locking

Два основных подхода к контролю конкурентных изменений.

|  | Optimistic | Pessimistic |
| --- | --- | --- |
| Идея | Проверить конфликт при записи | Заблокировать строку перед изменением |
| Механизм | Version column, условный `UPDATE` | `SELECT FOR UPDATE` |
| Конфликты | Обнаруживаются постфактум | Конкуренты могут ожидать |
| Применение | Низкая конфликтность | Высокая конфликтность |
| Недостаток | Возможны retries | Blocking, deadlocks |

**Optimistic:**

SQL

```sql
UPDATE accounts
SET balance = 150,
    version = version + 1
WHERE id = 1
  AND version = 5;
```

Если обновлено 0 строк — версия изменилась либо строка отсутствует. Приложение должно обработать этот результат.

**Pessimistic:**

SQL

```sql
BEGIN;

SELECT balance
FROM accounts
WHERE id = 1
FOR UPDATE;

UPDATE accounts
SET balance = 150
WHERE id = 1;

COMMIT;
```

`FOR UPDATE` блокирует строку от конфликтующих изменений до завершения транзакции.

**Senior-нюанс:** MVCC и pessimistic locking не взаимоисключающие механизмы. PostgreSQL использует MVCC для чтения версий и row-level locks для координации конфликтующих записей.

## 5. Конкурентные UPDATE

Два `UPDATE` одной строки не выполняют её изменение одновременно.

При `READ COMMITTED`:

1. Транзакция T1 выполняет `UPDATE` и удерживает блокировку строки.

2. Транзакция T2 пытается выполнить конфликтующий `UPDATE` и ожидает.

3. T1 выполняет `COMMIT`.

4. T2 продолжает, проверяет актуальную версию строки и применимость условия `WHERE`.

Пример:

SQL

```sql
UPDATE accounts
SET balance = balance + 100
WHERE id = 1;
```

Два таких конкурентных запроса корректно прибавят по 100, если обе транзакции успешно зафиксируются.

Но:

SQL

```sql
UPDATE accounts
SET balance = 200
WHERE id = 1;
```

При использовании заранее вычисленного устаревшего значения возможна потеря логического изменения.

При `REPEATABLE READ` и `SERIALIZABLE` конкурентное изменение строки после формирования snapshot может приводить к `serialization_failure` (`40001`) вместо автоматического применения операции к новой версии.

## 6. Read-Modify-Write Races

Одна из самых важных тем для Senior-интервью.

Проблемный пример:

SQL

```sql
SELECT balance
FROM accounts
WHERE id = 1;

-- Вычисление нового значения в приложении

UPDATE accounts
SET balance = 150
WHERE id = 1;
```

Два запроса могут прочитать одинаковое исходное значение и записать результаты, рассчитанные независимо.

Это классический **Lost Update** на уровне прикладного read-modify-write.

Способы решения:

- Atomic SQL: `UPDATE accounts SET balance = balance + 50`.

- Pessimistic locking: `SELECT FOR UPDATE` внутри транзакции.

- Optimistic concurrency: сравнение `version` при обновлении.

- `SERIALIZABLE` с корректной обработкой retries.

Для списания денег предпочтительно использовать атомарное условие:

SQL

```sql
UPDATE accounts
SET balance = balance - 100
WHERE id = 1
  AND balance >= 100
RETURNING balance;
```

Если результат пустой — списание не выполнено. Проверка остатка и изменение происходят в одном SQL statement.

**Ключевой тезис:** транзакция сама по себе не устраняет все race conditions. Важно понимать уровень изоляции и форму SQL-операции.

## 7. Transaction Retries

При конкурентной работе PostgreSQL может отменить транзакцию из-за конфликтов.

Основные SQLSTATE:

| Код | Значение | Подход |
| --- | --- | --- |
| `40001` | Serialization failure | Повторить всю транзакцию |
| `40P01` | Deadlock detected | Обычно повторить всю транзакцию |
| `55P03` | Lock not available | Зависит от политики ожидания и операции |
| `23505` | Unique violation | Обычно бизнес-конфликт; иногда concurrency race |

Правила:

- Повторяется **вся бизнес-транзакция**, а не только последний упавший `UPDATE`.

- Между попытками применяют bounded exponential backoff с jitter.

- Количество попыток ограничено.

- Внешние побочные эффекты нельзя бездумно повторять.

- В .NET удобно использовать явный retry loop или соответствующую execution strategy, учитывая границы транзакций.

Пример обработки через Npgsql:

C#

```csharp
catch (PostgresException ex)
    when (ex.SqlState is "40001" or "40P01")
{
    // Retry whole transaction
}
```

После SQL-ошибки транзакция PostgreSQL обычно переходит в aborted state и требует `ROLLBACK` (либо отката к savepoint, если он использовался).

**Senior-нюанс:** retries обеспечивают устойчивость при конфликтах, но сами по себе не обеспечивают идемпотентность операции.

## 8. SERIALIZABLE и SSI в PostgreSQL

PostgreSQL использует **Serializable Snapshot Isolation (SSI)**.

Его цель — добиться результата, эквивалентного некоторому последовательному выполнению транзакций, сохранив преимущества MVCC.

- Транзакции продолжают читать данные через snapshots.

- PostgreSQL отслеживает read-write dependencies.

- Используются `SIREAD` (predicate) locks для обнаружения потенциально опасных зависимостей.

- Эти locks обычно не блокируют запись, а служат для отслеживания конфликтов.

- Когда обнаруживается опасная структура зависимостей, одна из транзакций может быть отменена с `40001`.

- Поэтому приложение обязано уметь повторять транзакции.

Пример **Write Skew**:

В системе два дежурных врача. Требование — хотя бы один должен оставаться на дежурстве.

**Transaction T1**

Читает: 2 дежурных

Снимает врача A

**Transaction T2**

Читает: 2 дежурных

Снимает врача B

REPEATABLE READ: оба COMMIT возможны

Результат: 0 дежурных

---

SERIALIZABLE: конфликт зависимостей

Одна транзакция будет отменена

Обе транзакции изменяют разные строки, поэтому прямого write-write conflict нет. Но совместный результат нарушает инвариант.

**Отличие от обычного Snapshot Isolation:** SSI способен обнаруживать подобные аномалии, анализируя зависимости чтения и записи.

## 9. Conflict Detection

В PostgreSQL важно различать несколько типов конфликтов.

| Конфликт | Механизм |
| --- | --- |
| Write-Write | Row-level locks, ожидание, проверка версии, возможная ошибка сериализации |
| Read-Write | MVCC; при SSI дополнительно отслеживание зависимостей |
| Deadlock | Построение wait-for graph и deadlock detection |
| Optimistic Version Conflict | Условный `UPDATE`, проверка количества изменённых строк |
| Serializable Conflict | SSI dependency tracking, отмена транзакции |

На практике для диагностики используются:

- `pg_stat_activity` — активные сессии, состояния, ожидания.

- `pg_locks` — информация о блокировках.

- `pg_blocking_pids(pid)` — определение блокирующих процессов.

- `log_lock_waits` и `deadlock_timeout` — обнаружение длительных ожиданий блокировок в логах.

- SQLSTATE `40001` и `40P01` — анализ ошибок конкурентности.

**Важное отличие:** обычные MVCC visibility checks, row lock conflicts и SSI serialization conflicts — разные механизмы, хотя все относятся к concurrency control.

---

## Что необходимо уверенно объяснить на Senior-собеседовании

Самопроверка: 8 вопросов

---

---

---

---

---

---

---

Главное для Senior: не просто знать определения MVCC, Snapshot Isolation и SSI, а уметь объяснить, **какие конкурентные операции допустимы, где возникают аномалии, как их устранить и какую цену решение имеет для latency и throughput**.
