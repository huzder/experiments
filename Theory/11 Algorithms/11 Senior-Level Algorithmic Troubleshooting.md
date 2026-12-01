# Senior-Level Algorithmic Troubleshooting

| Production-сценарий | Что должен определить кандидат |
| --- | --- |
| Алгоритм работает быстро на 1 000 элементах, но резко деградирует на 1 млн | Асимптотическая сложность, скрытые вложенные операции |
| `Dictionary` потребляет слишком много памяти | Overhead структуры, capacity, альтернативные структуры |
| Сортировка большого массива создаёт значительную нагрузку на GC | Allocations, буферы, in-place и external sorting |
| Очередь задач растёт быстрее, чем обрабатывается | Bounded queue, backpressure, пропускная способность |
| После распараллеливания алгоритм стал медленнее | Contention, synchronization, false sharing, overhead |
| LRU Cache начинает деградировать при высокой конкурентной нагрузке | Lock contention, eviction, partitioning |
| Система не успевает искать дубликаты в потоке событий | Hashing, memory limits, approximate algorithms |
| Поиск по большому набору данных занимает секунды | Индексирование, структуры данных, сложность поиска |
| Приложение падает со StackOverflowException на глубокой рекурсии | Iterative traversal, explicit stack |
| Распределение задач между серверами становится неравномерным | Hot keys, hashing, partition strategies |
