# Данные в UI перезаписываются устаревшим ответом API

**Senior Fullstack .NET Developer — JavaScript Async, Race Conditions, Cancellation**

Типичный сценарий: пользователь быстро меняет фильтры или вводит текст в поиске. UI отправляет несколько запросов к API, ответы приходят в произвольном порядке, и более старый ответ перезаписывает актуальные данные.

## 1. JavaScript Async — асинхронность

Основные тезисы:

- JavaScript выполняет обычный синхронный код последовательно в рамках одного потока исполнения.

- Асинхронные операции (например, `fetch`) не блокируют основной поток во время ожидания ответа.

- `async/await` — синтаксическая абстракция над Promise, а не создание отдельного потока.

- После `await` продолжение функции выполняется через очередь microtasks, когда Promise завершится.

- **Порядок запуска запросов не гарантирует порядок получения ответов.**

- Event Loop управляет выполнением задач и microtasks, но не гарантирует порядок завершения сетевых операций.

Например:

JavaScript

```javascript
async function loadData(query) {
    const response = await fetch(`/api/search?q=${query}`);
    const data = await response.json();

    render(data);
}

loadData("cat");  // Запрос A
loadData("car");  // Запрос B
```

Возможная последовательность:

Хронология выполнения

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%20178%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Ctext%20x%3D%228%22%20y%3D%2228%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E%D0%97%D0%B0%D0%BF%D1%80%D0%BE%D1%81%20A%3C%2Ftext%3E%3Ctext%20x%3D%228%22%20y%3D%2283%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E%D0%97%D0%B0%D0%BF%D1%80%D0%BE%D1%81%20B%3C%2Ftext%3E%3Cline%20x1%3D%2278%22%20y1%3D%2224%22%20x2%3D%22325%22%20y2%3D%2224%22%20stroke%3D%22%239ca3af%22%20stroke-width%3D%221.5%22%20stroke-dasharray%3D%224%203%22%2F%3E%3Cline%20x1%3D%2278%22%20y1%3D%2279%22%20x2%3D%22325%22%20y2%3D%2279%22%20stroke%3D%22%239ca3af%22%20stroke-width%3D%221.5%22%20stroke-dasharray%3D%224%203%22%2F%3E%3Ccircle%20cx%3D%2288%22%20cy%3D%2224%22%20r%3D%225%22%20fill%3D%22%2364748b%22%2F%3E%3Ccircle%20cx%3D%22115%22%20cy%3D%2279%22%20r%3D%225%22%20fill%3D%22%2364748b%22%2F%3E%3Crect%20x%3D%2288%22%20y%3D%2234%22%20width%3D%22200%22%20height%3D%2215%22%20rx%3D%224%22%20fill%3D%22%23eab308%22%20opacity%3D%22.7%22%2F%3E%3Crect%20x%3D%22115%22%20y%3D%2289%22%20width%3D%22104%22%20height%3D%2215%22%20rx%3D%224%22%20fill%3D%22%2316a34a%22%20opacity%3D%22.75%22%2F%3E%3Ccircle%20cx%3D%22288%22%20cy%3D%2224%22%20r%3D%226%22%20fill%3D%22%23ca8a04%22%2F%3E%3Ccircle%20cx%3D%22219%22%20cy%3D%2279%22%20r%3D%226%22%20fill%3D%22%2316a34a%22%2F%3E%3Ctext%20x%3D%22228%22%20y%3D%2270%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3EB%20%D0%B7%D0%B0%D0%B2%D0%B5%D1%80%D1%88%D1%91%D0%BD%3C%2Ftext%3E%3Ctext%20x%3D%22230%22%20y%3D%2217%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3EA%20%D0%B7%D0%B0%D0%B2%D0%B5%D1%80%D1%88%D1%91%D0%BD%3C%2Ftext%3E%3Cpath%20d%3D%22M219%20110%20L219%20126%20L288%20126%20L288%20110%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.5%22%20fill%3D%22none%22%20stroke-dasharray%3D%223%203%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22145%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EB%20%D0%BE%D0%B1%D0%BD%D0%BE%D0%B2%D0%B8%D0%BB%20UI%2C%20%D0%B7%D0%B0%D1%82%D0%B5%D0%BC%20A%20%D0%BF%D0%B5%D1%80%D0%B5%D0%B7%D0%B0%D0%BF%D0%B8%D1%81%D0%B0%D0%BB%20%D0%B5%D0%B3%D0%BE%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%22165%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22%23dc2626%22%3E%D0%98%D1%82%D0%BE%D0%B3%3A%20%D0%BE%D1%82%D0%BE%D0%B1%D1%80%D0%B0%D0%B6%D0%B0%D1%8E%D1%82%D1%81%D1%8F%20%D1%83%D1%81%D1%82%D0%B0%D1%80%D0%B5%D0%B2%D1%88%D0%B8%D0%B5%20%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D0%B5%3C%2Ftext%3E%3C%2Fsvg%3E)

**Главная мысль для собеседования:** `await` обеспечивает последовательность только внутри соответствующей async-функции. Независимые вызовы этой функции могут выполняться конкурентно и завершаться в любом порядке.

## 2. Race Conditions — гонки данных

Race condition — ситуация, когда результат зависит от непредсказуемого порядка выполнения операций.

В JavaScript race condition возможна даже без многопоточности.

Причина: несколько асинхронных операций изменяют одно и то же состояние.

Например:

JavaScript

```javascript
let results = [];

async function search(query) {
    const response = await fetch(`/api/search?q=${query}`);
    results = await response.json();
}
```

Если `search("old")` завершится после `search("new")`, переменная `results` получит устаревшее значение.

### Основные способы решения

**1. Request ID / Sequence Number**

Каждому запросу присваиваем идентификатор. Обрабатываем результат только последнего актуального запроса.

JavaScript

```javascript
let requestId = 0;

async function search(query) {
    const currentId = ++requestId;

    const response = await fetch(`/api/search?q=${query}`);
    const data = await response.json();

    if (currentId !== requestId) {
        return;
    }

    render(data);
}
```

Плюсы: простая логика, гарантирует, что более ранний запрос не перезапишет актуальный результат.

Минус: устаревшие запросы продолжают выполняться и потреблять ресурсы.

**2. Cancellation**

Отменяем предыдущий запрос, когда запускаем новый.

**3. Debounce**

Откладываем запрос, пока пользователь продолжает ввод.

Важно: **debounce не устраняет race conditions полностью**, потому что уже отправленные запросы могут завершиться в неправильном порядке.

**4. Сериализация запросов**

Выполняем следующий запрос только после завершения предыдущего.

Подходит для операций, требующих строгого порядка, но часто нежелательна для поиска: задерживает актуальные результаты.

## 3. Cancellation — отмена асинхронных операций

Основной механизм отмены `fetch` в JavaScript — `AbortController` и `AbortSignal`.

JavaScript

```javascript
let controller;

async function search(query) {
    controller?.abort();

    controller = new AbortController();

    try {
        const response = await fetch(
            `/api/search?q=${query}`,
            { signal: controller.signal }
        );

        const data = await response.json();

        render(data);
    } catch (error) {
        if (error.name === "AbortError") {
            return;
        }

        throw error;
    }
}
```

Основные тезисы:

- `AbortController` позволяет передать сигнал отмены в `fetch`.

- `abort()` сообщает операции, что её необходимо отменить.

- Отмена `fetch` обычно приводит к отклонению Promise с `AbortError`.

- Отмена не означает гарантированного прекращения выполнения запроса на сервере.

- Отмена не откатывает уже выполненные сервером изменения.

- Нужно корректно обрабатывать отмену, не показывая её пользователю как обычную ошибку.

- **Cancellation и защита от устаревших результатов — разные задачи.**

Последний пункт особенно важен.

Даже с `AbortController` возможна ситуация, когда старый запрос уже завершился, а асинхронная обработка его результата ещё выполняется.

Например:

JavaScript

```javascript
const response = await fetch(url, { signal });

const data = await response.json();

await transformData(data);

render(data);
```

Если `transformData` не поддерживает отмену, одного `abort()` недостаточно.

Поэтому в сложных сценариях комбинируют отмену предыдущих запросов и проверку актуальности результата перед обновлением UI.

## 4. Senior-level решение

Для поискового UI обычно используют комбинацию:

1. **Debounce** — сокращает число запросов.

2. **AbortController** — отменяет больше не нужные запросы.

3. **Request ID** — гарантирует применение только актуального результата.

4. **Error handling** — различает отмену и настоящие ошибки.

5. **Cleanup** — предотвращает обновление состояния после уничтожения компонента.

Пример:

JavaScript

```javascript
let controller;
let requestId = 0;

async function search(query) {
    const id = ++requestId;

    controller?.abort();
    controller = new AbortController();

    try {
        const response = await fetch(
            `/api/search?q=${encodeURIComponent(query)}`,
            { signal: controller.signal }
        );

        if (!response.ok) {
            throw new Error(`HTTP ${response.status}`);
        }

        const data = await response.json();

        if (id !== requestId) {
            return;
        }

        render(data);
    } catch (error) {
        if (id !== requestId || error.name === "AbortError") {
            return;
        }

        showError(error);
    }
}
```

Здесь debounce можно добавить на уровне обработчика ввода, а cleanup — на уровне жизненного цикла компонента.

## 5. Дополнительные вопросы уровня Senior

| Вопрос | Ключевой тезис |
| --- | --- |
| Возможна ли гонка в однопоточном JS? | Да, из-за асинхронного чередования операций |
| Поможет ли `await`? | Нет, если вызовы запускаются независимо |
| Решает ли debounce проблему? | Нет, только снижает количество запросов |
| Гарантирует ли AbortController отмену сервера? | Нет |
| Что надёжнее: cancellation или request ID? | Для корректности отображения — проверка актуальности |
| Можно ли использовать Promise.race? | Можно, но он не отменяет проигравшие операции |
| Что делать с ошибкой устаревшего запроса? | Не показывать её вместо состояния нового запроса |
| Что делать при размонтировании компонента? | Отменить запрос и исключить обновление состояния |
| Как тестировать? | Искусственно менять задержки ответов и порядок их завершения |

## 6. Краткий ответ на собеседовании

> Проблема вызвана race condition между независимыми асинхронными HTTP-запросами. Порядок их завершения не обязан соответствовать порядку отправки.
> 
> 
> 
> Я использовал бы debounce для ограничения количества запросов, AbortController для отмены предыдущего запроса и sequence ID для проверки актуальности результата перед обновлением UI.
> 
> 
> 
> При этом cancellation — оптимизация ресурсов, а проверка актуальности — механизм обеспечения корректности UI. Они дополняют друг друга.
> 
> 
> 
> Также важно корректно обрабатывать ошибки, очистку ресурсов при размонтировании компонента и отдельно проверять случаи, когда старый запрос завершается после нового.

**Главный Senior-level тезис:** не следует полагаться на порядок завершения асинхронных операций. Актуальность данных должна проверяться явно в момент изменения состояния UI.
