# Intervals, Scheduling & Optimization

- Merge Intervals.

- Overlapping Intervals.

- Sweep Line Algorithm.

- Meeting Rooms / Resource Allocation.

- Interval Trees.

- Scheduling with Priorities.

- Deadline Scheduling.

- Job Dependency Resolution.

- Resource-constrained scheduling.

- Bin Packing и эвристические алгоритмы.

- Fairness vs Throughput в планировании задач.

---

# Intervals, Scheduling & Optimization — подготовка к Senior .NET Interview

Основные идеи, алгоритмы, временная сложность, практическое применение и нюансы, которые стоит помнить на собеседовании.

## 1. Merge Intervals

**Задача:** объединить пересекающиеся интервалы в минимальное количество непересекающихся интервалов.

Пример:

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%20132%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cline%20x1%3D%2220%22%20y1%3D%2214%22%20x2%3D%2220%22%20y2%3D%22116%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%220.09%22%2F%3E%3Ctext%20x%3D%2220%22%20y%3D%22128%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E0%3C%2Ftext%3E%3Cline%20x1%3D%2249.5%22%20y1%3D%2214%22%20x2%3D%2249.5%22%20y2%3D%22116%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%220.09%22%2F%3E%3Ctext%20x%3D%2249.5%22%20y%3D%22128%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E1%3C%2Ftext%3E%3Cline%20x1%3D%2279%22%20y1%3D%2214%22%20x2%3D%2279%22%20y2%3D%22116%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%220.09%22%2F%3E%3Ctext%20x%3D%2279%22%20y%3D%22128%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E2%3C%2Ftext%3E%3Cline%20x1%3D%22108.5%22%20y1%3D%2214%22%20x2%3D%22108.5%22%20y2%3D%22116%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%220.09%22%2F%3E%3Ctext%20x%3D%22108.5%22%20y%3D%22128%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E3%3C%2Ftext%3E%3Cline%20x1%3D%22138%22%20y1%3D%2214%22%20x2%3D%22138%22%20y2%3D%22116%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%220.09%22%2F%3E%3Ctext%20x%3D%22138%22%20y%3D%22128%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E4%3C%2Ftext%3E%3Cline%20x1%3D%22167.5%22%20y1%3D%2214%22%20x2%3D%22167.5%22%20y2%3D%22116%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%220.09%22%2F%3E%3Ctext%20x%3D%22167.5%22%20y%3D%22128%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E5%3C%2Ftext%3E%3Cline%20x1%3D%22197%22%20y1%3D%2214%22%20x2%3D%22197%22%20y2%3D%22116%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%220.09%22%2F%3E%3Ctext%20x%3D%22197%22%20y%3D%22128%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E6%3C%2Ftext%3E%3Cline%20x1%3D%22226.5%22%20y1%3D%2214%22%20x2%3D%22226.5%22%20y2%3D%22116%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%220.09%22%2F%3E%3Ctext%20x%3D%22226.5%22%20y%3D%22128%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E7%3C%2Ftext%3E%3Cline%20x1%3D%22256%22%20y1%3D%2214%22%20x2%3D%22256%22%20y2%3D%22116%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%220.09%22%2F%3E%3Ctext%20x%3D%22256%22%20y%3D%22128%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E8%3C%2Ftext%3E%3Cline%20x1%3D%22285.5%22%20y1%3D%2214%22%20x2%3D%22285.5%22%20y2%3D%22116%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%220.09%22%2F%3E%3Ctext%20x%3D%22285.5%22%20y%3D%22128%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E9%3C%2Ftext%3E%3Cline%20x1%3D%22315%22%20y1%3D%2214%22%20x2%3D%22315%22%20y2%3D%22116%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%220.09%22%2F%3E%3Ctext%20x%3D%22315%22%20y%3D%22128%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E10%3C%2Ftext%3E%3Ctext%20x%3D%2220%22%20y%3D%2213%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E%D0%98%D1%81%D1%85%D0%BE%D0%B4%D0%BD%D1%8B%D0%B5%20%D0%B8%D0%BD%D1%82%D0%B5%D1%80%D0%B2%D0%B0%D0%BB%D1%8B%3C%2Ftext%3E%3Crect%20x%3D%2249.5%22%20y%3D%2222%22%20width%3D%2288.5%22%20height%3D%2213%22%20rx%3D%224%22%20fill%3D%22%232563eb%22%20opacity%3D%220.8%22%2F%3E%3Crect%20x%3D%2279%22%20y%3D%2243%22%20width%3D%22118%22%20height%3D%2213%22%20rx%3D%224%22%20fill%3D%22%230d9488%22%20opacity%3D%220.8%22%2F%3E%3Crect%20x%3D%22256%22%20y%3D%2222%22%20width%3D%2259%22%20height%3D%2213%22%20rx%3D%224%22%20fill%3D%22%232563eb%22%20opacity%3D%220.8%22%2F%3E%3Ctext%20x%3D%2220%22%20y%3D%2277%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E%D0%9F%D0%BE%D1%81%D0%BB%D0%B5%20%D0%BE%D0%B1%D1%8A%D0%B5%D0%B4%D0%B8%D0%BD%D0%B5%D0%BD%D0%B8%D1%8F%3C%2Ftext%3E%3Crect%20x%3D%2249.5%22%20y%3D%2286%22%20width%3D%22147.5%22%20height%3D%2217%22%20rx%3D%224%22%20fill%3D%22%2316a34a%22%20opacity%3D%220.9%22%2F%3E%3Crect%20x%3D%22256%22%20y%3D%2286%22%20width%3D%2259%22%20height%3D%2217%22%20rx%3D%224%22%20fill%3D%22%2316a34a%22%20opacity%3D%220.9%22%2F%3E%3C%2Fsvg%3E)[[1,4], [2,6], [8,10]] → [[1,6], [8,10]]

**Алгоритм:**

1. Отсортировать интервалы по `Start`.

2. Поддерживать последний объединённый интервал.

3. Если следующий пересекается с текущим — расширить `End = Max(End, next.End)`.

4. Иначе добавить новый интервал.

**Сложность:** O(n log n) за счёт сортировки; O(n) для последующего прохода.

**Нюансы Senior-level:**

- Учитывать разницу между `[start, end]` и `[start, end)`.

- Два соседних полуоткрытых интервала могут объединяться, хотя не пересекаются.

- Необязательно использовать дополнительные структуры, если допускается изменение исходного массива.

- При уже отсортированных интервалах сложность прохода O(n).

Применение: объединение временных окон, диапазонов доступности, адресных диапазонов, периодов резервирования.

## 2. Overlapping Intervals

**Задача:** определить, пересекаются ли два интервала, и найти их пересечение.

Для полуоткрытых интервалов `[start, end)`:

Обычный текст`A.start < B.end && B.start < A.end`

Для закрытых интервалов `[start, end]` используются `<=`.

Например:

Обычный текст`A = [10, 15)
B = [15, 20)

Overlap = false`

**Основные тезисы:**

- Проверка пересечения двух интервалов — O(1).

- Пересечение существует, если `max(starts) < min(ends)` для полуоткрытых интервалов.

- Наивный поиск всех пересекающихся пар — O(n²).

- Sort + Sweep Line или Interval Tree позволяют эффективнее решать отдельные виды задач.

**Вопрос на собеседовании:** как найти все пересекающиеся пары среди миллиона интервалов?

Сортировка и Sweep Line помогают избежать проверки заведомо непересекающихся пар, но если пересечений k, перечисление всех пар требует минимум O(k), а k может достигать O(n²).

## 3. Sweep Line Algorithm

**Идея:** преобразовать интервалы в события и обработать их в отсортированном порядке.

Например, нужно определить максимальное количество одновременно активных задач.

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%20160%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Ctext%20x%3D%2222%22%20y%3D%2212%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E0%3C%2Ftext%3E%3Cline%20x1%3D%2222%22%20y1%3D%2220%22%20x2%3D%2222%22%20y2%3D%22127%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%220.08%22%2F%3E%3Ctext%20x%3D%2258%22%20y%3D%2212%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E1%3C%2Ftext%3E%3Cline%20x1%3D%2258%22%20y1%3D%2220%22%20x2%3D%2258%22%20y2%3D%22127%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%220.08%22%2F%3E%3Ctext%20x%3D%2294%22%20y%3D%2212%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E2%3C%2Ftext%3E%3Cline%20x1%3D%2294%22%20y1%3D%2220%22%20x2%3D%2294%22%20y2%3D%22127%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%220.08%22%2F%3E%3Ctext%20x%3D%22130%22%20y%3D%2212%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E3%3C%2Ftext%3E%3Cline%20x1%3D%22130%22%20y1%3D%2220%22%20x2%3D%22130%22%20y2%3D%22127%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%220.08%22%2F%3E%3Ctext%20x%3D%22166%22%20y%3D%2212%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E4%3C%2Ftext%3E%3Cline%20x1%3D%22166%22%20y1%3D%2220%22%20x2%3D%22166%22%20y2%3D%22127%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%220.08%22%2F%3E%3Ctext%20x%3D%22202%22%20y%3D%2212%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E5%3C%2Ftext%3E%3Cline%20x1%3D%22202%22%20y1%3D%2220%22%20x2%3D%22202%22%20y2%3D%22127%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%220.08%22%2F%3E%3Ctext%20x%3D%22238%22%20y%3D%2212%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E6%3C%2Ftext%3E%3Cline%20x1%3D%22238%22%20y1%3D%2220%22%20x2%3D%22238%22%20y2%3D%22127%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%220.08%22%2F%3E%3Ctext%20x%3D%22274%22%20y%3D%2212%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E7%3C%2Ftext%3E%3Cline%20x1%3D%22274%22%20y1%3D%2220%22%20x2%3D%22274%22%20y2%3D%22127%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%220.08%22%2F%3E%3Ctext%20x%3D%22310%22%20y%3D%2212%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E8%3C%2Ftext%3E%3Cline%20x1%3D%22310%22%20y1%3D%2220%22%20x2%3D%22310%22%20y2%3D%22127%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%220.08%22%2F%3E%3Crect%20x%3D%2258%22%20y%3D%2228%22%20width%3D%22144%22%20height%3D%2213%22%20rx%3D%223%22%20fill%3D%22%232563eb%22%2F%3E%3Crect%20x%3D%2294%22%20y%3D%2252%22%20width%3D%22144%22%20height%3D%2213%22%20rx%3D%223%22%20fill%3D%22%230d9488%22%2F%3E%3Crect%20x%3D%22166%22%20y%3D%2276%22%20width%3D%22108%22%20height%3D%2213%22%20rx%3D%223%22%20fill%3D%22%23b45309%22%2F%3E%3Ctext%20x%3D%2210%22%20y%3D%22118%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E%D0%90%D0%BA%D1%82%D0%B8%D0%B2%D0%BD%D0%BE%3C%2Ftext%3E%3Crect%20x%3D%2222%22%20y%3D%22130%22%20width%3D%2223%22%20height%3D%220%22%20rx%3D%222%22%20fill%3D%22%2364748b%22%2F%3E%3Crect%20x%3D%2258%22%20y%3D%22123%22%20width%3D%2223%22%20height%3D%227%22%20rx%3D%222%22%20fill%3D%22%2364748b%22%2F%3E%3Crect%20x%3D%2294%22%20y%3D%22116%22%20width%3D%2223%22%20height%3D%2214%22%20rx%3D%222%22%20fill%3D%22%2364748b%22%2F%3E%3Crect%20x%3D%22130%22%20y%3D%22116%22%20width%3D%2223%22%20height%3D%2214%22%20rx%3D%222%22%20fill%3D%22%2364748b%22%2F%3E%3Crect%20x%3D%22166%22%20y%3D%22109%22%20width%3D%2223%22%20height%3D%2221%22%20rx%3D%222%22%20fill%3D%22%23dc2626%22%2F%3E%3Crect%20x%3D%22202%22%20y%3D%22116%22%20width%3D%2223%22%20height%3D%2214%22%20rx%3D%222%22%20fill%3D%22%2364748b%22%2F%3E%3Crect%20x%3D%22238%22%20y%3D%22123%22%20width%3D%2223%22%20height%3D%227%22%20rx%3D%222%22%20fill%3D%22%2364748b%22%2F%3E%3Crect%20x%3D%22274%22%20y%3D%22130%22%20width%3D%2223%22%20height%3D%220%22%20rx%3D%222%22%20fill%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22153%22%20font-size%3D%2211%22%20fill%3D%22%23dc2626%22%20text-anchor%3D%22middle%22%3E%D0%9C%D0%B0%D0%BA%D1%81%D0%B8%D0%BC%D1%83%D0%BC%3A%203%3C%2Ftext%3E%3C%2Fsvg%3E)

**Алгоритм:**

- `Start` → событие +1.

- `End` → событие −1.

- Сортируем события по времени.

- Обрабатываем их, поддерживая текущий счётчик.

- Максимальное значение счётчика — максимальная одновременная нагрузка.

**Сложность:** O(n log n) на сортировку, O(n) на обработку.

**Важный нюанс:** при совпадении времени начала и окончания порядок событий зависит от семантики интервала. Для `[start, end)` окончание нужно обработать раньше начала, чтобы не считать смежные интервалы одновременно активными.

Применение: максимальное количество пользователей онлайн, одновременных запросов, бронирований, занятых ресурсов.

## 4. Meeting Rooms / Resource Allocation

**Задача:** определить минимальное количество ресурсов, необходимых для выполнения набора задач с фиксированными временными интервалами.

Классическая задача Meeting Rooms II.

Обычный текст`Meeting A: 09:00–11:00
Meeting B: 10:00–12:00
Meeting C: 11:00–13:00

Required rooms = 2`

**Подход через Min-Heap:**

1. Отсортировать встречи по времени начала.

2. В Min-Heap хранить время окончания занятых комнат.

3. Если минимальное время окончания `<= Start` следующей встречи — освободить ресурс.

4. Назначить комнату новой встрече, добавив её `End` в Heap.

**Сложность:** O(n log n), память O(n).

Альтернатива — Sweep Line. Минимальное количество одинаковых ресурсов равно максимальному количеству одновременно активных интервалов.

**Senior-level нюансы:**

- `PriorityQueue<TElement, TPriority>` в .NET реализует Min-Heap.

- Если ресурсы имеют разную производительность или ограничения, задача сложнее обычного Meeting Rooms.

- Если задачи допускают задержку или прерывание, появляется полноценная задача scheduling.

- Нужно различать минимизацию количества ресурсов и максимизацию их загрузки.

## 5. Interval Trees

**Задача:** эффективно искать пересекающиеся интервалы, когда данные динамически добавляются и удаляются.

Один из вариантов — сбалансированное бинарное дерево поиска, дополненное информацией о максимальной правой границе в поддереве.

Каждый узел хранит:

Обычный текст`Start
End
MaxEnd
Left
Right`

`MaxEnd` — максимальный `End` среди интервалов поддерева.

**Как работает поиск:**

Если левое поддерево имеет `MaxEnd`, меньший начала искомого интервала, его можно пропустить: никакой интервал этого поддерева не пересечёт запрос.

**Сложность:**

| Операция | Сбалансированное дерево |
| --- | --- |
| Insert | O(log n) |
| Delete | O(log n) |
| Find one overlap | O(log n) |
| Find all overlaps | Зависит от структуры и количества результатов |

**Нюансы:**

- Без балансировки поиск может деградировать до O(n).

- При вставках, удалениях и поворотах необходимо корректно пересчитывать `MaxEnd`.

- Для статичных наборов интервалов часто проще использовать отсортированный массив.

- Interval Tree — не то же самое, что Segment Tree.

Применение: системы бронирования, временные слоты, геометрические диапазоны, пересекающиеся периоды.

## 6. Scheduling with Priorities

**Задача:** определить, какую задачу выполнять следующей с учётом её приоритета.

Стандартная структура — Priority Queue.

**Основные тезисы:**

- Приоритет определяется бизнес-правилами, deadline, стоимостью задержки или SLA.

- Добавление задачи и извлечение наиболее приоритетной обычно O(log n).

- Важно различать preemptive и non-preemptive scheduling.

- При preemptive scheduling высокоприоритетная задача может прерывать низкоприоритетную.

- При non-preemptive текущая задача выполняется до завершения или добровольной передачи управления.

**Проблемы:**

- **Starvation:** низкоприоритетные задачи могут никогда не получить ресурсы.

- **Priority inversion:** высокоприоритетная задача ожидает ресурс, удерживаемый низкоприоритетной.

- **Priority aging:** постепенное повышение приоритета долго ожидающих задач.

- **Priority inheritance:** временное повышение приоритета владельца блокировки для уменьшения priority inversion.

Практический пример — background job scheduler с очередями Critical, Normal, Low и ограниченным количеством worker-потоков.

## 7. Deadline Scheduling

**Задача:** планировать задачи с учётом сроков завершения.

Важно различать разные целевые функции.

| Алгоритм | Идея |
| --- | --- |
| Earliest Deadline First (EDF) | Сначала задача с ближайшим deadline |
| Earliest Due Date (EDD) | Сортировка по сроку выполнения |
| Shortest Processing Time (SPT) | Сначала самая короткая задача |
| Weighted scheduling | Учитывать стоимость или ценность задач |

**Ключевые моменты:**

- EDD минимизирует максимальное опоздание на одной машине при стандартных предположениях: все задачи доступны заранее, без прерываний.

- EDF оптимален для определённых моделей preemptive scheduling на одном процессоре, когда расписание вообще может удовлетворить deadlines.

- При недостатке ресурсов выполнить все deadline может быть невозможно.

- Минимизация количества просроченных задач отличается от минимизации суммарного опоздания или штрафа.

- Для задач с разными duration, dependencies, priorities оптимальные решения существенно усложняются.

**Senior-level нюанс:** ближайший deadline не всегда означает наибольшую бизнес-ценность. Необходимо явно определять целевую функцию оптимизации.

## 8. Job Dependency Resolution

**Задача:** выполнить задачи с зависимостями в правильном порядке.

Например:

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20320%20165%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%2210%22%20y%3D%2261%22%20width%3D%2272%22%20height%3D%2234%22%20rx%3D%226%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.13%22%20stroke%3D%22%2364748b%22%20stroke-opacity%3D%220.5%22%2F%3E%3Ctext%20x%3D%2246%22%20y%3D%2282%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EBuild%3C%2Ftext%3E%3Crect%20x%3D%22126%22%20y%3D%2216%22%20width%3D%2283%22%20height%3D%2234%22%20rx%3D%226%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.13%22%20stroke%3D%22%2364748b%22%20stroke-opacity%3D%220.5%22%2F%3E%3Ctext%20x%3D%22167.5%22%20y%3D%2237%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EUnit%20tests%3C%2Ftext%3E%3Crect%20x%3D%22126%22%20y%3D%22105%22%20width%3D%2283%22%20height%3D%2234%22%20rx%3D%226%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.13%22%20stroke%3D%22%2364748b%22%20stroke-opacity%3D%220.5%22%2F%3E%3Ctext%20x%3D%22167.5%22%20y%3D%22126%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EIntegration%3C%2Ftext%3E%3Crect%20x%3D%22253%22%20y%3D%2261%22%20width%3D%2260%22%20height%3D%2234%22%20rx%3D%226%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%220.13%22%20stroke%3D%22%2364748b%22%20stroke-opacity%3D%220.5%22%2F%3E%3Ctext%20x%3D%22283%22%20y%3D%2282%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EDeploy%3C%2Ftext%3E%3Cg%20fill%3D%22none%22%20stroke%3D%22%2364748b%22%20stroke-width%3D%221.5%22%20stroke-linecap%3D%22round%22%20stroke-linejoin%3D%22round%22%3E%3Cpath%20d%3D%22M82%2073%20L120%2034%22%2F%3E%3Cpath%20d%3D%22M82%2086%20L120%20121%22%2F%3E%3Cpath%20d%3D%22M209%2034%20L247%2073%22%2F%3E%3Cpath%20d%3D%22M209%20121%20L247%2087%22%2F%3E%3C%2Fg%3E%3Ccircle%20cx%3D%22123%22%20cy%3D%2231%22%20r%3D%223%22%20fill%3D%22%2364748b%22%2F%3E%3Ccircle%20cx%3D%22123%22%20cy%3D%22124%22%20r%3D%223%22%20fill%3D%22%2364748b%22%2F%3E%3Ccircle%20cx%3D%22250%22%20cy%3D%2276%22%20r%3D%223%22%20fill%3D%22%2364748b%22%2F%3E%3Ccircle%20cx%3D%22250%22%20cy%3D%2284%22%20r%3D%223%22%20fill%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22160%22%20y%3D%22158%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EUnit%20tests%20%D0%B8%20Integration%20%D0%BC%D0%BE%D0%B3%D1%83%D1%82%20%D0%B2%D1%8B%D0%BF%D0%BE%D0%BB%D0%BD%D1%8F%D1%82%D1%8C%D1%81%D1%8F%20%D0%BF%D0%B0%D1%80%D0%B0%D0%BB%D0%BB%D0%B5%D0%BB%D1%8C%D0%BD%D0%BE%3C%2Ftext%3E%3C%2Fsvg%3E)

**Основные тезисы:**

- Зависимости представляются ориентированным графом.

- Если граф не содержит циклов, это DAG — Directed Acyclic Graph.

- Порядок выполнения определяется Topological Sorting.

- Алгоритм Кана использует `in-degree` и очередь узлов с нулевым количеством входящих зависимостей.

- DFS также позволяет выполнить топологическую сортировку.

- Циклы зависимостей делают корректный порядок выполнения невозможным.

**Сложность:** O(V + E), где V — количество задач, E — количество зависимостей.

**Senior-level нюансы:**

- Topological Sorting определяет допустимый порядок, но не обязательно оптимальное расписание.

- Независимые узлы могут выполняться параллельно.

- Critical Path — самая длинная по суммарной длительности цепочка зависимостей.

- Critical Path определяет минимальное возможное время завершения при неограниченных ресурсах.

- На практике нужны retry policies, idempotency, обработка падений и сохранение состояния зависимостей.

Применение: CI/CD, ETL, workflow engines, оркестрация background jobs.

## 9. Resource-constrained Scheduling

**Задача:** выполнить набор задач, учитывая зависимости и ограниченные ресурсы.

Например:

Обычный текст`Available resources:
CPU = 8 cores
RAM = 16 GB

Job A: CPU 4, RAM 8 GB
Job B: CPU 6, RAM 4 GB
Job C: CPU 2, RAM 8 GB`

**Основные тезисы:**

- Ограничения могут включать CPU, RAM, connections, worker slots, bandwidth.

- Нужно учитывать DAG зависимостей, длительность задач и количество доступных ресурсов.

- Одни задачи могут выполняться параллельно, другие вынуждены ожидать.

- Классическая Resource-Constrained Project Scheduling Problem (RCPSP) — NP-hard.

- Поиск точного оптимума может оказаться слишком дорогим на больших наборах задач.

**Распространённые эвристики:**

- List Scheduling — упорядочивание готовых задач и назначение доступных ресурсов.

- Critical Path Priority — приоритет задач на критическом пути.

- Shortest Job First — короткие задачи раньше.

- Highest Resource Utilization — выбор для эффективного использования ресурсов.

**Senior-level вопросы:**

- Как избежать простаивания CPU при ограничениях RAM?

- Как предотвращать starvation больших задач?

- Как планировать задачи с переменной продолжительностью?

- Как учитывать фактическую, а не заявленную потребность в ресурсах?

Применение: Kubernetes scheduling, распределённые worker pools, batch processing, build systems.

## 10. Bin Packing и эвристические алгоритмы

**Задача:** разместить объекты разного размера в минимальном количестве контейнеров фиксированной вместимости.

Пример:

Обычный текст`Capacity = 10
Items = [6, 4, 5, 5, 3, 7]

Optimal:
Bin 1 = [6, 4]
Bin 2 = [5, 5]
Bin 3 = [3, 7]`

**Основные алгоритмы:**

| Алгоритм | Принцип |
| --- | --- |
| First Fit | Первый контейнер, в который помещается объект |
| Best Fit | Контейнер с минимальным оставшимся местом после добавления |
| First Fit Decreasing (FFD) | Сначала сортировка объектов по убыванию, затем First Fit |
| Best Fit Decreasing (BFD) | Сортировка по убыванию, затем Best Fit |

**Основные тезисы:**

- Bin Packing — NP-hard.

- Жадные алгоритмы работают быстро, но не гарантируют оптимальное решение.

- FFD часто даёт хороший результат и имеет известные гарантии приближения.

- Для многомерных ресурсов (CPU + RAM) применяется Vector Bin Packing.

- Нужно учитывать fragmentation — остающиеся свободные ресурсы, которые сложно использовать.

**Сложность:** FFD можно реализовать за O(n log n) с подходящими структурами данных; наивная реализация с линейным поиском контейнера может потребовать O(n²).

Применение: размещение контейнеров на серверах, оптимизация потребления памяти, распределение batch jobs, упаковка файлов по блокам.

## 11. Fairness vs Throughput в планировании задач

**Основной компромисс:** максимальная производительность системы не всегда означает справедливое распределение ресурсов.

- **Throughput** — количество завершённых задач за единицу времени.

- **Fairness** — насколько справедливо распределяются вычислительные ресурсы и ожидание между задачами, пользователями или группами.

- **Latency** — время выполнения отдельной задачи, включая ожидание.

- **Starvation** — задача слишком долго не получает ресурсов.

Сравнение стратегий:

| Strategy | Преимущество | Недостаток |
| --- | --- | --- |
| FIFO / FCFS | Простота и порядок очереди | Head-of-line blocking |
| SJF | Низкое среднее время завершения при известных длительностях | Долгие задачи могут голодать |
| Round Robin | Более равномерное распределение CPU | Context switching overhead |
| Strict Priority | Быстрая обработка важных задач | Starvation низких приоритетов |
| Weighted Fair Queuing | Управляемые доли ресурсов | Сложность реализации |

**Senior-level нюансы:**

- SJF часто улучшает среднее время ожидания, но ухудшает положение долгих задач.

- Strict Priority может ухудшать P99 latency для низкоприоритетной очереди.

- Round Robin обеспечивает разделение времени CPU, но не гарантирует одинаковое время завершения задач.

- Weighted Fair Queuing подходит для multi-tenant систем.

- Aging и квоты используются для предотвращения starvation.

- Backpressure и bounded queues помогают ограничить накопление работы при перегрузке.

Практический пример: API обслуживает 100 клиентов. Один клиент генерирует 70% запросов. Необходимо выбрать политику распределения ресурсов, которая учитывает SLA остальных клиентов и общую пропускную способность системы.

---

## Краткая шпаргалка по сложности

| Задача / алгоритм | Время | Основная структура |
| --- | --- | --- |
| Merge Intervals | O(n log n) | Sorted Array |
| Check Two Intervals Overlap | O(1) | — |
| Sweep Line | O(n log n) | Sorted Events |
| Meeting Rooms | O(n log n) | Min-Heap |
| Interval Tree Search | O(log n) для одного пересечения | Augmented Balanced BST |
| Priority Scheduling | O(log n) на операцию очереди | Priority Queue |
| Deadline Scheduling | Зависит от постановки задачи | Heap / Sorting / DP |
| Topological Sorting | O(V + E) | Graph + Queue |
| Critical Path in DAG | O(V + E) | DAG + DP |
| Resource-Constrained Scheduling | NP-hard в общем случае | Heuristics |
| Bin Packing | NP-hard в общем случае | Greedy / Approximation |

## Что особенно важно на Senior-собеседовании

Обычно недостаточно назвать алгоритм и его сложность. Важно уметь ответить на четыре вопроса:

1. **Почему выбран этот алгоритм?** Например, почему Priority Queue, а не обычная FIFO Queue?

2. **Когда решение перестанет масштабироваться?** Например, большое количество задач, пересечений или зависимостей.

3. **Какие гарантии оно обеспечивает?** Оптимальное решение, допустимое решение, приближённое решение, fairness, deadlines.

4. **Как реализовать это в production?** Конкурентный доступ, ограничение ресурсов, starvation, retries, cancellation, observability и сохранение состояния.

Наиболее полезные связки с .NET backend: `PriorityQueue` + background workers, `Channel<T>` + backpressure, DAG + orchestration, Interval Tree + бронирование ресурсов, а также bounded concurrency + fairness.
