# JavaScript (ES6+) — Asynchronous JavaScript

Основные тезисы по всем 11 темам для технического интервью Senior Fullstack .NET Developer. Акцент на механизмах работы, распространённых ошибках и нюансах, которые проверяют на Senior-уровне.

## 1. Event Loop

**Event Loop** — механизм, координирующий выполнение JavaScript-кода, задач и микрозадач.

- JavaScript-код в одном агенте выполняется последовательно.

- Синхронный код выполняется до освобождения Call Stack.

- Асинхронные операции обслуживаются возможностями среды выполнения (браузер, Node.js).

- Event Loop выбирает готовые задачи и обеспечивает выполнение микрозадач в соответствующих точках цикла.

- В браузере рендеринг обычно происходит между задачами, а не посреди синхронного выполнения JS.

**Senior-level:** Event Loop не означает, что JavaScript выполняет несколько callback одновременно. Асинхронность не равна многопоточности.

## 2. Call Stack

**Call Stack** — стек вызовов функций, отражающий текущую последовательность выполнения.

- При вызове функции создаётся execution context.

- При завершении функции соответствующий контекст удаляется из стека.

- Синхронный код блокирует дальнейшую обработку задач до завершения.

- Глубокая рекурсия может привести к `RangeError: Maximum call stack size exceeded`.

- После `await` продолжение async-функции выполняется позднее как микрозадача, а не удерживает исходный стек вызовов.

**Senior-level:** `async/await` не переносит CPU-bound вычисления в другой поток. Тяжёлые вычисления могут блокировать Event Loop.

## 3. Microtasks vs Macrotasks

Две важные категории работы в Event Loop.

| Microtasks | Tasks (часто Macrotasks) |
| --- | --- |
| `Promise.then/catch/finally` | `setTimeout` |
| Продолжение после `await` | `setInterval` |
| `queueMicrotask` | DOM events |
| `MutationObserver` | MessageChannel tasks |

- После завершения текущей задачи выполняется очередь микрозадач до её опустошения.

- Микрозадачи, созданные другими микрозадачами, также обрабатываются в рамках того же checkpoint.

- Большое количество микрозадач может задерживать рендеринг и обработку событий.

- `setTimeout(fn, 0)` не гарантирует немедленного выполнения.

### Типичный вопрос на интервью

JavaScript

```javascript
console.log("1");

setTimeout(() => console.log("2"), 0);

Promise.resolve().then(() => console.log("3"));

console.log("4");
```

Результат:

Обычный текст`1
4
3
2`

Причина: сначала синхронный код, затем микрозадачи, затем callback таймера.

## 4. Promise lifecycle

Promise представляет результат операции, который может стать доступным в будущем.

Три состояния:

- `pending` — результат ещё не определён.

- `fulfilled` — операция завершилась успешно.

- `rejected` — операция завершилась с ошибкой.

Основные тезисы:

- После перехода в fulfilled/rejected состояние Promise больше не меняется.

- `then`, `catch`, `finally` возвращают новые Promise.

- `then` может преобразовать значение или вернуть другой Promise.

- Возвращённый Promise перенимает результат асинхронной операции, возвращённой обработчиком.

- Ошибка внутри `then` превращается в rejected Promise следующего звена цепочки.

**Senior-level:** Promise — не сама операция, а объект для наблюдения за её результатом. Отмена Promise и отмена выполняемой операции — разные вещи.

## 5. async/await

`async/await` — синтаксис для работы с Promise, позволяющий писать асинхронный код в последовательном стиле.

- `async`-функция всегда возвращает Promise.

- `await` приостанавливает выполнение текущей async-функции, не блокируя поток.

- Продолжение после `await` выполняется асинхронно.

- `await` работает и с обычными значениями через Promise resolution.

- Ошибки rejected Promise можно обрабатывать через `try/catch`.

### Последовательное vs конкурентное выполнение

JavaScript

```javascript
// Последовательно
const a = await fetchA();
const b = await fetchB();

// Конкурентно
const [a, b] = await Promise.all([
  fetchA(),
  fetchB()
]);
```

В первом случае `fetchB()` вызывается после завершения `fetchA()`. Во втором обе операции запускаются без ожидания завершения первой.

**Senior-level:** `await` внутри цикла может случайно сериализовать независимые операции и существенно увеличить latency.

## 6. Promise.all / allSettled / race / any

| Метод | Поведение |
| --- | --- |
| `Promise.all` | Все успешны → массив результатов; первый rejection → rejection |
| `Promise.allSettled` | Ожидает завершения всех, возвращает статусы и результаты |
| `Promise.race` | Результат первого завершившегося Promise, независимо от успеха |
| `Promise.any` | Первый успешный результат; если все rejected → `AggregateError` |

Важные нюансы:

- `Promise.all` сохраняет порядок результатов по входному массиву.

- При rejection `Promise.all` остальные операции автоматически не отменяются.

- `Promise.race` можно использовать для timeout-механизма, но timeout сам по себе не отменяет операцию.

- `Promise.any` полезен для получения первого успешного результата из альтернативных источников.

**Senior-level:** `Promise.all` не ограничивает concurrency. Для тысяч операций нужен concurrency limiter или worker pool.

## 7. Error propagation

Ошибки в асинхронном JavaScript распространяются через rejected Promise.

JavaScript

```javascript
async function load() {
  throw new Error("Failed");
}

try {
  await load();
} catch (error) {
  console.error(error);
}
```

Основные тезисы:

- `throw` внутри async-функции приводит к rejected Promise.

- Ошибка распространяется по Promise chain до обработчика rejection.

- `catch` может восстановить выполнение, вернув значение.

- Повторный `throw` продолжает распространение ошибки.

- `finally` выполняется независимо от результата, но сам может изменить итог цепочки, если выбросит ошибку.

**Senior-level:** Внешний `try/catch` не перехватит асинхронную ошибку Promise, который был запущен, но не `await`-нут и не возвращён.

## 8. Unhandled Promise Rejections

Возникают, когда Promise отклоняется, а обработчик rejection не прикреплён вовремя.

JavaScript

```javascript
async function execute() {
  throw new Error("Failed");
}

execute(); // Promise проигнорирован
```

- В браузере существует событие `unhandledrejection`.

- В Node.js существует событие `unhandledRejection`.

- Поведение необработанных rejection зависит от среды выполнения и конфигурации.

- В современных конфигурациях Node.js необработанный rejection может завершить процесс.

- Fire-and-forget операции требуют явной стратегии обработки ошибок.

**Senior-level:** Не стоит использовать `async` callbacks без учёта того, кто наблюдает возвращённый Promise. Например, `array.forEach(async () => ...)` не ожидает завершения операций.

## 9. Cancellation через AbortController

`AbortController` — стандартный механизм кооперативной отмены поддерживающих его асинхронных операций.

JavaScript

```javascript
const controller = new AbortController();

const promise = fetch("/api/data", {
  signal: controller.signal
});

controller.abort();
```

- `AbortController` предоставляет `signal`.

- `abort()` сигнализирует об отмене.

- `fetch` поддерживает `AbortSignal`.

- Отмена обычно приводит к rejection с `AbortError`, если причина отмены не переопределена.

- `AbortSignal.timeout(ms)` позволяет создавать сигнал с таймаутом.

- `AbortSignal.any([...])` объединяет несколько сигналов.

**Senior-level:** Отмена HTTP-запроса на клиенте не гарантирует прекращение обработки запроса сервером.

## 10. Concurrency vs Parallelism

**Concurrency** — несколько операций находятся в процессе выполнения в пересекающиеся интервалы времени.

**Parallelism** — несколько операций физически выполняются одновременно.

| Concurrency | Parallelism |
| --- | --- |
| Перекрытие выполнения операций | Одновременное выполнение |
| Может работать в одном потоке | Требует нескольких вычислительных ресурсов |
| Типично для async I/O | Типично для Web Workers / Worker Threads |
| Помогает эффективно ожидать I/O | Помогает ускорять CPU-bound работу |

Пример: несколько `fetch()` могут выполняться конкурентно, пока основной JavaScript-поток свободен для другой работы.

**Senior-level:** `Promise.all` обеспечивает композицию конкурентных операций, но не создаёт потоки и не гарантирует параллельное выполнение JavaScript-кода.

## 11. Race conditions в асинхронном JS

Race condition возникает, когда итог зависит от непредсказуемого порядка завершения операций.

### Пример

JavaScript

```javascript
async function search(query) {
  const response = await fetch(`/api/search?q=${query}`);
  const data = await response.json();

  render(data);
}

search("a");
search("abc");
```

Если запрос `"a"` завершится позже `"abc"`, устаревшие данные перезапишут актуальные.

### Способы решения

- `AbortController` — отменять предыдущий запрос.

- Request ID / sequence number — игнорировать устаревшие результаты.

- Сериализация операций — выполнять зависимые изменения последовательно.

- Mutex / semaphore — управлять доступом к общему состоянию.

- Версионирование состояния — применять результат только при совпадении ожидаемой версии.

**Senior-level:** Race conditions возможны даже в однопоточном JavaScript, потому что асинхронные операции могут завершаться в произвольном порядке.

---

## Что особенно важно на Senior-интервью

Для этого блока стоит уметь без подготовки объяснить:

1. Почему `Promise.then()` выполняется раньше `setTimeout(..., 0)` в обычном сценарии.

2. Почему `async/await` не создаёт отдельный поток.

3. Чем `Promise.all` отличается от `Promise.allSettled`, `race` и `any`.

4. Почему `Promise.all` не отменяет остальные операции после первой ошибки.

5. Почему `forEach(async ...)` часто является ошибкой.

6. Как ограничить количество одновременно выполняемых HTTP-запросов.

7. Как реализовать timeout с реальной отменой `fetch`.

8. Как избежать race condition при поиске с автодополнением.

9. Как правильно обрабатывать ошибки fire-and-forget операций.

10. Когда нужны Web Workers вместо `async/await`.

Ключевой критерий Senior-уровня — не только знание API Promise, но и понимание **порядка выполнения, управления concurrency, отмены операций и корректности асинхронного состояния**.

---

# Event Loop и Rendering Pipeline в JavaScript

**Event Loop** управляет выполнением JavaScript-задач и микрозадач, а **Rendering Pipeline** отвечает за преобразование DOM/CSS в пиксели на экране.

Главное: они взаимодействуют, но **Event Loop не гарантирует рендеринг после каждой задачи**.

## 1. Как устроен Event Loop

Упрощённая схема одного цикла браузерного Event Loop:

**1. Task (Macrotask)**

Выполнение JS: script, setTimeout, обработчики событий

**2. Microtask checkpoint**

Promise.then, await continuation, queueMicrotask

Очередь выполняется до опустошения

3. Rendering opportunity (если есть)

requestAnimationFrame → Style → Layout → Paint → Composite

**4. Следующая итерация Event Loop**

Следующая задача, если она доступна

Это концептуальная схема. Реальный браузер может пропустить rendering opportunity, а порядок отдельных внутренних этапов зависит от реализации.

## 2. Rendering Pipeline

Когда JavaScript меняет DOM или CSS, браузер должен обновить визуальное представление страницы.

JS

DOM changes

Style

CSS calculation

Layout

Geometry

Paint

Drawing

Composite

Layers

### Основные этапы

1. **JavaScript** — изменение DOM, классов, стилей, состояния.

2. **Style calculation** — вычисление применяемых CSS-правил.

3. **Layout (Reflow)** — расчёт размеров и расположения элементов.

4. **Paint** — подготовка команд рисования текста, фонов, границ и прочего.

5. **Composite** — объединение слоёв для формирования изображения.

Не каждое изменение проходит все этапы.

| Изменение | Типичная работа браузера |
| --- | --- |
| `width`, `height` | Style → Layout → Paint → Composite |
| `background-color` | Style → Paint → Composite |
| `transform` | Style → Composite, если элемент композитится отдельно |
| `opacity` | Style → Composite, при подходящих условиях |

`transform` и `opacity` часто предпочтительнее для анимаций, потому что позволяют избежать Layout и Paint на каждом кадре.

## 3. Как Event Loop влияет на рендеринг

Рассмотрим:

JavaScript

```javascript
const box = document.querySelector("#box");

box.style.width = "100px";

Promise.resolve().then(() => {
  box.style.width = "200px";
});

setTimeout(() => {
  box.style.width = "300px";
}, 0);
```

Что происходит:

1. Синхронно устанавливаем `100px`.

2. Выполняется микрозадача, устанавливающая `200px`.

3. Браузер получает возможность обновить отображение.

4. Позже выполняется callback таймера, устанавливающий `300px`.

Но **пользователь не обязательно увидит промежуточное состояние `200px`**. Браузер может выполнить таймер до следующего фактического обновления экрана.

DOM может измениться несколько раз, но браузер обычно стремится объединить визуальные обновления.

## 4. requestAnimationFrame и частота кадров

`requestAnimationFrame` (rAF) позволяет запланировать callback перед следующим обновлением отображения.

При частоте 60 Hz бюджет одного кадра составляет примерно:

$$
1000 / 60 \approx 16.67 \text{ ms}
$$

При 120 Hz:

$$
1000 / 120 \approx 8.33 \text{ ms}
$$

В этот бюджет входят не только JavaScript, но и необходимые операции браузера.

Условный бюджет кадра при 60 Hz

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%2065%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%220%22%20y%3D%225%22%20width%3D%22120%22%20height%3D%2224%22%20rx%3D%223%22%20fill%3D%22%2364748b%22%2F%3E%3Crect%20x%3D%22120%22%20y%3D%225%22%20width%3D%2265%22%20height%3D%2224%22%20fill%3D%22%230d9488%22%2F%3E%3Crect%20x%3D%22185%22%20y%3D%225%22%20width%3D%22100%22%20height%3D%2224%22%20fill%3D%22%23d97706%22%2F%3E%3Crect%20x%3D%22285%22%20y%3D%225%22%20width%3D%2255%22%20height%3D%2224%22%20rx%3D%223%22%20fill%3D%22%2394a3b8%22%2F%3E%3Cg%20fill%3D%22%23ffffff%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%3E%3Ctext%20x%3D%2260%22%20y%3D%2221%22%3EJS%206ms%3C%2Ftext%3E%3Ctext%20x%3D%22152%22%20y%3D%2221%22%3ELayout%3C%2Ftext%3E%3Ctext%20x%3D%22235%22%20y%3D%2221%22%3EPaint%205ms%3C%2Ftext%3E%3C%2Fg%3E%3Cg%20fill%3D%22currentColor%22%20font-size%3D%2210%22%3E%3Ctext%20x%3D%220%22%20y%3D%2249%22%3E0%20ms%3C%2Ftext%3E%3Ctext%20x%3D%22340%22%20y%3D%2249%22%20text-anchor%3D%22end%22%3E16.67%20ms%3C%2Ftext%3E%3Ctext%20x%3D%22312%22%20y%3D%2261%22%20text-anchor%3D%22middle%22%3EOther%3C%2Ftext%3E%3C%2Fg%3E%3C%2Fsvg%3E)Иллюстративное распределение времени, не реальные замеры.

Если основной поток занят слишком долго, браузер может пропустить кадр. Это приводит к jank — визуальным рывкам интерфейса.

## 5. Почему Promise не позволяет дождаться рендеринга

JavaScript

```javascript
element.style.display = "block";

await Promise.resolve();

doHeavyWork();
```

`await Promise.resolve()` отдаёт управление, но продолжение выполняется как microtask.

Поэтому `doHeavyWork()` может начаться **до того, как браузер успеет отрисовать элемент**.

Для работы перед следующим кадром:

JavaScript

```javascript
requestAnimationFrame(() => {
  updateAnimation();
});
```

Но важно: callback rAF тоже выполняется до рендеринга. Если внутри него запустить тяжёлые вычисления, они задержат кадр.

## 6. Forced Synchronous Layout (Layout Thrashing)

Одна из классических проблем производительности frontend.

JavaScript

```javascript
element.style.width = "200px";

const width = element.offsetWidth;
```

Изменение `width` может инвалидировать Layout.

Чтение `offsetWidth` требует актуальных геометрических данных. Поэтому браузер может быть вынужден синхронно пересчитать стили и Layout.

Особенно плохо:

JavaScript

```javascript
for (const element of elements) {
  element.style.width = "200px";
  console.log(element.offsetWidth);
}
```

Здесь чтения и записи перемешаны, что может вызывать повторные Layout.

Предпочтительнее группировать операции:

JavaScript

```javascript
const widths = elements.map(el => el.offsetWidth);

elements.forEach((el, i) => {
  el.style.width = `${widths[i] + 10}px`;
});
```

Сначала читаем геометрию, затем изменяем DOM.

## 7. Microtask starvation

JavaScript

```javascript
function loop() {
  queueMicrotask(loop);
}

loop();
```

Микрозадачи непрерывно создают новые микрозадачи.

Поскольку очередь должна быть опустошена, браузер может не получить возможности перейти к рендерингу или обработке следующих задач.

Это называется **microtask starvation**.

Аналогичная проблема возникает при длительном синхронном JavaScript:

JavaScript

```javascript
while (true) {
  // Main thread blocked
}
```

В обоих случаях UI перестаёт реагировать, хотя причины на уровне планирования отличаются.

## 8. Частые вопросы на Senior-интервью

Когда Event Loop предоставляет rendering opportunity. Не после каждого изменения DOM и не обязательно после каждой task.

---

---

---

---

---

---

**Главное для собеседования:** JavaScript выполняет задачи и микрозадачи, браузер самостоятельно выбирает моменты для обновления изображения, а длительный JS, микрозадачи и принудительный Layout могут мешать поддерживать стабильный FPS.

---

# JavaScript (ES6+) — Asynchronous JavaScript

Краткий конспект по 11 темам для Senior Fullstack .NET Developer. Основной акцент — механизмы выполнения, типичные ошибки и нюансы, которые важно понимать на собеседовании.

## 1. Event Loop

Event Loop координирует выполнение JavaScript, обработку задач, микрозадач и взаимодействие с браузерным рендерингом.

- Синхронный JS выполняется в Call Stack.

- Асинхронные операции (таймеры, сеть, события) обслуживаются средой выполнения.

- Callback попадает в соответствующую очередь, когда становится готов к выполнению.

- После задачи выполняется microtask checkpoint.

- Браузер может выполнить rendering update, но не обязан делать это после каждой задачи.

**Senior-нюанс:** тяжёлый синхронный JS или бесконечная цепочка микрозадач блокируют обработку пользовательских событий и обновление интерфейса.

## 2. Call Stack

Call Stack — стек текущих вызовов функций.

- Вызов функции добавляет execution context.

- Завершение функции удаляет его из стека.

- Глубокая рекурсия может вызвать stack overflow.

- `await` приостанавливает async-функцию, освобождая стек для другой работы.

- Асинхронные callback выполняются с новым стеком вызовов.

**Senior-нюанс:** `async` не означает выполнение в отдельном потоке. CPU-bound вычисления по-прежнему могут блокировать главный поток.

## 3. Microtasks vs Macrotasks

| Microtasks | Tasks (Macrotasks) |
| --- | --- |
| `Promise.then()` | `setTimeout()` |
| `Promise.catch()` | `setInterval()` |
| `queueMicrotask()` | DOM events |
| Продолжение после `await` | MessageChannel callbacks |

После завершения текущего синхронного выполнения браузер обрабатывает микрозадачи до опустошения очереди.

JavaScript

```javascript
console.log("A");

setTimeout(() => console.log("B"), 0);

Promise.resolve().then(() => console.log("C"));

console.log("D");
```

Результат: `A D C B`.

**Senior-нюанс:** `setTimeout(fn, 0)` не гарантирует немедленного выполнения, а бесконечное создание микрозадач может вызвать starvation.

## 4. Promise lifecycle

Promise имеет три состояния:

- `pending` — ожидает результата.

- `fulfilled` — успешно завершён.

- `rejected` — завершён с ошибкой.

После перехода в fulfilled или rejected состояние не меняется.

- `then()` возвращает новый Promise.

- `catch()` обрабатывает rejection.

- `finally()` выполняется при любом результате.

- Возвращение Promise из `then()` позволяет строить асинхронные цепочки.

**Senior-нюанс:** Promise — представление результата, а не сама операция. Отклонение или игнорирование Promise не останавливает выполняющийся HTTP-запрос.

## 5. async/await

`async/await` — синтаксическая абстракция над Promise.

JavaScript

```javascript
async function load() {
  const response = await fetch("/api/data");
  return response.json();
}
```

- `async` всегда возвращает Promise.

- `await` приостанавливает выполнение функции, но не блокирует поток.

- Rejection можно перехватывать через `try/catch`.

- Последовательные `await` могут случайно сериализовать независимые операции.

JavaScript

```javascript
// Последовательно
const a = await getA();
const b = await getB();

// Конкурентно
const [a, b] = await Promise.all([getA(), getB()]);
```

**Senior-нюанс:** `await` не делает вычисления параллельными. Для CPU-bound работы в браузере используют Web Workers.

## 6. Promise combinators

| Метод | Поведение |
| --- | --- |
| `Promise.all` | Все успешны или rejection при первой ошибке |
| `Promise.allSettled` | Дожидается всех результатов |
| `Promise.race` | Первый завершившийся Promise |
| `Promise.any` | Первый успешный Promise |

Важные детали:

- `Promise.all` сохраняет порядок входных элементов.

- Ошибка в `Promise.all` не отменяет остальные операции.

- `Promise.any` выдаёт `AggregateError`, если все операции завершились с ошибкой.

- `Promise.race` часто применяют для timeout, но без реальной отмены исходной операции.

**Senior-нюанс:** `Promise.all` с 10 000 HTTP-запросов не ограничивает concurrency. Нужен concurrency limiter.

## 7. Error propagation

JavaScript

```javascript
async function execute() {
  throw new Error("Failed");
}

try {
  await execute();
} catch (error) {
  console.error(error);
}
```

- `throw` внутри async-функции превращается в rejected Promise.

- Ошибка распространяется по Promise chain.

- `catch` может обработать ошибку и восстановить выполнение.

- `finally` выполняется независимо от результата, но сам может выбросить ошибку.

**Senior-нюанс:** `try/catch` не перехватит асинхронную ошибку из Promise, который не был `await`-нут или возвращён в цепочку.

## 8. Unhandled Promise Rejections

JavaScript

```javascript
async function process() {
  throw new Error("Failed");
}

process(); // Rejection не обработан
```

- В браузере существует событие `unhandledrejection`.

- В Node.js — `unhandledRejection`.

- В зависимости от настроек Node.js необработанный rejection может завершить процесс.

- Fire-and-forget операции должны самостоятельно обрабатывать ошибки.

Типичная ошибка:

JavaScript

```javascript
items.forEach(async item => {
  await processItem(item);
});
```

`forEach` не ожидает завершения async-callback.

Правильная альтернатива для независимых операций:

JavaScript

```javascript
await Promise.all(items.map(processItem));
```

## 9. Cancellation через AbortController

JavaScript

```javascript
const controller = new AbortController();

const promise = fetch("/api/data", {
  signal: controller.signal
});

controller.abort();
```

- `AbortController` создаёт `AbortSignal`.

- `abort()` отправляет сигнал отмены.

- `fetch` поддерживает отмену через сигнал.

- `AbortSignal.timeout(ms)` позволяет задать таймаут.

- `AbortSignal.any()` объединяет несколько сигналов.

**Senior-нюанс:** отмена запроса на клиенте не гарантирует остановку его обработки на сервере. Отмена кооперативная.

## 10. Concurrency vs Parallelism

**Concurrency** — несколько операций выполняются с перекрытием по времени.

**Parallelism** — несколько операций действительно исполняются одновременно.

| Concurrency | Parallelism |
| --- | --- |
| Перекрытие выполнения | Физическая одновременность |
| Возможна в одном потоке | Требует нескольких вычислительных ресурсов |
| Типично для async I/O | Типично для Web Workers |
| Улучшает использование времени ожидания | Ускоряет CPU-bound задачи |

**Senior-нюанс:** `Promise.all` обеспечивает композицию конкурентных операций, но не создаёт потоки.

## 11. Race conditions

Race condition возникает, когда результат зависит от порядка завершения асинхронных операций.

JavaScript

```javascript
async function search(query) {
  const response = await fetch(`/api/search?q=${query}`);
  const data = await response.json();

  render(data);
}

search("a");
search("abc");
```

Если первый запрос завершится позже второго, устаревшие данные перезапишут актуальные.

Способы решения:

- `AbortController` — отмена предыдущего запроса.

- Request ID — игнорирование устаревших результатов.

- Сериализация — последовательное выполнение зависимых операций.

- Mutex/Semaphore — контроль доступа к общему состоянию.

- Версионирование — применение результата только при актуальной версии.

**Senior-нюанс:** race conditions возможны даже в однопоточном JavaScript.

---

## Самопроверка перед собеседованием

Вопрос 1 из 7

Senior JavaScript

Почему Promise.then выполняется раньше setTimeout(fn, 0)?

Для Senior-уровня особенно важно понимать не только API, но и порядок выполнения кода, обработку ошибок, ограничение concurrency, отмену операций и предотвращение race conditions.
