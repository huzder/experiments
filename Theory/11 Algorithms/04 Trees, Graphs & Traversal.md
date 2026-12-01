# Trees, Graphs & Traversal

- Binary Trees / Binary Search Trees.

- Balanced Trees: AVL / Red-Black Trees.

- B-Trees / B+ Trees.

- Tries / Prefix Trees.

- Graph representation: adjacency list vs matrix.

- DFS / BFS.

- Topological Sorting.

- Cycle Detection.

- Shortest Path: Dijkstra / A*.

- Union-Find / Disjoint Set.

- Connected Components.

- Dependency Graphs.

---

# Trees, Graphs & Traversal — подготовка к Senior .NET Interview

Основные концепции, внутренние механизмы, алгоритмическая сложность, практическое применение и нюансы, которые часто проверяют на технических собеседованиях.

## 1. Binary Trees / Binary Search Trees

**Binary Tree (бинарное дерево)** — иерархическая структура данных, в которой каждый узел имеет не более двух дочерних узлов: `left` и `right`.

**Binary Search Tree (BST)** — бинарное дерево с дополнительным инвариантом:

- Все ключи в левом поддереве меньше ключа текущего узла.

- Все ключи в правом поддереве больше текущего узла.

- Оба поддерева также удовлетворяют свойствам BST.

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%20210%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cline%20x1%3D%22170%22%20y1%3D%2235%22%20x2%3D%2285%22%20y2%3D%2290%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.6%22%20opacity%3D%22.42%22%2F%3E%3Cline%20x1%3D%22170%22%20y1%3D%2235%22%20x2%3D%22255%22%20y2%3D%2290%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.6%22%20opacity%3D%22.42%22%2F%3E%3Cline%20x1%3D%2285%22%20y1%3D%2290%22%20x2%3D%2243%22%20y2%3D%22155%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.6%22%20opacity%3D%22.42%22%2F%3E%3Cline%20x1%3D%2285%22%20y1%3D%2290%22%20x2%3D%22128%22%20y2%3D%22155%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.6%22%20opacity%3D%22.42%22%2F%3E%3Cline%20x1%3D%22255%22%20y1%3D%2290%22%20x2%3D%22212%22%20y2%3D%22155%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.6%22%20opacity%3D%22.42%22%2F%3E%3Cline%20x1%3D%22255%22%20y1%3D%2290%22%20x2%3D%22298%22%20y2%3D%22155%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.6%22%20opacity%3D%22.42%22%2F%3E%3Ccircle%20cx%3D%22170%22%20cy%3D%2235%22%20r%3D%2222%22%20fill%3D%22%23d9e9f7%22%20stroke%3D%22%23417fac%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%2240%22%20text-anchor%3D%22middle%22%20font-size%3D%2216%22%20font-weight%3D%22600%22%20fill%3D%22%23163c5b%22%3E8%3C%2Ftext%3E%3Ccircle%20cx%3D%2285%22%20cy%3D%2290%22%20r%3D%2222%22%20fill%3D%22%23d9e9f7%22%20stroke%3D%22%23417fac%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%2285%22%20y%3D%2295%22%20text-anchor%3D%22middle%22%20font-size%3D%2216%22%20font-weight%3D%22600%22%20fill%3D%22%23163c5b%22%3E4%3C%2Ftext%3E%3Ccircle%20cx%3D%22255%22%20cy%3D%2290%22%20r%3D%2222%22%20fill%3D%22%23d9e9f7%22%20stroke%3D%22%23417fac%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%22255%22%20y%3D%2295%22%20text-anchor%3D%22middle%22%20font-size%3D%2216%22%20font-weight%3D%22600%22%20fill%3D%22%23163c5b%22%3E12%3C%2Ftext%3E%3Ccircle%20cx%3D%2243%22%20cy%3D%22155%22%20r%3D%2222%22%20fill%3D%22%23d9e9f7%22%20stroke%3D%22%23417fac%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%2243%22%20y%3D%22160%22%20text-anchor%3D%22middle%22%20font-size%3D%2216%22%20font-weight%3D%22600%22%20fill%3D%22%23163c5b%22%3E2%3C%2Ftext%3E%3Ccircle%20cx%3D%22128%22%20cy%3D%22155%22%20r%3D%2222%22%20fill%3D%22%23d9e9f7%22%20stroke%3D%22%23417fac%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%22128%22%20y%3D%22160%22%20text-anchor%3D%22middle%22%20font-size%3D%2216%22%20font-weight%3D%22600%22%20fill%3D%22%23163c5b%22%3E6%3C%2Ftext%3E%3Ccircle%20cx%3D%22212%22%20cy%3D%22155%22%20r%3D%2222%22%20fill%3D%22%23d9e9f7%22%20stroke%3D%22%23417fac%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%22212%22%20y%3D%22160%22%20text-anchor%3D%22middle%22%20font-size%3D%2216%22%20font-weight%3D%22600%22%20fill%3D%22%23163c5b%22%3E10%3C%2Ftext%3E%3Ccircle%20cx%3D%22298%22%20cy%3D%22155%22%20r%3D%2222%22%20fill%3D%22%23d9e9f7%22%20stroke%3D%22%23417fac%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%22298%22%20y%3D%22160%22%20text-anchor%3D%22middle%22%20font-size%3D%2216%22%20font-weight%3D%22600%22%20fill%3D%22%23163c5b%22%3E14%3C%2Ftext%3E%3C%2Fsvg%3E)Пример Binary Search Tree

**Сложность операций BST:**

| Операция | Сбалансированное | В худшем случае |
| --- | --- | --- |
| Search | O(log n) | O(n) |
| Insert | O(log n) | O(n) |
| Delete | O(log n) | O(n) |
| Min / Max | O(log n) | O(n) |

Ключевые моменты:

- Сложность определяется высотой дерева `h`: операции выполняются за O(h).

- Обычное BST не гарантирует балансировки. При последовательной вставке отсортированных значений может превратиться в связный список.

- In-order traversal (`left → root → right`) выдаёт элементы BST в отсортированном порядке.

- Удаление узла с двумя детьми обычно выполняется через замену на in-order successor или predecessor.

**На собеседовании:** почему BST не гарантирует O(log n)? Потому что его высота в худшем случае может достигнуть O(n).

## 2. Balanced Trees: AVL / Red-Black Trees

Самобалансирующиеся BST поддерживают высоту O(log n), выполняя rotations после изменений структуры.

**AVL Tree**

- Для каждого узла разность высот поддеревьев не превышает 1.

- Более строгая балансировка.

- Поиск обычно быстрее за счёт меньшей высоты.

- При модификациях может потребовать больше вращений, чем Red-Black Tree.

**Red-Black Tree**

- Узлы имеют цвет Red/Black.

- Корень чёрный.

- Красный узел не имеет красных детей.

- Все пути от узла до NIL-листьев содержат одинаковое число чёрных узлов.

- Балансировка менее строгая.

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20320%20142%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cline%20x1%3D%22160%22%20y1%3D%2230%22%20x2%3D%2292%22%20y2%3D%2295%22%20stroke%3D%22currentColor%22%20stroke-width%3D%222%22%20opacity%3D%22.5%22%2F%3E%3Cline%20x1%3D%22160%22%20y1%3D%2230%22%20x2%3D%22228%22%20y2%3D%2295%22%20stroke%3D%22currentColor%22%20stroke-width%3D%222%22%20opacity%3D%22.5%22%2F%3E%3Ccircle%20cx%3D%22160%22%20cy%3D%2230%22%20r%3D%2225%22%20fill%3D%22%23252c35%22%2F%3E%3Ctext%20x%3D%22160%22%20y%3D%2235%22%20font-size%3D%2216%22%20fill%3D%22white%22%20text-anchor%3D%22middle%22%3E20%3C%2Ftext%3E%3Ccircle%20cx%3D%2292%22%20cy%3D%2295%22%20r%3D%2225%22%20fill%3D%22%23c94e4e%22%2F%3E%3Ctext%20x%3D%2292%22%20y%3D%22100%22%20font-size%3D%2216%22%20fill%3D%22white%22%20text-anchor%3D%22middle%22%3E10%3C%2Ftext%3E%3Ccircle%20cx%3D%22228%22%20cy%3D%2295%22%20r%3D%2225%22%20fill%3D%22%23c94e4e%22%2F%3E%3Ctext%20x%3D%22228%22%20y%3D%22100%22%20font-size%3D%2216%22%20fill%3D%22white%22%20text-anchor%3D%22middle%22%3E30%3C%2Ftext%3E%3C%2Fsvg%3E)Фрагмент Red-Black Tree

**Основные операции обоих деревьев:** Search, Insert, Delete — O(log n).

Вращения бывают left rotation и right rotation. Они изменяют структуру дерева, сохраняя порядок ключей BST.

**На собеседовании:** AVL предпочтительнее для read-heavy сценариев, если важен быстрый поиск, а Red-Black Tree часто удобнее при интенсивных изменениях. Это ориентир, а не универсальное правило.

В .NET `SortedDictionary<TKey,TValue>` и `SortedSet<T>` используют сбалансированные деревья (Red-Black Tree).

## 3. B-Trees / B+ Trees

**B-Tree** — сбалансированное многоходовое дерево поиска, в котором узел хранит несколько ключей и может иметь много дочерних узлов.

В отличие от бинарных деревьев, B-Trees предназначены в том числе для эффективной работы с блочными устройствами хранения.

**Основные свойства:**

- Каждый узел содержит несколько отсортированных ключей.

- Все листья расположены на одной глубине.

- Узлы имеют ограничения на минимальное и максимальное количество ключей.

- Insert/Delete поддерживают инварианты через split, merge и перераспределение ключей.

- Высота — O(log n), причём благодаря большому branching factor уровней обычно мало.

**B-Tree vs B+ Tree:**

|  | B-Tree | B+ Tree |
| --- | --- | --- |
| Данные | Могут находиться во внутренних и листовых узлах | Обычно только в листьях |
| Внутренние узлы | Ключи и связанные данные | Ключи для навигации |
| Range queries | Эффективны | Особенно эффективны |
| Связность листьев | Не обязательна | Обычно связный список |

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%20183%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%22133%22%20y%3D%227%22%20width%3D%2274%22%20height%3D%2234%22%20rx%3D%225%22%20fill%3D%22%23d6e6f6%22%20stroke%3D%22%235b8bb6%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%2229%22%20font-size%3D%2213%22%20fill%3D%22%231f4667%22%20text-anchor%3D%22middle%22%3E20%20%7C%2040%3C%2Ftext%3E%3Cline%20x1%3D%22170%22%20y1%3D%2241%22%20x2%3D%2249%22%20y2%3D%2286%22%20stroke%3D%22currentColor%22%20opacity%3D%22.45%22%2F%3E%3Cline%20x1%3D%22170%22%20y1%3D%2241%22%20x2%3D%22170%22%20y2%3D%2286%22%20stroke%3D%22currentColor%22%20opacity%3D%22.45%22%2F%3E%3Cline%20x1%3D%22170%22%20y1%3D%2241%22%20x2%3D%22291%22%20y2%3D%2286%22%20stroke%3D%22currentColor%22%20opacity%3D%22.45%22%2F%3E%3Crect%20x%3D%225%22%20y%3D%2286%22%20width%3D%2292%22%20height%3D%2235%22%20rx%3D%225%22%20fill%3D%22%23ddede3%22%20stroke%3D%22%23599476%22%2F%3E%3Ctext%20x%3D%2251%22%20y%3D%22108%22%20font-size%3D%2212%22%20fill%3D%22%2325563b%22%20text-anchor%3D%22middle%22%3E5%20%7C%2010%20%7C%2015%3C%2Ftext%3E%3Crect%20x%3D%22124%22%20y%3D%2286%22%20width%3D%2292%22%20height%3D%2235%22%20rx%3D%225%22%20fill%3D%22%23ddede3%22%20stroke%3D%22%23599476%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22108%22%20font-size%3D%2212%22%20fill%3D%22%2325563b%22%20text-anchor%3D%22middle%22%3E20%20%7C%2025%20%7C%2030%3C%2Ftext%3E%3Crect%20x%3D%22243%22%20y%3D%2286%22%20width%3D%2292%22%20height%3D%2235%22%20rx%3D%225%22%20fill%3D%22%23ddede3%22%20stroke%3D%22%23599476%22%2F%3E%3Ctext%20x%3D%22289%22%20y%3D%22108%22%20font-size%3D%2212%22%20fill%3D%22%2325563b%22%20text-anchor%3D%22middle%22%3E40%20%7C%2050%20%7C%2060%3C%2Ftext%3E%3Cpath%20d%3D%22M97%20103%20H123%20M216%20103%20H242%22%20stroke%3D%22%23328466%22%20stroke-width%3D%222%22%20fill%3D%22none%22%2F%3E%3Cpath%20d%3D%22M117%2098%20L123%20103%20L117%20108%20M236%2098%20L242%20103%20L236%20108%22%20stroke%3D%22%23328466%22%20stroke-width%3D%222%22%20fill%3D%22none%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22151%22%20font-size%3D%2212%22%20fill%3D%22currentColor%22%20opacity%3D%22.7%22%20text-anchor%3D%22middle%22%3E%D0%A1%D0%B2%D1%8F%D0%B7%D0%B0%D0%BD%D0%BD%D1%8B%D0%B5%20%D0%BB%D0%B8%D1%81%D1%82%D0%BE%D0%B2%D1%8B%D0%B5%20%D1%83%D0%B7%D0%BB%D1%8B%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%22168%22%20font-size%3D%2212%22%20fill%3D%22currentColor%22%20opacity%3D%22.7%22%20text-anchor%3D%22middle%22%3E%D0%AD%D1%84%D1%84%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%BD%D1%8B%D0%B9%20%D0%BF%D0%BE%D1%81%D0%BB%D0%B5%D0%B4%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9%20%D0%BE%D0%B1%D1%85%D0%BE%D0%B4%3C%2Ftext%3E%3C%2Fsvg%3E)Упрощённая схема B+ Tree

**Практика:** индексы в реляционных СУБД, файловые системы, storage engines.

В PostgreSQL обычные B-Tree индексы используют реализацию B-Tree с хранением индексных записей в листовых страницах.

**На собеседовании:** почему B-Tree эффективнее обычного BST для СУБД? Большой branching factor уменьшает высоту и число обращений к страницам хранения.

## 4. Tries / Prefix Trees

**Trie** — дерево для хранения последовательностей, чаще всего строк, в котором путь от корня соответствует префиксу.

Каждое ребро или узел представляет символ либо часть последовательности.

Основные тезисы:

- Поиск, вставка и удаление — O(L), где L — длина ключа, при условии эффективного доступа к дочерним узлам.

- Время поиска не зависит напрямую от количества ключей.

- Общие префиксы хранятся совместно.

- Может потреблять много памяти из-за множества узлов и ссылок.

- Часто используется compressed trie / radix tree, где последовательности символов объединяются.

**Применение:** autocomplete, prefix matching, routing, словари, IP routing (binary/radix trie).

**На собеседовании:** Trie vs HashMap? HashMap подходит для exact match, Trie удобнее для поиска всех ключей по префиксу.

## 5. Graph Representation: Adjacency List vs Matrix

Граф состоит из вершин (`V`) и рёбер (`E`). Бывает directed/undirected, weighted/unweighted.

Два основных способа представления:

**Adjacency List**

Обычный текст`A → [B, C]
B → [A, D]
C → [A]
D → [B]`

Память: O(V + E).

Подходит для sparse graphs.

**Adjacency Matrix**

Обычный текст`   A B C D
A  0 1 1 0
B  1 0 0 1
C  1 0 0 0
D  0 1 0 0`

Память: O(V²).

Подходит для dense graphs.

| Операция | List | Matrix |
| --- | --- | --- |
| Проверка ребра | O(degree) | O(1) |
| Перебор соседей | O(degree) | O(V) |
| Добавление ребра | O(1)* | O(1) |
| Память | O(V + E) | O(V²) |

* При добавлении без проверки дубликатов и при подходящей реализации списка.

В C# типичное представление — `Dictionary<int, List<int>>` или `List<int>[]`.

**На собеседовании:** почему DFS/BFS с adjacency matrix имеют сложность O(V²), а с adjacency list — O(V + E)? Потому что с матрицей для нахождения соседей каждой вершины просматривается целая строка.

## 6. DFS / BFS

Оба алгоритма обходят граф и могут использоваться для поиска, проверки достижимости и анализа компонентов связности.

**DFS — Depth-First Search**

Идёт в глубину до тупика, затем возвращается назад.

Реализация: recursion или explicit stack.

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20150%20130%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cline%20x1%3D%2275%22%20y1%3D%2217%22%20x2%3D%2238%22%20y2%3D%2257%22%20stroke%3D%22currentColor%22%20opacity%3D%22.4%22%2F%3E%3Cline%20x1%3D%2275%22%20y1%3D%2217%22%20x2%3D%22114%22%20y2%3D%2257%22%20stroke%3D%22currentColor%22%20opacity%3D%22.4%22%2F%3E%3Cline%20x1%3D%2238%22%20y1%3D%2257%22%20x2%3D%2220%22%20y2%3D%22101%22%20stroke%3D%22currentColor%22%20opacity%3D%22.4%22%2F%3E%3Cline%20x1%3D%2238%22%20y1%3D%2257%22%20x2%3D%2258%22%20y2%3D%22101%22%20stroke%3D%22currentColor%22%20opacity%3D%22.4%22%2F%3E%3Cline%20x1%3D%22114%22%20y1%3D%2257%22%20x2%3D%2296%22%20y2%3D%22101%22%20stroke%3D%22currentColor%22%20opacity%3D%22.4%22%2F%3E%3Cline%20x1%3D%22114%22%20y1%3D%2257%22%20x2%3D%22135%22%20y2%3D%22101%22%20stroke%3D%22currentColor%22%20opacity%3D%22.4%22%2F%3E%3Ccircle%20cx%3D%2275%22%20cy%3D%2217%22%20r%3D%2216%22%20fill%3D%22%23d6e6f6%22%20stroke%3D%22%235386b7%22%2F%3E%3Ctext%20x%3D%2275%22%20y%3D%2221%22%20fill%3D%22%231d4a71%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%3E1%3C%2Ftext%3E%3Ccircle%20cx%3D%2238%22%20cy%3D%2257%22%20r%3D%2216%22%20fill%3D%22%23d6e6f6%22%20stroke%3D%22%235386b7%22%2F%3E%3Ctext%20x%3D%2238%22%20y%3D%2261%22%20fill%3D%22%231d4a71%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%3E2%3C%2Ftext%3E%3Ccircle%20cx%3D%2220%22%20cy%3D%22101%22%20r%3D%2216%22%20fill%3D%22%23d6e6f6%22%20stroke%3D%22%235386b7%22%2F%3E%3Ctext%20x%3D%2220%22%20y%3D%22105%22%20fill%3D%22%231d4a71%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%3E3%3C%2Ftext%3E%3Ccircle%20cx%3D%2258%22%20cy%3D%22101%22%20r%3D%2216%22%20fill%3D%22%23d6e6f6%22%20stroke%3D%22%235386b7%22%2F%3E%3Ctext%20x%3D%2258%22%20y%3D%22105%22%20fill%3D%22%231d4a71%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%3E4%3C%2Ftext%3E%3Ccircle%20cx%3D%22114%22%20cy%3D%2257%22%20r%3D%2216%22%20fill%3D%22%23d6e6f6%22%20stroke%3D%22%235386b7%22%2F%3E%3Ctext%20x%3D%22114%22%20y%3D%2261%22%20fill%3D%22%231d4a71%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%3E5%3C%2Ftext%3E%3Ccircle%20cx%3D%2296%22%20cy%3D%22101%22%20r%3D%2216%22%20fill%3D%22%23d6e6f6%22%20stroke%3D%22%235386b7%22%2F%3E%3Ctext%20x%3D%2296%22%20y%3D%22105%22%20fill%3D%22%231d4a71%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%3E6%3C%2Ftext%3E%3Ccircle%20cx%3D%22135%22%20cy%3D%22101%22%20r%3D%2216%22%20fill%3D%22%23d6e6f6%22%20stroke%3D%22%235386b7%22%2F%3E%3Ctext%20x%3D%22135%22%20y%3D%22105%22%20fill%3D%22%231d4a71%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%3E7%3C%2Ftext%3E%3C%2Fsvg%3E)Порядок DFS: 1, 2, 3, 4, 5, 6, 7

**BFS — Breadth-First Search**

Обходит граф по уровням.

Реализация: Queue.

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20150%20130%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cline%20x1%3D%2275%22%20y1%3D%2217%22%20x2%3D%2238%22%20y2%3D%2257%22%20stroke%3D%22currentColor%22%20opacity%3D%22.4%22%2F%3E%3Cline%20x1%3D%2275%22%20y1%3D%2217%22%20x2%3D%22114%22%20y2%3D%2257%22%20stroke%3D%22currentColor%22%20opacity%3D%22.4%22%2F%3E%3Cline%20x1%3D%2238%22%20y1%3D%2257%22%20x2%3D%2220%22%20y2%3D%22101%22%20stroke%3D%22currentColor%22%20opacity%3D%22.4%22%2F%3E%3Cline%20x1%3D%2238%22%20y1%3D%2257%22%20x2%3D%2258%22%20y2%3D%22101%22%20stroke%3D%22currentColor%22%20opacity%3D%22.4%22%2F%3E%3Cline%20x1%3D%22114%22%20y1%3D%2257%22%20x2%3D%2296%22%20y2%3D%22101%22%20stroke%3D%22currentColor%22%20opacity%3D%22.4%22%2F%3E%3Cline%20x1%3D%22114%22%20y1%3D%2257%22%20x2%3D%22135%22%20y2%3D%22101%22%20stroke%3D%22currentColor%22%20opacity%3D%22.4%22%2F%3E%3Ccircle%20cx%3D%2275%22%20cy%3D%2217%22%20r%3D%2216%22%20fill%3D%22%23dcefe4%22%20stroke%3D%22%23559c78%22%2F%3E%3Ctext%20x%3D%2275%22%20y%3D%2221%22%20fill%3D%22%2323613f%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%3E1%3C%2Ftext%3E%3Ccircle%20cx%3D%2238%22%20cy%3D%2257%22%20r%3D%2216%22%20fill%3D%22%23dcefe4%22%20stroke%3D%22%23559c78%22%2F%3E%3Ctext%20x%3D%2238%22%20y%3D%2261%22%20fill%3D%22%2323613f%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%3E2%3C%2Ftext%3E%3Ccircle%20cx%3D%22114%22%20cy%3D%2257%22%20r%3D%2216%22%20fill%3D%22%23dcefe4%22%20stroke%3D%22%23559c78%22%2F%3E%3Ctext%20x%3D%22114%22%20y%3D%2261%22%20fill%3D%22%2323613f%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%3E3%3C%2Ftext%3E%3Ccircle%20cx%3D%2220%22%20cy%3D%22101%22%20r%3D%2216%22%20fill%3D%22%23dcefe4%22%20stroke%3D%22%23559c78%22%2F%3E%3Ctext%20x%3D%2220%22%20y%3D%22105%22%20fill%3D%22%2323613f%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%3E4%3C%2Ftext%3E%3Ccircle%20cx%3D%2258%22%20cy%3D%22101%22%20r%3D%2216%22%20fill%3D%22%23dcefe4%22%20stroke%3D%22%23559c78%22%2F%3E%3Ctext%20x%3D%2258%22%20y%3D%22105%22%20fill%3D%22%2323613f%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%3E5%3C%2Ftext%3E%3Ccircle%20cx%3D%2296%22%20cy%3D%22101%22%20r%3D%2216%22%20fill%3D%22%23dcefe4%22%20stroke%3D%22%23559c78%22%2F%3E%3Ctext%20x%3D%2296%22%20y%3D%22105%22%20fill%3D%22%2323613f%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%3E6%3C%2Ftext%3E%3Ccircle%20cx%3D%22135%22%20cy%3D%22101%22%20r%3D%2216%22%20fill%3D%22%23dcefe4%22%20stroke%3D%22%23559c78%22%2F%3E%3Ctext%20x%3D%22135%22%20y%3D%22105%22%20fill%3D%22%2323613f%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%3E7%3C%2Ftext%3E%3C%2Fsvg%3E)Порядок BFS: 1, 2, 3, 4, 5, 6, 7

**Сложность обоих алгоритмов:** O(V + E) времени, O(V) дополнительной памяти в худшем случае.

Основные различия:

- DFS удобен для cycle detection, topological sorting, backtracking.

- BFS находит кратчайший путь по количеству рёбер в невзвешенном графе.

- DFS не гарантирует кратчайший путь.

- В обоих алгоритмах нужно отслеживать посещённые вершины, иначе на циклическом графе можно получить бесконечный обход.

**На собеседовании:** почему BFS находит кратчайший путь? Потому что рассматривает вершины в порядке неубывания расстояния от начальной вершины, измеренного числом рёбер.

## 7. Topological Sorting

**Topological Sorting** — линейное упорядочивание вершин направленного ациклического графа (DAG), при котором каждое ребро `A → B` означает, что A располагается раньше B.

Например:

Обычный текст`Compile → Test → Package → Deploy`

Два основных алгоритма:

- **Kahn's Algorithm:** вычисляем indegree каждой вершины, добавляем вершины с `indegree = 0` в очередь, последовательно удаляем их и уменьшаем indegree соседей.

- **DFS-based:** обходим граф в глубину, добавляем вершины в результат после завершения всех потомков и обращаем порядок.

Сложность обоих — O(V + E).

Важные нюансы:

- Топологическая сортировка возможна только для DAG.

- Для одного графа может существовать несколько корректных порядков.

- Если алгоритм Кана обработал меньше V вершин, в графе есть цикл.

**Практика:** build systems, CI/CD pipelines, dependency injection, task scheduling.

**На собеседовании:** как гарантировать порядок выполнения задач с зависимостями? Построить DAG и использовать topological sort.

## 8. Cycle Detection

**Cycle Detection** — проверка наличия циклов в графе.

Для разных типов графов используются разные алгоритмы.

| Тип графа | Алгоритм |
| --- | --- |
| Undirected | DFS с отслеживанием parent |
| Undirected | Union-Find |
| Directed | DFS с 3 цветами |
| Directed | Kahn's Algorithm |

**DFS с тремя цветами:**

- White — вершина ещё не посещена.

- Gray — находится в текущем стеке DFS.

- Black — полностью обработана.

Если при обходе направленного графа встречаем ребро в Gray-вершину, найден цикл.

Для undirected graph обычного `visited` недостаточно: возвращение к родительской вершине само по себе не является циклом.

Сложность DFS cycle detection — O(V + E).

**Практика:** циклические зависимости модулей, задачи сборки, workflow engines, анализ dependency graph.

**На собеседовании:** почему нельзя определять цикл в directed graph только по `visited`? Потому что ребро в уже обработанную вершину не обязательно образует цикл. Нужно отличать завершённые вершины от находящихся в текущем пути DFS.

## 9. Shortest Path: Dijkstra / A*

### Dijkstra's Algorithm

Находит кратчайшие пути от исходной вершины до остальных в графе с неотрицательными весами рёбер.

Основная идея:

- Начальное расстояние до source равно 0, до остальных — бесконечность.

- Выбираем необработанную вершину с минимальным текущим расстоянием.

- Для соседей выполняем relaxation: если путь через текущую вершину короче, обновляем расстояние.

- Повторяем.

С priority queue сложность типичной реализации — O((V + E) log V).

**Ограничение:** отрицательные веса не допускаются для стандартного алгоритма Дейкстры. Для таких графов можно использовать Bellman-Ford.

### A* Algorithm

Использует эвристическую оценку расстояния до цели, чтобы направлять поиск в перспективные области.

Приоритет вершины:

$$
f(n)=g(n)+h(n)
$$

Где:

- `g(n)` — стоимость известного пути от source до n.

- `h(n)` — эвристическая оценка оставшейся стоимости до goal.

- `f(n)` — оценка полной стоимости пути через n.

Чтобы гарантировать оптимальность при стандартных условиях поиска, эвристика должна быть admissible (не переоценивать действительную оставшуюся стоимость); consistency дополнительно упрощает корректную обработку вершин.

Если `h(n) = 0`, A* фактически превращается в алгоритм Дейкстры.

**Применение:** навигация, игровые движки, pathfinding.

**На собеседовании:** чем A* отличается от Dijkstra? Dijkstra выбирает по известной стоимости пути, A* дополнительно использует эвристику до цели.

## 10. Union-Find / Disjoint Set

**Disjoint Set Union (DSU)** — структура данных для управления множествами непересекающихся элементов.

Поддерживает две основные операции:

- `Find(x)` — определить представителя множества, которому принадлежит x.

- `Union(a, b)` — объединить множества, содержащие a и b.

Две ключевые оптимизации:

**Path Compression:** при `Find` посещённые вершины перенаправляются ближе к корню, ускоряя последующие операции.

**Union by Rank / Size:** меньшее дерево присоединяется к большему, чтобы ограничивать высоту.

С обеими оптимизациями амортизированная сложность одной операции — O(α(n)), где α — обратная функция Аккермана, растущая чрезвычайно медленно.

**Применение:** Connected Components, Kruskal's Minimum Spanning Tree, объединение кластеров, определение связности при добавлении рёбер.

**На собеседовании:** DSU эффективно поддерживает добавление рёбер и запросы связности, но стандартная реализация не рассчитана на произвольное удаление рёбер.

## 11. Connected Components

**Connected Component** — максимальное множество вершин неориентированного графа, между которыми существуют пути.

Например:

Обычный текст`A — B — C      D — E      F`

Здесь три компонента связности: `{A,B,C}`, `{D,E}`, `{F}`.

Основные подходы:

- DFS/BFS — обходим каждую ещё не посещённую вершину и собираем компоненту.

- Union-Find — объединяем вершины по существующим рёбрам, затем группируем по представителю.

Сложность DFS/BFS для всех компонентов — O(V + E).

Для directed graphs различают:

- **Strongly Connected Components (SCC):** каждая вершина достижима из любой другой с учётом направления рёбер.

- **Weakly Connected Components:** связность определяется после игнорирования направлений рёбер.

Для SCC применяются алгоритмы Tarjan и Kosaraju, оба имеют сложность O(V + E).

**На собеседовании:** чем отличается connected component от strongly connected component? В directed graph для сильной связности необходима взаимная достижимость вершин.

## 12. Dependency Graphs

**Dependency Graph** — направленный граф, в котором вершины представляют задачи, компоненты или сервисы, а рёбра — зависимости между ними.

Например:

Обычный текст`    Database Migration
           |
           v
       Deploy API
         /   \
        v     v
     Tests   Smoke Checks
        \     /
         v   v
         Release`

Обычно для исполнимого процесса требуется DAG, иначе возникает проблема циклических зависимостей.

Ключевые тезисы:

- Topological Sort определяет допустимый порядок выполнения.

- Cycle Detection выявляет циклические зависимости.

- Независимые ветви графа могут выполняться параллельно.

- Critical Path определяет минимально возможное время завершения всего процесса при заданной длительности задач и отсутствии дополнительных ограничений ресурсов.

- Изменение одной зависимости может повлиять на порядок и степень параллелизма.

**Применение в .NET:** build pipelines, package dependencies, DI container graphs, background jobs, workflow orchestration.

**На собеседовании:** как реализовать планировщик задач с зависимостями? Представить задачи DAG, использовать indegree и очередь готовых задач. После завершения задачи уменьшать indegree её зависимых задач; достигших нуля можно запускать.

---

## Краткая шпаргалка по сложности

| Структура / Алгоритм | Время | Память |
| --- | --- | --- |
| BST Search | O(h), худшее O(n) | O(1) итеративно |
| AVL / Red-Black Search | O(log n) | O(1) итеративно |
| B-Tree Search | O(log n) | Зависит от реализации |
| Trie Search | O(L) | O(L) для итеративного поиска не требуется; O(1) доп. |
| DFS / BFS | O(V + E) | O(V) |
| Topological Sort | O(V + E) | O(V) |
| Cycle Detection (DFS) | O(V + E) | O(V) |
| Dijkstra (Priority Queue) | O((V + E) log V) | O(V + E) |
| Union-Find | O(α(n)) амортизированно | O(n) |
| Connected Components | O(V + E) | O(V) |

Обозначения: V — число вершин, E — число рёбер, h — высота дерева, L — длина ключа, n — количество элементов. Для DFS/BFS и связанных алгоритмов указана сложность при adjacency list. Для Trie дополнительная память самого хранилища зависит от всех сохранённых ключей.

## Что особенно важно для Senior .NET интервью

Помимо определений, стоит уверенно отвечать на следующие вопросы:

1. Почему `Dictionary<TKey,TValue>` обычно даёт O(1) lookup, а `SortedDictionary<TKey,TValue>` — O(log n), и когда второй вариант предпочтительнее?

2. Почему B-Tree используется в системах хранения данных, а обычный BST для этих задач менее эффективен?

3. Как выбирать между BFS, DFS, Dijkstra и A* при поиске пути?

4. Как определить циклические зависимости в DI или системе сборки?

5. Как реализовать планировщик зависимых задач с параллельным выполнением в .NET?

6. Когда Union-Find эффективнее повторяющихся DFS/BFS для задач связности?

7. Какие алгоритмы и структуры данных могут стать причиной высокой сложности по CPU или памяти при росте нагрузки?

**Главный критерий Senior-уровня:** не просто знать алгоритм и его Big O, а понимать, как свойства входных данных, выбранная структура, использование памяти и особенности реализации влияют на реальную производительность.
