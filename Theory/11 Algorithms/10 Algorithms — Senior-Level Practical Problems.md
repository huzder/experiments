# Algorithms — Senior-Level Practical Problems

Задачи должны проверять не только способность написать алгоритм, но и умение выбирать решение под реальные ограничения системы.

| Практическая задача | Проверяемые области |
| --- | --- |
| Найти Top 100 наиболее частых элементов среди 100 млн записей при ограничении памяти | Hashing, Heap, Streaming, Space Complexity |
| Реализовать LRU Cache с O(1) для `Get` и `Put` | Dictionary, Doubly Linked List, Cache Eviction |
| Найти дубликаты в потоке из миллионов событий | HashSet, Bloom Filter, Sliding Window |
| Реализовать Rate Limiter для 100 000 пользователей | Sliding Window, Token Bucket, Concurrency |
| Объединить 100 отсортированных потоков данных | Heap, K-way Merge, Streaming |
| Найти циклические зависимости между сервисами или задачами | Graphs, DFS, Cycle Detection |
| Определить порядок выполнения задач с зависимостями | Topological Sorting, DAG |
| Найти самый короткий маршрут в графе с миллионами узлов | Dijkstra, A*, Graph Representation |
| Реализовать планировщик задач с приоритетами | Priority Queue, Scheduling, Concurrency |
| Обнаружить пересечения миллионов временных интервалов | Sorting, Sweep Line, Interval Algorithms |
| Реализовать поиск по префиксу среди миллионов строк | Trie, Binary Search, Memory Optimization |
| Найти медиану непрерывного потока чисел | Two Heaps, Online Algorithms |
| Определить наиболее часто используемые ключи Redis | Frequency Counting, Approximate Algorithms |
| Распределить пользователей между серверами с минимальным перемещением при масштабировании | Consistent Hashing, Load Distribution |
| Вычислить скользящие метрики за последние 5 минут | Sliding Window, Ring Buffer, Aggregation |
| Обработать большой файл, который не помещается в RAM | External Sorting, Streaming, Chunk Processing |

---

# Algorithms — Senior-Level Practical Problems

Краткий конспект для подготовки к Senior .NET Developer интервью. По каждой задаче: **основной алгоритм, сложность, ограничения и нюансы production-реализации**.

## 1. Top 100 наиболее частых элементов среди 100 млн записей

**Основные алгоритмы:** HashMap, Min-Heap, Streaming Heavy Hitters.

- **HashMap** (`Dictionary<TKey, int>`) — считаем количество вхождений каждого уникального элемента.

- **Min-Heap** размером 100 — поддерживаем Top 100, удаляя элемент с минимальной частотой.

- Если уникальных элементов очень много, HashMap может не поместиться в RAM.

- **Space-Saving / Misra-Gries** — потоковые алгоритмы для поиска наиболее частых элементов с ограниченным потреблением памяти.

- **Count-Min Sketch** — вероятностная структура для приближённого подсчёта частот.

**Сложность:**

- Подсчёт частот: `O(N)` в среднем.

- Выбор Top K из U уникальных элементов: `O(U log K)` с Min-Heap.

- Память точного in-memory решения: `O(U + K)`.

**Senior-level нюанс:** Heap размером 100 сам по себе не решает проблему памяти: частоты всех уникальных ключей всё ещё нужно где-то хранить.

Если нужен гарантированно точный результат при ограниченной RAM, можно разбить данные по hash-partitions на диск, подсчитать частоты по частям и объединить локальные Top K.

Главный вопрос: **допустим ли approximate result или требуется точный Top 100?**

---

## 2. LRU Cache с O(1) для Get и Put

**Основные структуры:** Dictionary + Doubly Linked List.

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%20140%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%228%22%20y%3D%2210%22%20width%3D%22117%22%20height%3D%22125%22%20rx%3D%229%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.09%22%20stroke%3D%22%2364748b%22%20stroke-opacity%3D%22.35%22%2F%3E%3Ctext%20x%3D%2266%22%20y%3D%2230%22%20font-size%3D%2212%22%20font-weight%3D%22600%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3EDictionary%3C%2Ftext%3E%3Crect%20x%3D%2218%22%20y%3D%2240%22%20width%3D%2296%22%20height%3D%2224%22%20rx%3D%224%22%20stroke%3D%22%2364748b%22%20stroke-opacity%3D%22.5%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2266%22%20y%3D%2256%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3EA%20%E2%86%92%20Node%20A%3C%2Ftext%3E%3Crect%20x%3D%2218%22%20y%3D%2269%22%20width%3D%2296%22%20height%3D%2224%22%20rx%3D%224%22%20stroke%3D%22%2364748b%22%20stroke-opacity%3D%22.5%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2266%22%20y%3D%2285%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3EB%20%E2%86%92%20Node%20B%3C%2Ftext%3E%3Crect%20x%3D%2218%22%20y%3D%2298%22%20width%3D%2296%22%20height%3D%2224%22%20rx%3D%224%22%20stroke%3D%22%2364748b%22%20stroke-opacity%3D%22.5%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%2266%22%20y%3D%22114%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3EC%20%E2%86%92%20Node%20C%3C%2Ftext%3E%3Cpath%20d%3D%22M128%2069%20L156%2069%22%20stroke%3D%22%2364748b%22%20stroke-dasharray%3D%223%203%22%20stroke-width%3D%221.5%22%2F%3E%3Crect%20x%3D%22163%22%20y%3D%2256%22%20width%3D%2238%22%20height%3D%2230%22%20rx%3D%225%22%20stroke%3D%22%230d9488%22%20stroke-width%3D%221.5%22%20fill%3D%22%230d9488%22%20fill-opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%22182%22%20y%3D%2275%22%20font-size%3D%2213%22%20font-weight%3D%22600%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EA%3C%2Ftext%3E%3Crect%20x%3D%22220%22%20y%3D%2256%22%20width%3D%2238%22%20height%3D%2230%22%20rx%3D%225%22%20stroke%3D%22%230d9488%22%20stroke-width%3D%221.5%22%20fill%3D%22%230d9488%22%20fill-opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%22239%22%20y%3D%2275%22%20font-size%3D%2213%22%20font-weight%3D%22600%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EB%3C%2Ftext%3E%3Crect%20x%3D%22277%22%20y%3D%2256%22%20width%3D%2238%22%20height%3D%2230%22%20rx%3D%225%22%20stroke%3D%22%230d9488%22%20stroke-width%3D%221.5%22%20fill%3D%22%230d9488%22%20fill-opacity%3D%22.12%22%2F%3E%3Ctext%20x%3D%22296%22%20y%3D%2275%22%20font-size%3D%2213%22%20font-weight%3D%22600%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EC%3C%2Ftext%3E%3Cpath%20d%3D%22M203%2064%20H218%20M214%2060%20L218%2064%20L214%2068%20M218%2079%20H203%20M207%2075%20L203%2079%20L207%2083%22%20stroke%3D%22%230d9488%22%20fill%3D%22none%22%20stroke-width%3D%221.5%22%2F%3E%3Cpath%20d%3D%22M260%2064%20H275%20M271%2060%20L275%2064%20L271%2068%20M275%2079%20H260%20M264%2075%20L260%2079%20L264%2083%22%20stroke%3D%22%230d9488%22%20fill%3D%22none%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%22182%22%20y%3D%22103%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22%230d9488%22%3EMRU%3C%2Ftext%3E%3Ctext%20x%3D%22296%22%20y%3D%22103%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22%230d9488%22%3ELRU%3C%2Ftext%3E%3Ctext%20x%3D%22240%22%20y%3D%22125%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EDoubly%20Linked%20List%3C%2Ftext%3E%3C%2Fsvg%3E)

- Dictionary обеспечивает поиск узла за `O(1)` в среднем.

- Doubly Linked List обеспечивает удаление и перемещение узла за `O(1)`.

- `Get(key)` — найти элемент и переместить в начало списка.

- `Put(key, value)` — обновить существующий или добавить новый; при переполнении удалить последний (LRU).

**Сложность:** `Get` и `Put` — `O(1)` в среднем, память `O(capacity)`.

**Senior-level нюансы:**

- Обычные `Dictionary` и `LinkedList` не обеспечивают потокобезопасность всей конструкции.

- `ConcurrentDictionary` сам по себе недостаточен: нужно атомарно изменять и словарь, и список.

- Один глобальный `lock` обеспечивает корректность, но создаёт contention.

- LRU может плохо работать при последовательном сканировании большого набора ключей — полезно знать альтернативы: LFU, segmented LRU.

В .NET можно использовать `Dictionary<TKey, LinkedListNode<T>>` и `LinkedList<T>`.

---

## 3. Поиск дубликатов в потоке миллионов событий

**Основные алгоритмы:** HashSet, Bloom Filter, Sliding Window.

- `HashSet` — точная проверка существования элемента за `O(1)` в среднем.

- **Bloom Filter** — вероятностная структура, экономящая память.

- Bloom Filter допускает false positives (может ошибочно сообщить, что элемент уже встречался), но не false negatives для корректно поддерживаемого фильтра.

- **Sliding Window** — хранение идентификаторов только за определённый период, например последние 10 минут.

- TTL-based deduplication — удаление устаревших ключей.

**Сложность:** `O(1)` в среднем на проверку и вставку; память зависит от числа хранимых идентификаторов или размера фильтра.

**Senior-level нюансы:**

- Для дедупликации событий важно понимать semantics: at-least-once delivery означает возможные повторы.

- Если потеря уникального события недопустима, нельзя отбрасывать сообщения только на основании положительного результата Bloom Filter.

- Для гарантированной дедупликации можно применять `UNIQUE` constraint в PostgreSQL или Redis `SET NX` с TTL для ограниченного окна.

- Нужен стабильный `EventId`, а не только сравнение содержимого.

Главный вопрос: **на протяжении какого времени требуется гарантировать отсутствие дубликатов?**

---

## 4. Rate Limiter для 100 000 пользователей

**Основные алгоритмы:** Fixed Window, Sliding Window, Token Bucket.

| Алгоритм | Особенность |
| --- | --- |
| Fixed Window | Простой, но допускает всплески на границе окон |
| Sliding Window Log | Точный подсчёт, но много памяти |
| Sliding Window Counter | Экономичнее, обычно приближённый |
| Token Bucket | Контролирует среднюю скорость и допускает ограниченные bursts |
| Leaky Bucket | Сглаживает скорость обработки |

**Token Bucket:**

- У пользователя есть bucket с ограниченной ёмкостью.

- Токены восстанавливаются с заданной скоростью.

- Каждый запрос потребляет токен.

- При отсутствии токенов запрос отклоняется или ожидает.

**Сложность:** `O(1)` на запрос для Token Bucket, память `O(users)`.

**Senior-level нюансы:**

- В нескольких экземплярах API локальные лимитеры не обеспечивают общий лимит.

- Redis + атомарный Lua-script позволяют реализовать централизованный limiter.

- Нужно учитывать конкурентные запросы, TTL неактивных пользователей и согласованное измерение времени.

- Distributed rate limiting требует компромисса между точностью, доступностью и latency.

- В ASP.NET Core есть встроенный `System.Threading.RateLimiting`.

---

## 5. Объединение 100 отсортированных потоков

**Алгоритм:** K-way Merge с Min-Heap.

- Читаем по одному элементу из каждого потока.

- Помещаем текущие элементы в Min-Heap.

- Извлекаем минимальный элемент.

- Читаем следующий элемент из соответствующего потока.

- Повторяем.

**Сложность:**

- Время: `O(N log K)`, где N — общее число элементов, K — количество потоков.

- Память алгоритма: `O(K)` без учёта буферов потоков.

**Senior-level нюансы:**

- Не следует предварительно загружать все потоки в память.

- Для асинхронных источников можно использовать `IAsyncEnumerable<T>`.

- Медленный источник может задержать общий merge, потому что без его следующего элемента нельзя гарантировать глобальный порядок.

- Нужны backpressure, cancellation и ограничение буферизации.

- Для стабильного порядка одинаковых элементов можно использовать дополнительный sequence number.

В .NET подходит `PriorityQueue<TElement, TPriority>`.

---

## 6. Поиск циклических зависимостей

**Алгоритмы:** DFS, Cycle Detection, Tarjan.

- Зависимости сервисов или задач представляем ориентированным графом.

- DFS обходит граф, отслеживая состояние вершин.

- Три состояния: `Unvisited`, `Visiting`, `Visited`.

- Ребро в вершину `Visiting` означает цикл.

- Tarjan позволяет найти strongly connected components — группы вершин, взаимно достижимых друг из друга.

**Сложность:** `O(V + E)`, где V — вершины, E — рёбра.

**Senior-level нюансы:**

- Для большого графа рекурсивный DFS может привести к StackOverflow.

- Итеративный DFS использует явный стек.

- Важно различать directed и undirected graphs: правила обнаружения циклов отличаются.

- Иногда нужно не просто определить наличие цикла, а вывести конкретную цепочку зависимостей.

Пример: `Service A → B → C → A`.

---

## 7. Определение порядка выполнения задач с зависимостями

**Алгоритм:** Topological Sorting.

Применяется только к DAG (Directed Acyclic Graph).

Два основных подхода:

- **Kahn's Algorithm** — вычисляем `in-degree`, последовательно извлекаем вершины без входящих зависимостей.

- **DFS-based Sorting** — добавляем вершины в результат после обхода всех зависимостей (с учётом направления рёбер).

**Сложность:** `O(V + E)`.

**Senior-level нюансы:**

- Если обработаны не все вершины, в графе существует цикл.

- Одновременно можно выполнять задачи, зависимости которых уже завершены.

- Для ограниченного параллелизма применяется bounded concurrency.

- При ошибках задач необходимо определить политику повторов и поведение зависимых задач.

- Нужна защита от повторного выполнения при восстановлении после сбоя.

Это основа build systems, job schedulers и workflow engines.

---

## 8. Самый короткий маршрут в графе с миллионами узлов

**Алгоритмы:** BFS, Dijkstra, A*.

| Алгоритм | Применение | Особенность |
| --- | --- | --- |
| BFS | Невзвешенный граф | `O(V + E)` |
| Dijkstra | Неотрицательные веса | Находит кратчайшие пути без эвристики |
| A* | Есть подходящая эвристика | Может существенно сократить обход |

Для Dijkstra с бинарной кучей типичная сложность `O((V + E) log V)`.

**A* использует:**

$$
f(n) = g(n) + h(n)
$$

где `g(n)` — известная стоимость пути до вершины, `h(n)` — оценка расстояния до цели.

**Senior-level нюансы:**

- Dijkstra не подходит для графов с отрицательными весами.

- A* гарантирует оптимальный результат при подходящих свойствах эвристики и корректной реализации.

- Для огромных графов важно экономное представление: adjacency list вместо adjacency matrix.

- Heap может содержать устаревшие записи, если используется стратегия повторных вставок вместо decrease-key.

- Когда граф не помещается в RAM, нужны специальные структуры хранения или предварительная обработка.

---

## 9. Планировщик задач с приоритетами

**Основной алгоритм:** Priority Queue (Binary Heap).

- Задачи получают приоритет.

- Heap позволяет быстро извлекать наиболее приоритетную задачу.

- Добавление: `O(log N)`.

- Извлечение: `O(log N)`.

- Просмотр верхней задачи: `O(1)`.

**Senior-level нюансы:**

- **Starvation** — низкоприоритетные задачи могут никогда не выполняться.

- **Aging** — увеличение эффективного приоритета со временем.

- **Fairness** — баланс между приоритетами и справедливостью.

- Нужно ограничивать количество одновременно выполняемых задач.

- При распределённом scheduler необходим механизм claim/lease и повторного назначения задач.

- Изменение приоритета существующей задачи не всегда поддерживается стандартной кучей напрямую.

В .NET: `PriorityQueue<TElement, TPriority>` + `SemaphoreSlim` или `Channel<T>` для управления исполнением.

---

## 10. Пересечения миллионов временных интервалов

**Основной алгоритм:** Sweep Line.

- Каждый интервал превращаем в два события: начало и конец.

- Сортируем события по времени.

- Проходим их последовательно, поддерживая число активных интервалов.

- Для получения всех пересекающихся пар также поддерживаем активное множество интервалов.

**Сложность:**

- Сортировка: `O(N log N)`.

- Подсчёт количества одновременных интервалов: `O(N log N)` суммарно.

- Перечисление всех пар: как минимум `O(N log N + K)`, где K — число найденных пересечений.

**Senior-level нюансы:**

- Важно определение границ: `[start, end]` или `[start, end)`.

- Для полуоткрытых интервалов два интервала, соприкасающихся границами, не пересекаются.

- Количество пересекающихся пар может достигать `O(N²)`, даже при оптимальном алгоритме.

- Если интервалы поступают динамически, могут понадобиться interval trees.

Практический пример — поиск конфликтующих бронирований и пересечений расписания.

---

## 11. Поиск по префиксу среди миллионов строк

**Алгоритмы:** Trie, Binary Search, Radix Tree.

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%20180%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cpath%20d%3D%22M170%2032%20L110%2056%22%20stroke%3D%22%2364748b%22%20stroke-width%3D%221.6%22%2F%3E%3Cpath%20d%3D%22M170%2032%20L230%2056%22%20stroke%3D%22%2364748b%22%20stroke-width%3D%221.6%22%2F%3E%3Cpath%20d%3D%22M110%2080%20L60%20110%22%20stroke%3D%22%2364748b%22%20stroke-width%3D%221.6%22%2F%3E%3Cpath%20d%3D%22M110%2080%20L155%20110%22%20stroke%3D%22%2364748b%22%20stroke-width%3D%221.6%22%2F%3E%3Cpath%20d%3D%22M230%2080%20L270%20110%22%20stroke%3D%22%2364748b%22%20stroke-width%3D%221.6%22%2F%3E%3Ccircle%20cx%3D%22170%22%20cy%3D%2220%22%20r%3D%2217%22%20fill%3D%22%230d9488%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%230d9488%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%2224%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20fill%3D%22currentColor%22%3Eroot%3C%2Ftext%3E%3Ccircle%20cx%3D%22110%22%20cy%3D%2268%22%20r%3D%2217%22%20fill%3D%22%230d9488%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%230d9488%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%22110%22%20y%3D%2272%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20fill%3D%22currentColor%22%3Ec%3C%2Ftext%3E%3Ccircle%20cx%3D%22230%22%20cy%3D%2268%22%20r%3D%2217%22%20fill%3D%22%230d9488%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%230d9488%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%22230%22%20y%3D%2272%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20fill%3D%22currentColor%22%3Ed%3C%2Ftext%3E%3Ccircle%20cx%3D%2260%22%20cy%3D%22122%22%20r%3D%2217%22%20fill%3D%22%230d9488%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%230d9488%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%2260%22%20y%3D%22126%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20fill%3D%22currentColor%22%3Ea%3C%2Ftext%3E%3Ccircle%20cx%3D%22155%22%20cy%3D%22122%22%20r%3D%2217%22%20fill%3D%22%230d9488%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%230d9488%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%22155%22%20y%3D%22126%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20fill%3D%22currentColor%22%3Eo%3C%2Ftext%3E%3Ccircle%20cx%3D%22270%22%20cy%3D%22122%22%20r%3D%2217%22%20fill%3D%22%230d9488%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%230d9488%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%22270%22%20y%3D%22126%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20fill%3D%22currentColor%22%3Eo%3C%2Ftext%3E%3Ctext%20x%3D%2260%22%20y%3D%22161%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3Ecat...%3C%2Ftext%3E%3Ctext%20x%3D%22155%22%20y%3D%22161%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3Ecode...%3C%2Ftext%3E%3Ctext%20x%3D%22270%22%20y%3D%22161%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3Edog...%3C%2Ftext%3E%3C%2Fsvg%3E)

**Trie:**

- Каждый узел представляет символ или часть строки.

- Поиск префикса: `O(L)`, где L — длина префикса.

- Удобен для autocomplete и словарей.

- Может требовать много памяти из-за количества узлов и ссылок.

**Binary Search:**

- Храним строки в отсортированном массиве.

- Находим нижнюю границу заданного префикса.

- Последовательно читаем подходящие строки.

- Поиск диапазона требует `O(log N)` сравнений строк, стоимость которых зависит от длины.

**Senior-level нюансы:**

- Для read-heavy workload сортированный массив может быть компактнее Trie.

- Radix Tree сжимает цепочки узлов и уменьшает memory overhead.

- Нужно учитывать Unicode, case-insensitive search и нормализацию.

- Для больших объёмов данных важны locality и allocations.

---

## 12. Медиана непрерывного потока чисел

**Алгоритм:** Two Heaps.

**Max-Heap**

Нижняя половина

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20160%2095%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cpath%20d%3D%22M80%2023%20L40%2060%20M80%2023%20L120%2060%22%20stroke%3D%22%2364748b%22%20stroke-width%3D%221.5%22%2F%3E%3Ccircle%20cx%3D%2280%22%20cy%3D%2223%22%20r%3D%2218%22%20fill%3D%22%230d9488%22%20fill-opacity%3D%22.13%22%20stroke%3D%22%230d9488%22%2F%3E%3Ctext%20x%3D%2280%22%20y%3D%2228%22%20font-size%3D%2213%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3E4%3C%2Ftext%3E%3Ccircle%20cx%3D%2240%22%20cy%3D%2260%22%20r%3D%2218%22%20fill%3D%22%230d9488%22%20fill-opacity%3D%22.13%22%20stroke%3D%22%230d9488%22%2F%3E%3Ctext%20x%3D%2240%22%20y%3D%2265%22%20font-size%3D%2213%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3E1%3C%2Ftext%3E%3Ccircle%20cx%3D%22120%22%20cy%3D%2260%22%20r%3D%2218%22%20fill%3D%22%230d9488%22%20fill-opacity%3D%22.13%22%20stroke%3D%22%230d9488%22%2F%3E%3Ctext%20x%3D%22120%22%20y%3D%2265%22%20font-size%3D%2213%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3E3%3C%2Ftext%3E%3C%2Fsvg%3E)

Верхушка: 4

**Min-Heap**

Верхняя половина

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20160%2095%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cpath%20d%3D%22M80%2023%20L40%2060%20M80%2023%20L120%2060%22%20stroke%3D%22%2364748b%22%20stroke-width%3D%221.5%22%2F%3E%3Ccircle%20cx%3D%2280%22%20cy%3D%2223%22%20r%3D%2218%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%2280%22%20y%3D%2228%22%20font-size%3D%2213%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3E6%3C%2Ftext%3E%3Ccircle%20cx%3D%2240%22%20cy%3D%2260%22%20r%3D%2218%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%2240%22%20y%3D%2265%22%20font-size%3D%2213%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3E9%3C%2Ftext%3E%3Ccircle%20cx%3D%22120%22%20cy%3D%2260%22%20r%3D%2218%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22120%22%20y%3D%2265%22%20font-size%3D%2213%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3E8%3C%2Ftext%3E%3C%2Fsvg%3E)

Верхушка: 6

Медиана = (4 + 6) / 2 = 5

- Max-Heap хранит меньшую половину чисел.

- Min-Heap хранит большую половину.

- Размеры отличаются максимум на 1.

- Все элементы нижней половины не больше элементов верхней.

- Медиана определяется по вершинам куч.

**Сложность:**

- Вставка: `O(log N)`.

- Получение медианы: `O(1)`.

- Память: `O(N)`.

**Senior-level нюансы:**

- Для бесконечного потока память будет постоянно расти.

- Если нужна медиана только за последние 5 минут, требуется Sliding Window с удалением устаревших элементов.

- Стандартный Heap плохо поддерживает удаление произвольного элемента; можно применить lazy deletion.

- Для приблизительных квантилей подходят t-digest или KLL Sketch.

---

## 13. Наиболее часто используемые ключи Redis

**Основные подходы:** Frequency Counting, LFU, Heavy Hitters, Sampling.

- Точный подсчёт обращений к каждому ключу требует дополнительного состояния и операций.

- Redis поддерживает LFU-механизм со счётчиками приблизительной частоты обращений при соответствующей eviction policy.

- Count-Min Sketch позволяет оценивать частоты с ограниченной памятью.

- Top-K/Space-Saving-подобные структуры позволяют выявлять кандидатов на наиболее часто используемые ключи.

- Можно собирать статистику на уровне API, proxy или клиента Redis.

**Senior-level нюансы:**

- Hot Key может перегрузить отдельный Redis instance или shard.

- Redis Cluster распределяет ключи по hash slots, но не умеет автоматически делить один hot key между узлами.

- Replication может помочь распределить read traffic.

- Local caching может уменьшить нагрузку на Redis.

- `MONITOR` создаёт существенные накладные расходы и не подходит для постоянного мониторинга под высокой нагрузкой.

**Главное отличие:** количество обращений к ключу — не то же самое, что размер ключа или объём памяти, который он занимает.

---

## 14. Распределение пользователей между серверами с минимальным перемещением

**Алгоритм:** Consistent Hashing.

- Серверы размещаются на логическом hash-ring.

- Пользователь хешируется в точку на кольце.

- Назначается сервер, следующий по кольцу.

- При добавлении сервера перераспределяется только часть пользователей.

- Virtual Nodes позволяют распределять нагрузку равномернее.

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%20236%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Ccircle%20cx%3D%22170%22%20cy%3D%22112%22%20r%3D%2279%22%20fill%3D%22none%22%20stroke%3D%22%2364748b%22%20stroke-opacity%3D%22.5%22%20stroke-width%3D%223%22%2F%3E%3Cpath%20d%3D%22M170%2033%20A79%2079%200%200%201%20249%20112%22%20fill%3D%22none%22%20stroke%3D%22%230d9488%22%20stroke-width%3D%224%22%2F%3E%3Ccircle%20cx%3D%22170%22%20cy%3D%2233%22%20r%3D%2217%22%20fill%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%2237%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20font-weight%3D%22600%22%20fill%3D%22%23ffffff%22%3EA%3C%2Ftext%3E%3Ccircle%20cx%3D%22249%22%20cy%3D%22112%22%20r%3D%2217%22%20fill%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22249%22%20y%3D%22116%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20font-weight%3D%22600%22%20fill%3D%22%23ffffff%22%3EB%3C%2Ftext%3E%3Ccircle%20cx%3D%22170%22%20cy%3D%22191%22%20r%3D%2217%22%20fill%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22195%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20font-weight%3D%22600%22%20fill%3D%22%23ffffff%22%3EC%3C%2Ftext%3E%3Ccircle%20cx%3D%2291%22%20cy%3D%22112%22%20r%3D%2217%22%20fill%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%2291%22%20y%3D%22116%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20font-weight%3D%22600%22%20fill%3D%22%23ffffff%22%3ED%3C%2Ftext%3E%3Ccircle%20cx%3D%22225%22%20cy%3D%2256%22%20r%3D%2221%22%20fill%3D%22%230d9488%22%2F%3E%3Ctext%20x%3D%22225%22%20y%3D%2260%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20font-weight%3D%22600%22%20fill%3D%22%23ffffff%22%3ENEW%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%22104%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20font-weight%3D%22600%22%20fill%3D%22currentColor%22%3EHash%20Ring%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%22122%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22%230d9488%22%3ENew%20server%20added%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%22226%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E%D0%92%D1%8B%D0%B4%D0%B5%D0%BB%D0%B5%D0%BD%D0%BD%D1%8B%D0%B9%20%D1%81%D0%B5%D0%B3%D0%BC%D0%B5%D0%BD%D1%82%20%D0%BF%D0%B5%D1%80%D0%B5%D1%80%D0%B0%D1%81%D0%BF%D1%80%D0%B5%D0%B4%D0%B5%D0%BB%D1%8F%D0%B5%D1%82%D1%81%D1%8F%3C%2Ftext%3E%3C%2Fsvg%3E)

**Сложность:**

- Поиск сервера: `O(log M)` при бинарном поиске по отсортированным позициям кольца.

- M — число виртуальных узлов.

- При добавлении одного сервера в равномерно распределённый кластер ожидаемая доля перемещаемых ключей примерно `1 / (N + 1)`.

**Senior-level нюансы:**

- Virtual Nodes уменьшают неравномерность распределения.

- Weighted hashing позволяет учитывать разную производительность серверов.

- Нужно учитывать отказ серверов, replication и rebalancing.

- Hot users могут создавать hotspots даже при равномерном hashing.

- Альтернатива — Rendezvous Hashing, который выбирает сервер по максимальному hash score.

---

## 15. Скользящие метрики за последние 5 минут

**Алгоритмы:** Sliding Window, Ring Buffer, Bucketing.

- Делим пятиминутное окно на временные buckets, например по 1 секунде.

- Получаем 300 buckets.

- В каждый bucket записываем количество событий или сумму значений.

- По истечении окна старые buckets переиспользуются.

- Ring Buffer позволяет делать это без постоянных выделений памяти.

**Сложность:**

- Запись события в bucket: `O(1)`.

- Чтение полного агрегата: `O(B)` при суммировании всех buckets, где B — их количество.

- Можно поддерживать running sum и получить `O(1)` на чтение, корректно вычитая истёкшие buckets.

**Senior-level нюансы:**

- Нужна явная временная семантика: processing time vs event time.

- Late-arriving events могут менять уже обработанные интервалы.

- Sliding Window и Tumbling Window имеют разную семантику.

- Нельзя корректно вычислить глобальный P95 простым усреднением P95 отдельных buckets.

- Для распределённых метрик полезны mergeable histograms.

- В многопоточной реализации важно избегать contention на общих counters.

Практический пример: rolling RPS, error rate, average latency за последние 5 минут.

---

## 16. Обработка файла, который не помещается в RAM

**Алгоритмы:** Streaming, Chunk Processing, External Merge Sort.

**Streaming:**

- Читаем файл по частям.

- Обрабатываем каждую часть без загрузки всего файла.

- Для агрегирования поддерживаем небольшое состояние.

**External Merge Sort:**

1. Читаем часть файла, помещающуюся в память.

2. Сортируем её.

3. Записываем отсортированный chunk во временный файл.

4. Повторяем для всего файла.

5. Объединяем отсортированные chunks через K-way Merge.

**Сложность:**

- CPU для внешней сортировки обычно `O(N log N)` в модели сравнений.

- Дополнительная RAM ограничивается размером chunk и буферов слияния.

- Производительность сильно зависит от количества дисковых операций и проходов по данным.

**Senior-level нюансы:**

- Для больших файлов часто bottleneck — Disk I/O, а не CPU.

- `FileStream`, `StreamReader`, `System.IO.Pipelines` позволяют обрабатывать данные потоково.

- `ArrayPool<byte>` помогает уменьшить количество аллокаций.

- Чрезмерный parallelism может ухудшить I/O throughput.

- Нужно корректно обрабатывать записи, разделённые границами chunks.

- Важны cleanup временных файлов, cancellation и recovery после сбоя.

---

## Что особенно важно на Senior-интервью

Для каждой из этих 16 задач стоит уметь ответить на пять вопросов:

| Область | Что ожидается от Senior |
| --- | --- |
| **Algorithm selection** | Почему выбран именно этот алгоритм и какие есть альтернативы? |
| **Complexity** | Какова временная и пространственная сложность? Что происходит при увеличении N в 100 раз? |
| **Memory constraints** | Можно ли решить задачу потоково? Что делать, если данные не помещаются в RAM? |
| **Concurrency & Distribution** | Как алгоритм работает при нескольких потоках, экземплярах сервиса или серверах? |
| **Production trade-offs** | Что происходит при отказах, перегрузке, неравномерных данных и изменении требований? |

На собеседованиях Senior .NET Developer важно дополнительно уметь связывать выбор алгоритма с конкретными особенностями .NET: GC pressure, стоимостью аллокаций, `ThreadPool`, `Span<T>`, `ArrayPool<T>`, concurrent collections и профилированием.

Главный принцип: **асимптотически оптимальный алгоритм не всегда оказывается самым быстрым или наиболее подходящим для конкретной production-системы.**
