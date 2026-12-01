# Heaps, Queues & Streaming Algorithms

- Min Heap / Max Heap.

- Priority Queue.

- Monotonic Queue / Stack.

- Ring Buffer / Circular Buffer.

- Streaming algorithms.

- Online vs Offline algorithms.

- Running Median.

- Sliding Window Maximum.

- Top K в потоковых данных.

- Reservoir Sampling.

- Memory-bounded processing.

- Backpressure и bounded queues.

---

# Heaps, Queues & Streaming Algorithms

Основные тезисы для технического интервью **Senior .NET Developer**: принцип работы, временная сложность, сценарии применения и нюансы реализации.

## 1. Min Heap / Max Heap

**Heap (куча)** — структура данных, обычно реализованная на массиве как полное бинарное дерево, поддерживающее свойство упорядоченности.

- **Min Heap** — каждый родитель меньше либо равен своим потомкам. Минимум находится в корне.

- **Max Heap** — каждый родитель больше либо равен потомкам. Максимум находится в корне.

- Heap не является полностью отсортированной структурой. Гарантируется только отношение родителя к потомкам.

Min Heap

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20240%20152%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cline%20x1%3D%22120%22%20y1%3D%2225%22%20x2%3D%2265%22%20y2%3D%2272%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.35%22%20stroke-width%3D%222%22%2F%3E%3Cline%20x1%3D%22120%22%20y1%3D%2225%22%20x2%3D%22175%22%20y2%3D%2272%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.35%22%20stroke-width%3D%222%22%2F%3E%3Cline%20x1%3D%2265%22%20y1%3D%2272%22%20x2%3D%2234%22%20y2%3D%22125%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.35%22%20stroke-width%3D%222%22%2F%3E%3Cline%20x1%3D%2265%22%20y1%3D%2272%22%20x2%3D%2295%22%20y2%3D%22125%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.35%22%20stroke-width%3D%222%22%2F%3E%3Cline%20x1%3D%22175%22%20y1%3D%2272%22%20x2%3D%22145%22%20y2%3D%22125%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.35%22%20stroke-width%3D%222%22%2F%3E%3Cline%20x1%3D%22175%22%20y1%3D%2272%22%20x2%3D%22207%22%20y2%3D%22125%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.35%22%20stroke-width%3D%222%22%2F%3E%3Ccircle%20cx%3D%22120%22%20cy%3D%2225%22%20r%3D%2219%22%20fill%3D%22%231978b8%22%20stroke%3D%22%23398ac4%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%22120%22%20y%3D%2230%22%20text-anchor%3D%22middle%22%20font-size%3D%2215%22%20font-weight%3D%22600%22%20fill%3D%22white%22%3E1%3C%2Ftext%3E%3Ccircle%20cx%3D%2265%22%20cy%3D%2272%22%20r%3D%2219%22%20fill%3D%22%23dbeafe%22%20stroke%3D%22%23398ac4%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%2265%22%20y%3D%2277%22%20text-anchor%3D%22middle%22%20font-size%3D%2215%22%20font-weight%3D%22600%22%20fill%3D%22%23173c64%22%3E3%3C%2Ftext%3E%3Ccircle%20cx%3D%22175%22%20cy%3D%2272%22%20r%3D%2219%22%20fill%3D%22%23dbeafe%22%20stroke%3D%22%23398ac4%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%22175%22%20y%3D%2277%22%20text-anchor%3D%22middle%22%20font-size%3D%2215%22%20font-weight%3D%22600%22%20fill%3D%22%23173c64%22%3E2%3C%2Ftext%3E%3Ccircle%20cx%3D%2234%22%20cy%3D%22125%22%20r%3D%2219%22%20fill%3D%22%23dbeafe%22%20stroke%3D%22%23398ac4%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%2234%22%20y%3D%22130%22%20text-anchor%3D%22middle%22%20font-size%3D%2215%22%20font-weight%3D%22600%22%20fill%3D%22%23173c64%22%3E8%3C%2Ftext%3E%3Ccircle%20cx%3D%2295%22%20cy%3D%22125%22%20r%3D%2219%22%20fill%3D%22%23dbeafe%22%20stroke%3D%22%23398ac4%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%2295%22%20y%3D%22130%22%20text-anchor%3D%22middle%22%20font-size%3D%2215%22%20font-weight%3D%22600%22%20fill%3D%22%23173c64%22%3E6%3C%2Ftext%3E%3Ccircle%20cx%3D%22145%22%20cy%3D%22125%22%20r%3D%2219%22%20fill%3D%22%23dbeafe%22%20stroke%3D%22%23398ac4%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%22145%22%20y%3D%22130%22%20text-anchor%3D%22middle%22%20font-size%3D%2215%22%20font-weight%3D%22600%22%20fill%3D%22%23173c64%22%3E4%3C%2Ftext%3E%3Ccircle%20cx%3D%22207%22%20cy%3D%22125%22%20r%3D%2219%22%20fill%3D%22%23dbeafe%22%20stroke%3D%22%23398ac4%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%22207%22%20y%3D%22130%22%20text-anchor%3D%22middle%22%20font-size%3D%2215%22%20font-weight%3D%22600%22%20fill%3D%22%23173c64%22%3E5%3C%2Ftext%3E%3C%2Fsvg%3E)Минимум = 1

Max Heap

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20240%20152%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cline%20x1%3D%22120%22%20y1%3D%2225%22%20x2%3D%2265%22%20y2%3D%2272%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.35%22%20stroke-width%3D%222%22%2F%3E%3Cline%20x1%3D%22120%22%20y1%3D%2225%22%20x2%3D%22175%22%20y2%3D%2272%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.35%22%20stroke-width%3D%222%22%2F%3E%3Cline%20x1%3D%2265%22%20y1%3D%2272%22%20x2%3D%2234%22%20y2%3D%22125%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.35%22%20stroke-width%3D%222%22%2F%3E%3Cline%20x1%3D%2265%22%20y1%3D%2272%22%20x2%3D%2295%22%20y2%3D%22125%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.35%22%20stroke-width%3D%222%22%2F%3E%3Cline%20x1%3D%22175%22%20y1%3D%2272%22%20x2%3D%22145%22%20y2%3D%22125%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.35%22%20stroke-width%3D%222%22%2F%3E%3Cline%20x1%3D%22175%22%20y1%3D%2272%22%20x2%3D%22207%22%20y2%3D%22125%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.35%22%20stroke-width%3D%222%22%2F%3E%3Ccircle%20cx%3D%22120%22%20cy%3D%2225%22%20r%3D%2219%22%20fill%3D%22%231978b8%22%20stroke%3D%22%23398ac4%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%22120%22%20y%3D%2230%22%20text-anchor%3D%22middle%22%20font-size%3D%2215%22%20font-weight%3D%22600%22%20fill%3D%22white%22%3E9%3C%2Ftext%3E%3Ccircle%20cx%3D%2265%22%20cy%3D%2272%22%20r%3D%2219%22%20fill%3D%22%23dbeafe%22%20stroke%3D%22%23398ac4%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%2265%22%20y%3D%2277%22%20text-anchor%3D%22middle%22%20font-size%3D%2215%22%20font-weight%3D%22600%22%20fill%3D%22%23173c64%22%3E7%3C%2Ftext%3E%3Ccircle%20cx%3D%22175%22%20cy%3D%2272%22%20r%3D%2219%22%20fill%3D%22%23dbeafe%22%20stroke%3D%22%23398ac4%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%22175%22%20y%3D%2277%22%20text-anchor%3D%22middle%22%20font-size%3D%2215%22%20font-weight%3D%22600%22%20fill%3D%22%23173c64%22%3E8%3C%2Ftext%3E%3Ccircle%20cx%3D%2234%22%20cy%3D%22125%22%20r%3D%2219%22%20fill%3D%22%23dbeafe%22%20stroke%3D%22%23398ac4%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%2234%22%20y%3D%22130%22%20text-anchor%3D%22middle%22%20font-size%3D%2215%22%20font-weight%3D%22600%22%20fill%3D%22%23173c64%22%3E2%3C%2Ftext%3E%3Ccircle%20cx%3D%2295%22%20cy%3D%22125%22%20r%3D%2219%22%20fill%3D%22%23dbeafe%22%20stroke%3D%22%23398ac4%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%2295%22%20y%3D%22130%22%20text-anchor%3D%22middle%22%20font-size%3D%2215%22%20font-weight%3D%22600%22%20fill%3D%22%23173c64%22%3E4%3C%2Ftext%3E%3Ccircle%20cx%3D%22145%22%20cy%3D%22125%22%20r%3D%2219%22%20fill%3D%22%23dbeafe%22%20stroke%3D%22%23398ac4%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%22145%22%20y%3D%22130%22%20text-anchor%3D%22middle%22%20font-size%3D%2215%22%20font-weight%3D%22600%22%20fill%3D%22%23173c64%22%3E3%3C%2Ftext%3E%3Ccircle%20cx%3D%22207%22%20cy%3D%22125%22%20r%3D%2219%22%20fill%3D%22%23dbeafe%22%20stroke%3D%22%23398ac4%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%22207%22%20y%3D%22130%22%20text-anchor%3D%22middle%22%20font-size%3D%2215%22%20font-weight%3D%22600%22%20fill%3D%22%23173c64%22%3E5%3C%2Ftext%3E%3C%2Fsvg%3E)Максимум = 9

**Сложность операций:**

| Операция | Сложность |
| --- | --- |
| Peek min/max | O(1) |
| Insert | O(log n) |
| Extract min/max | O(log n) |
| Build Heap из массива | O(n) |
| Поиск произвольного элемента | O(n) |

**Реализация:** для узла с индексом `i` потомки имеют индексы `2i + 1` и `2i + 2`, родитель — `(i - 1) / 2` с целочисленным делением.

**Важный вопрос:** чем Heap отличается от Binary Search Tree?

Heap эффективен для доступа к экстремальному элементу, но не поддерживает эффективный произвольный поиск. Сбалансированный BST предоставляет поиск, вставку и удаление по ключу за O(log n).

---

## 2. Priority Queue

**Priority Queue** — абстрактная структура данных, которая извлекает элементы по приоритету, а не в порядке добавления (FIFO).

Чаще всего реализуется через Binary Heap.

**Основные операции:**

- `Enqueue` — O(log n).

- `Dequeue` — O(log n).

- `Peek` — O(1).

**Отличие от обычной Queue:** обычная очередь возвращает первый добавленный элемент, Priority Queue — элемент с наивысшим по установленному правилу приоритетом.

### В .NET

C#

```csharp
var queue = new PriorityQueue<string, int>();

queue.Enqueue("Low", 10);
queue.Enqueue("High", 1);
queue.Enqueue("Medium", 5);

Console.WriteLine(queue.Dequeue()); // High
```

`PriorityQueue<TElement, TPriority>` в .NET реализована на основе quaternary min-heap (4-арной кучи). По умолчанию меньшему значению priority соответствует более высокий приоритет.

**Нюансы для Senior:**

- Элементы с одинаковым приоритетом не гарантируют FIFO-порядок.

- Стандартная реализация не thread-safe.

- Изменение приоритета уже добавленного элемента напрямую не поддерживается.

- Для Dijkstra часто используют повторное добавление вершины с новым расстоянием и игнорируют устаревшие записи.

**Применение:** планировщики задач, Dijkstra, A*, обработка задач с приоритетами, Top K.

---

## 3. Monotonic Queue / Stack

**Monotonic Stack** и **Monotonic Queue** поддерживают элементы в монотонном порядке — возрастающем либо убывающем.

### Monotonic Stack

Используется для задач поиска ближайшего большего или меньшего элемента.

Пример: найти следующий больший элемент справа для каждого элемента массива.

При добавлении нового значения извлекаем из стека элементы, которые меньше нового значения, если ищем Next Greater Element.

**Сложность O(n)** на весь массив: каждый элемент добавляется и удаляется из стека не более одного раза.

### Monotonic Queue

Обычно реализуется через `Deque` (двустороннюю очередь).

Используется для поиска минимума или максимума в скользящем окне.

Принцип:

- Храним индексы потенциальных кандидатов.

- Удаляем элементы, вышедшие за границы окна.

- Удаляем с конца элементы, которые хуже нового кандидата.

- Первый элемент всегда представляет текущий максимум или минимум.

**Сложность:** амортизированная O(1) на операцию, O(n) на весь проход.

Ключевой тезис: монотонные структуры позволяют избежать повторного перебора элементов в каждом окне.

---

## 4. Ring Buffer / Circular Buffer

**Ring Buffer** — буфер фиксированной ёмкости, в котором запись и чтение выполняются циклически.

Обычно используется массив и два указателя:

- `Head` — позиция чтения.

- `Tail` — позиция записи.

Пример кольцевого буфера, capacity = 8

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%20178%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cg%3E%3Crect%20x%3D%228%22%20y%3D%2248%22%20width%3D%2237%22%20height%3D%2243%22%20rx%3D%225%22%20fill%3D%22%232384c71c%22%20stroke%3D%22%2394a3b8%22%20stroke-width%3D%221%22%2F%3E%3Ctext%20x%3D%2226.5%22%20y%3D%2239%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20opacity%3D%22.7%22%3E0%3C%2Ftext%3E%3Ctext%20x%3D%2226.5%22%20y%3D%2274%22%20font-size%3D%2213%22%20font-weight%3D%22600%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EF%3C%2Ftext%3E%3C%2Fg%3E%3Cg%3E%3Crect%20x%3D%2249%22%20y%3D%2248%22%20width%3D%2237%22%20height%3D%2243%22%20rx%3D%225%22%20fill%3D%22%232384c71c%22%20stroke%3D%22%2313815a%22%20stroke-width%3D%222.5%22%2F%3E%3Ctext%20x%3D%2267.5%22%20y%3D%2239%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20opacity%3D%22.7%22%3E1%3C%2Ftext%3E%3Ctext%20x%3D%2267.5%22%20y%3D%2274%22%20font-size%3D%2213%22%20font-weight%3D%22600%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EG%3C%2Ftext%3E%3C%2Fg%3E%3Cg%3E%3Crect%20x%3D%2290%22%20y%3D%2248%22%20width%3D%2237%22%20height%3D%2243%22%20rx%3D%225%22%20fill%3D%22%232384c71c%22%20stroke%3D%22%2394a3b8%22%20stroke-width%3D%221%22%2F%3E%3Ctext%20x%3D%22108.5%22%20y%3D%2239%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20opacity%3D%22.7%22%3E2%3C%2Ftext%3E%3Ctext%20x%3D%22108.5%22%20y%3D%2274%22%20font-size%3D%2213%22%20font-weight%3D%22600%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EH%3C%2Ftext%3E%3C%2Fg%3E%3Cg%3E%3Crect%20x%3D%22131%22%20y%3D%2248%22%20width%3D%2237%22%20height%3D%2243%22%20rx%3D%225%22%20fill%3D%22%232384c71c%22%20stroke%3D%22%2394a3b8%22%20stroke-width%3D%221%22%2F%3E%3Ctext%20x%3D%22149.5%22%20y%3D%2239%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20opacity%3D%22.7%22%3E3%3C%2Ftext%3E%3Ctext%20x%3D%22149.5%22%20y%3D%2274%22%20font-size%3D%2213%22%20font-weight%3D%22600%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EI%3C%2Ftext%3E%3C%2Fg%3E%3Cg%3E%3Crect%20x%3D%22172%22%20y%3D%2248%22%20width%3D%2237%22%20height%3D%2243%22%20rx%3D%225%22%20fill%3D%22%232384c71c%22%20stroke%3D%22%2394a3b8%22%20stroke-width%3D%221%22%2F%3E%3Ctext%20x%3D%22190.5%22%20y%3D%2239%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20opacity%3D%22.7%22%3E4%3C%2Ftext%3E%3Ctext%20x%3D%22190.5%22%20y%3D%2274%22%20font-size%3D%2213%22%20font-weight%3D%22600%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EJ%3C%2Ftext%3E%3C%2Fg%3E%3Cg%3E%3Crect%20x%3D%22213%22%20y%3D%2248%22%20width%3D%2237%22%20height%3D%2243%22%20rx%3D%225%22%20fill%3D%22%2394a3b81a%22%20stroke%3D%22%232563eb%22%20stroke-width%3D%222.5%22%2F%3E%3Ctext%20x%3D%22231.5%22%20y%3D%2239%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20opacity%3D%22.7%22%3E5%3C%2Ftext%3E%3Ctext%20x%3D%22231.5%22%20y%3D%2274%22%20font-size%3D%2213%22%20font-weight%3D%22600%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E%C2%B7%3C%2Ftext%3E%3C%2Fg%3E%3Cg%3E%3Crect%20x%3D%22254%22%20y%3D%2248%22%20width%3D%2237%22%20height%3D%2243%22%20rx%3D%225%22%20fill%3D%22%2394a3b81a%22%20stroke%3D%22%2394a3b8%22%20stroke-width%3D%221%22%2F%3E%3Ctext%20x%3D%22272.5%22%20y%3D%2239%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20opacity%3D%22.7%22%3E6%3C%2Ftext%3E%3Ctext%20x%3D%22272.5%22%20y%3D%2274%22%20font-size%3D%2213%22%20font-weight%3D%22600%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E%C2%B7%3C%2Ftext%3E%3C%2Fg%3E%3Cg%3E%3Crect%20x%3D%22295%22%20y%3D%2248%22%20width%3D%2237%22%20height%3D%2243%22%20rx%3D%225%22%20fill%3D%22%2394a3b81a%22%20stroke%3D%22%2394a3b8%22%20stroke-width%3D%221%22%2F%3E%3Ctext%20x%3D%22313.5%22%20y%3D%2239%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20opacity%3D%22.7%22%3E7%3C%2Ftext%3E%3Ctext%20x%3D%22313.5%22%20y%3D%2274%22%20font-size%3D%2213%22%20font-weight%3D%22600%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E%C2%B7%3C%2Ftext%3E%3C%2Fg%3E%3Cpath%20d%3D%22M69%2098%20L69%20122%22%20stroke%3D%22%2313815a%22%20stroke-width%3D%222%22%2F%3E%3Ctext%20x%3D%2269%22%20y%3D%22138%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20fill%3D%22%2313815a%22%20font-weight%3D%22600%22%3EHead%3C%2Ftext%3E%3Cpath%20d%3D%22M232%2098%20L232%20122%22%20stroke%3D%22%232563eb%22%20stroke-width%3D%222%22%2F%3E%3Ctext%20x%3D%22232%22%20y%3D%22138%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20fill%3D%22%232563eb%22%20font-weight%3D%22600%22%3ETail%3C%2Ftext%3E%3Cpath%20d%3D%22M320%2018%20Q335%204%20327%20151%20Q322%20171%20296%20162%20L284%20155%22%20fill%3D%22none%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.5%22%20stroke-width%3D%221.5%22%20stroke-dasharray%3D%224%204%22%2F%3E%3Cpath%20d%3D%22M285%20150%20L283%20158%20L292%20157%22%20fill%3D%22none%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.5%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%22168%22%20y%3D%2213%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%20opacity%3D%22.7%22%3E%D0%9F%D0%BE%D1%81%D0%BB%D0%B5%20%D0%BF%D0%BE%D1%81%D0%BB%D0%B5%D0%B4%D0%BD%D0%B5%D0%B3%D0%BE%20%D1%81%D0%BB%D0%BE%D1%82%D0%B0%20%E2%80%94%20%D1%81%D0%BD%D0%BE%D0%B2%D0%B0%20%D0%BD%D1%83%D0%BB%D0%B5%D0%B2%D0%BE%D0%B9%3C%2Ftext%3E%3C%2Fsvg%3E)

Индексы переходят к началу массива:

C#

```csharp
tail = (tail + 1) % capacity;
```

**Характеристики:**

- Enqueue / Dequeue — O(1).

- Память — O(capacity).

- Фиксированное выделение памяти.

- Хорошая cache locality благодаря массиву.

- Требуется политика обработки переполнения.

**Важные нюансы:**

- Нужно различать состояния empty и full, например через счётчик или отдельное соглашение об индексах.

- Для SPSC (Single Producer Single Consumer) возможна эффективная lock-free реализация.

- Для MPSC / MPMC требуются более сложные механизмы синхронизации и memory ordering.

**Применение:** сетевые буферы, аудио/видеопотоки, очереди событий, low-latency processing.

---

## 5. Streaming Algorithms

**Streaming algorithms** обрабатывают данные последовательно, без необходимости хранить весь входной набор.

Основная задача — получать полезный результат при ограниченном использовании памяти.

Примеры:

- Running Sum / Average.

- Running Median.

- Top K.

- Reservoir Sampling.

- Count-Min Sketch.

- HyperLogLog.

**Основные характеристики:**

- Incremental processing — обновление результата при поступлении нового элемента.

- One-pass processing — один проход по потоку.

- Memory efficiency — O(1), O(k) или другое ограниченное использование памяти.

- Возможность approximate results вместо exact results.

**Важное различие:** не каждый streaming algorithm использует O(1) памяти. Точный поиск медианы произвольного потока, например, в общем случае требует O(n) памяти.

**Пример Senior-сценария:** обработка миллионов событий в секунду, где нельзя загружать все события в память.

Решение обычно включает потоковую агрегацию, partitioning, bounded buffers и backpressure.

---

## 6. Online vs Offline Algorithms

**Online Algorithm** принимает решения по мере поступления данных, не имея доступа ко всему будущему входу.

**Offline Algorithm** может заранее использовать полный набор данных.

| Критерий | Online | Offline |
| --- | --- | --- |
| Доступ к данным | Постепенный | Весь набор |
| Обработка | При поступлении | После получения данных |
| Память | Часто ограниченная | Может потребоваться O(n) |
| Результат | Инкрементальный | На основе полного набора |
| Пример | Running Median | Сортировка массива для медианы |

**Важные нюансы:**

- Online не обязательно означает приблизительный результат.

- Offline не обязательно быстрее online.

- При наличии полного набора данных могут быть доступны более эффективные глобальные оптимизации.

- Online-алгоритмы особенно актуальны для событийных и распределённых систем.

Пример: обработка телеметрии в реальном времени против анализа исторических логов.

---

## 7. Running Median

**Задача:** вычислять медиану после поступления каждого нового числа.

Классическое решение — две кучи:

- Max Heap — хранит меньшую половину чисел.

- Min Heap — хранит большую половину чисел.

Пример после добавления чисел 2, 4, 5, 7, 9

**Max Heap**

Нижняя половина

5

2

4

Max = 5

**Min Heap**

Верхняя половина

7

9

Min = 7

Median = 5

**Инварианты:**

1. Все элементы Max Heap меньше либо равны элементам Min Heap.

2. Размеры куч отличаются не более чем на один элемент.

3. Медиана находится в корнях куч.

Если элементов нечётное количество — медиана находится в корне большей кучи. Если чётное — среднее арифметическое двух корней.

**Сложность:**

- Добавление — O(log n).

- Получение медианы — O(1).

- Память — O(n).

В .NET можно использовать две `PriorityQueue`, изменив порядок сравнения для Max Heap.

**Важный нюанс:** если требуется медиана только последних K элементов, нужно дополнительно обрабатывать устаревшие значения, например через lazy deletion.

---

## 8. Sliding Window Maximum

**Задача:** находить максимум в каждом окне размера K.

Пример:

Входной массив: `[1, 3, -1, -3, 5, 3, 6, 7]`

Размер окна: `K = 3`.

Интерактивный пример

Окно 1 из 6

1

3

-1

-3

5

3

6

7

Maximum = 3

Результат для всех окон: [3, 3, 5, 5, 6, 7]

**Подходы:**

| Алгоритм | Время | Память |
| --- | --- | --- |
| Brute Force | O(n × k) | O(1) |
| Max Heap | O(n log n) в простой реализации с lazy deletion | O(n) |
| Monotonic Deque | O(n) | O(k) |

**Как работает Monotonic Deque:**

- Храним индексы, а не значения.

- Удаляем с начала индексы за пределами текущего окна.

- Удаляем с конца индексы элементов, которые меньше или равны новому.

- Максимум всегда находится по первому индексу.

Каждый индекс добавляется и удаляется максимум по одному разу, поэтому итоговая сложность O(n).

Это одна из классических задач на интервью.

---

## 9. Top K в потоковых данных

**Задача:** сохранять K наибольших элементов из потенциально неограниченного потока.

Стандартное решение — **Min Heap размера K**.

Алгоритм:

1. Добавляем первые K элементов.

2. Для каждого следующего сравниваем значение с минимумом в Heap.

3. Если значение больше минимума, удаляем минимум и добавляем новое.

4. В конце Heap содержит K наибольших элементов.

**Сложность:**

- Обработка N элементов — O(n log k).

- Память — O(k).

- Проверка следующего элемента — O(1), если его значение не превосходит минимум, иначе O(log k).

Когда K значительно меньше N, такой подход гораздо эффективнее полной сортировки.

### Важное различие на интервью

**Top K largest values** — K максимальных значений, подходит обычная Min Heap.

**Top K frequent elements** — K наиболее часто встречающихся значений, задача сложнее.

Для точного поиска самых частых значений обычно необходимы счётчики частот, например `Dictionary<T, int>`, и Heap.

Для приблизительных результатов при ограниченной памяти используются алгоритмы вроде Count-Min Sketch или Space-Saving.

---

## 10. Reservoir Sampling

**Задача:** случайно выбрать K элементов из потока неизвестной длины так, чтобы каждый элемент имел одинаковую вероятность попадания в выборку.

Нельзя предварительно сохранить весь поток или узнать его длину.

**Алгоритм:**

1. Сохраняем первые K элементов.

2. Для каждого следующего элемента с порядковым номером i (нумерация с 1) генерируем случайное целое j в диапазоне `[0, i - 1]`.

3. Если `j < K`, заменяем элемент в резервуаре с индексом j.

4. Иначе пропускаем новый элемент.

После обработки N элементов вероятность включения каждого элемента равна `K / N`.

**Сложность:**

- Обработка каждого элемента — O(1).

- Полная обработка — O(n).

- Память — O(k).

**Почему алгоритм работает?** Благодаря вероятностному замещению у каждого элемента — как старого, так и нового — одинаковая итоговая вероятность остаться в резервуаре.

**Применение:** sampling логов, мониторинг, аналитика больших потоков и получение репрезентативной случайной выборки.

---

## 11. Memory-bounded Processing

**Memory-bounded processing** — обработка данных с заданным верхним пределом потребления памяти.

Особенно важно для сервисов с постоянным потоком входных данных.

**Основные техники:**

- Chunking — обработка фиксированными порциями.

- Streaming — чтение и обработка без полной загрузки.

- Bounded queues — ограничение количества ожидающих элементов.

- Pooling — повторное использование памяти.

- Incremental aggregation — накопление агрегатов без хранения исходных данных.

- External sorting — использование диска, если объём превышает доступную RAM.

### В .NET

C#

```csharp
await foreach (var item in GetItemsAsync(
    cancellationToken))
{
    await ProcessAsync(item, cancellationToken);
}
```

Такой подход позволяет обрабатывать элементы постепенно, но сам по себе не гарантирует ограничение памяти — всё зависит от реализации источника и обработчика.

**Важные нюансы:**

- `ToListAsync()` материализует все элементы и может привести к большим allocations.

- `IAsyncEnumerable<T>` позволяет читать данные постепенно.

- `ArrayPool<T>` может сократить количество allocations, но требует корректного возврата массивов.

- Неограниченное количество параллельных Task способно исчерпать память даже при потоковом чтении.

**Senior-level вопрос:** как гарантировать, что приложение не превысит 500 MB при обработке 100 миллионов записей?

Ответ должен учитывать размер буферов, степень параллелизма, удерживаемые ссылки, размер объектов, GC и поведение при замедлении downstream-системы.

---

## 12. Backpressure и Bounded Queues

**Backpressure** — механизм регулирования скорости поступления данных, когда потребитель не успевает за производителем.

Пример: producer создаёт 10 000 сообщений/сек, consumer обрабатывает 5 000 сообщений/сек.

Без ограничений очередь растёт на 5 000 сообщений каждую секунду, увеличивая память и задержки.

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%20112%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%223%22%20y%3D%2222%22%20width%3D%2275%22%20height%3D%2252%22%20rx%3D%227%22%20fill%3D%22%23e2e8f0%22%2F%3E%3Ctext%20x%3D%2240%22%20y%3D%2243%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20font-weight%3D%22600%22%20fill%3D%22%23334155%22%3EProducer%3C%2Ftext%3E%3Ctext%20x%3D%2240%22%20y%3D%2260%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22%23334155%22%3E10k%2Fs%3C%2Ftext%3E%3Cpath%20d%3D%22M80%2048%20H105%22%20stroke%3D%22currentColor%22%20stroke-width%3D%222%22%2F%3E%3Cpath%20d%3D%22M99%2043%20L106%2048%20L99%2053%22%20fill%3D%22none%22%20stroke%3D%22currentColor%22%20stroke-width%3D%222%22%2F%3E%3Crect%20x%3D%22109%22%20y%3D%2222%22%20width%3D%22120%22%20height%3D%2252%22%20rx%3D%227%22%20fill%3D%22%23dbeafe%22%20stroke%3D%22%232563eb%22%2F%3E%3Ctext%20x%3D%22169%22%20y%3D%2242%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20font-weight%3D%22600%22%20fill%3D%22%231e40af%22%3EBounded%20Queue%3C%2Ftext%3E%3Ctext%20x%3D%22169%22%20y%3D%2259%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22%231e40af%22%3ECapacity%3A%201000%3C%2Ftext%3E%3Cpath%20d%3D%22M231%2048%20H256%22%20stroke%3D%22currentColor%22%20stroke-width%3D%222%22%2F%3E%3Cpath%20d%3D%22M250%2043%20L257%2048%20L250%2053%22%20fill%3D%22none%22%20stroke%3D%22currentColor%22%20stroke-width%3D%222%22%2F%3E%3Crect%20x%3D%22261%22%20y%3D%2222%22%20width%3D%2276%22%20height%3D%2252%22%20rx%3D%227%22%20fill%3D%22%23e2e8f0%22%2F%3E%3Ctext%20x%3D%22299%22%20y%3D%2243%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20font-weight%3D%22600%22%20fill%3D%22%23334155%22%3EConsumer%3C%2Ftext%3E%3Ctext%20x%3D%22299%22%20y%3D%2260%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22%23334155%22%3E5k%2Fs%3C%2Ftext%3E%3Cpath%20d%3D%22M167%2077%20V94%20H40%20V78%22%20stroke%3D%22%23c37719%22%20stroke-width%3D%222%22%20stroke-dasharray%3D%225%203%22%20fill%3D%22none%22%2F%3E%3Cpath%20d%3D%22M35%2084%20L40%2077%20L45%2084%22%20stroke%3D%22%23c37719%22%20stroke-width%3D%222%22%20fill%3D%22none%22%2F%3E%3Ctext%20x%3D%22104%22%20y%3D%22107%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22%23c37719%22%3EBackpressure%3C%2Ftext%3E%3C%2Fsvg%3E)

### Основные стратегии

| Стратегия | Поведение при заполнении |
| --- | --- |
| Block / Wait | Producer ожидает освобождения места |
| Drop Newest | Отбрасывается один из новых элементов очереди |
| Drop Oldest | Удаляется самый старый элемент |
| Drop Write | Отбрасывается поступающий элемент |
| Reject / Fail | Producer получает отказ |

### Реализация в .NET через Channels

C#

```csharp
var channel = Channel.CreateBounded<int>(
    new BoundedChannelOptions(1000)
    {
        FullMode = BoundedChannelFullMode.Wait,
        SingleReader = true,
        SingleWriter = false
    });
```

Producer:

C#

```csharp
await channel.Writer.WriteAsync(
    item,
    cancellationToken);
```

Consumer:

C#

```csharp
await foreach (var item in channel.Reader.ReadAllAsync(
    cancellationToken))
{
    await ProcessAsync(item, cancellationToken);
}
```

При `FullMode.Wait` операция `WriteAsync` ожидает, когда появится свободное место в очереди.

**Нюансы для Senior:**

- Backpressure ограничивает рост очереди, но не повышает производительность consumer.

- Bounded queue ограничивает число элементов, а не обязательно их суммарный размер в байтах.

- Если producer принимает HTTP-запросы, ожидание записи в очередь может увеличить latency.

- Необходимо определить поведение при отмене, shutdown и перегрузке.

- Если входящая нагрузка стабильно превышает пропускную способность обработки, нужны масштабирование, отказ в приёме, сброс или снижение потока данных.

---

## Сводная таблица сложностей

| Тема | Время | Память |
| --- | --- | --- |
| Binary Heap | Insert / Extract O(log n) | O(n) |
| Priority Queue | Enqueue / Dequeue O(log n) | O(n) |
| Monotonic Stack | O(n) за проход | O(n) |
| Monotonic Queue | O(n) за проход | O(k) для окна |
| Ring Buffer | O(1) на операцию | O(capacity) |
| Running Median | O(log n) на insert | O(n) |
| Sliding Window Maximum | O(n) | O(k) |
| Top K | O(n log k) | O(k) |
| Reservoir Sampling | O(n) | O(k) |
| Memory-bounded Processing | Зависит от алгоритма | Ограниченная |
| Backpressure / Bounded Queue | Зависит от стратегии | O(capacity) по числу элементов |

## Что особенно важно на Senior-интервью

Помимо знания сложностей, стоит уметь объяснить следующие решения:

1. **Почему для Top K используется Min Heap, а не Max Heap?** Потому что необходимо быстро находить и заменять наименьший элемент среди текущих K максимальных.

2. **Почему Sliding Window Maximum можно решить за O(n), а не O(n log k)?** Благодаря Monotonic Deque, в которой каждый элемент добавляется и удаляется не более одного раза.

3. **Как обрабатывать бесконечный поток и не получить OutOfMemoryException?** Использовать bounded buffers, ограниченный parallelism, инкрементальную обработку и backpressure.

4. **Почему Ring Buffer часто быстрее связанной очереди?** Непрерывное размещение данных, меньше allocations, лучшая cache locality.

5. **Когда Priority Queue не подходит для production-планировщика?** Когда нужны concurrent access, эффективное обновление приоритетов, гарантированный FIFO для одинаковых приоритетов или надёжное хранение задач. Тогда базовую структуру необходимо дополнять соответствующими механизмами.

6. **В чём разница между ограничением памяти и backpressure?** Ограничение памяти задаёт предел буферизации, backpressure регулирует поступление новых данных при достижении этого предела.

7. **Можно ли вычислять точную медиану произвольного бесконечного потока с O(1) памятью?** В общем случае нет. Две кучи дают точный результат, но требуют O(n) памяти. Для фиксированного бюджета памяти обычно применяют приближённые квантильные структуры.

8. **Что произойдёт, если consumer стабильно медленнее producer?** Очередь заполнится. При bounded queue дальнейшее поведение определяется политикой переполнения. Само по себе добавление буфера проблему дисбаланса производительности не решает.
