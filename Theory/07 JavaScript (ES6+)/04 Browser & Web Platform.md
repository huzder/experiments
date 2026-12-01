# JavaScript (ES6+) — Browser & Web Platform

Основные тезисы по всем 12 темам для технического собеседования Senior Fullstack .NET Developer. Акцент на механизмы работы браузера, практические особенности и типичные вопросы интервью.

## 1. DOM / BOM

**DOM (Document Object Model)** — объектное представление HTML-документа в виде дерева узлов, доступного для JavaScript.

- `document.querySelector()` — поиск первого подходящего элемента.

- `querySelectorAll()` — статическая коллекция элементов (`NodeList`).

- `getElementsByClassName()` — живая коллекция (`HTMLCollection`).

- `append`, `remove`, `replaceChildren` — изменение дерева DOM.

- `textContent` — работа с текстом, `innerHTML` — парсинг HTML, потенциальный XSS.

- Изменения DOM могут приводить к перерасчёту стилей, layout и перерисовке.

**BOM (Browser Object Model)** — интерфейсы взаимодействия с браузером вне самого документа.

- `window` — глобальный объект браузерного контекста.

- `location` — текущий URL и навигация.

- `history` — история переходов.

- `navigator` — сведения о браузере и доступные Web API.

- `screen` — характеристики экрана.

- `localStorage`, `sessionStorage`, timers.

**На интервью:** DOM — стандартизированная модель документа, BOM — собирательный термин для браузерных API, а не единая формальная спецификация.

## 2. Browser Rendering Pipeline

Браузер преобразует HTML, CSS и JavaScript в изображение на экране.

**HTML → DOM**

Парсинг документа

**CSS → CSSOM**

Парсинг стилей

**Style → Layout**

Вычисление стилей, размеров и положения элементов

**Paint → Composite**

Отрисовка и объединение слоёв

Это упрощённая схема: DOM и CSSOM строятся частично параллельно, а последующие обновления не всегда проходят все этапы.

Важные моменты:

- JavaScript может блокировать HTML parsing (обычный синхронный `script`).

- `defer` откладывает выполнение внешнего скрипта до завершения парсинга HTML.

- `async` позволяет выполнять скрипт после его загрузки, без гарантированного порядка относительно других async-скриптов.

- `requestAnimationFrame` позволяет запланировать callback перед следующим обновлением изображения.

- Изменения `transform` и `opacity` часто обрабатываются на этапе compositing без повторного layout.

**На интервью:** браузер не обязательно выполняет весь rendering pipeline при каждом изменении DOM. Он пытается минимизировать необходимую работу.

## 3. Reflow / Repaint

**Reflow (Layout)** — пересчёт геометрии элементов: размеров, координат и взаимного расположения.

**Repaint (Paint)** — повторная отрисовка визуального содержимого без обязательного изменения геометрии.

| Изменение | Типичное последствие |
| --- | --- |
| `width`, `height` | Layout + Paint |
| `margin`, `padding` | Layout + Paint |
| `background-color` | Paint |
| `color` | Paint |
| `transform` | Часто только Composite |
| `opacity` | Часто только Composite |

Главная проблема — **layout thrashing**, когда JavaScript чередует запись стилей и чтение геометрии.

JavaScript

```javascript
for (const element of elements) {
  element.style.width = "200px";
  console.log(element.offsetWidth);
}
```

Чтение `offsetWidth` может принудительно инициировать layout.

Лучше группировать чтения и записи:

JavaScript

```javascript
const widths = elements.map(el => el.offsetWidth);

elements.forEach((el, i) => {
  el.style.width = `${widths[i] + 10}px`;
});
```

**На интервью:** основная оптимизация — сокращение синхронных перерасчётов layout, а не минимизация количества любых DOM-операций.

## 4. Event Bubbling / Capturing

DOM-события распространяются по дереву элементов в три фазы:

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%20184%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%2218%22%20y%3D%2212%22%20width%3D%22304%22%20height%3D%22160%22%20rx%3D%229%22%20fill%3D%22none%22%20stroke%3D%22%238b96a5%22%20stroke-width%3D%222%22%2F%3E%3Ctext%20x%3D%2227%22%20y%3D%2229%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3Edocument%3C%2Ftext%3E%3Crect%20x%3D%2257%22%20y%3D%2247%22%20width%3D%22226%22%20height%3D%22107%22%20rx%3D%229%22%20fill%3D%22none%22%20stroke%3D%22%23448bc5%22%20stroke-width%3D%222%22%2F%3E%3Ctext%20x%3D%2266%22%20y%3D%2264%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3Ediv%3C%2Ftext%3E%3Crect%20x%3D%2298%22%20y%3D%2284%22%20width%3D%22144%22%20height%3D%2251%22%20rx%3D%229%22%20fill%3D%22none%22%20stroke%3D%22%2319876b%22%20stroke-width%3D%222%22%2F%3E%3Ctext%20x%3D%22107%22%20y%3D%22101%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3Ebutton%20(target)%3C%2Ftext%3E%3Cpath%20d%3D%22M%2040%2035%20V%20112%20H%2088%22%20stroke%3D%22%23438bd0%22%20stroke-width%3D%222.5%22%20stroke-dasharray%3D%225%203%22%20fill%3D%22none%22%2F%3E%3Cpath%20d%3D%22M%2088%20112%20l-7%20-4%20v8%20Z%22%20fill%3D%22%23438bd0%22%2F%3E%3Cpath%20d%3D%22M%20252%20111%20H%20299%20V%2034%22%20stroke%3D%22%2319876b%22%20stroke-width%3D%222.5%22%20fill%3D%22none%22%2F%3E%3Cpath%20d%3D%22M%20299%2034%20l-5%208%20h10%20Z%22%20fill%3D%22%2319876b%22%2F%3E%3C%2Fsvg%3E)

Capturing: сверху вниз

Bubbling: снизу вверх

- Capturing — от `window`/`document` к целевому элементу.

- Target — обработка на целевом элементе.

- Bubbling — распространение обратно к предкам (если событие всплывает).

JavaScript

```javascript
parent.addEventListener("click", handler, true);  // capture
parent.addEventListener("click", handler, false); // bubble
```

Важные методы:

- `stopPropagation()` — прекращает дальнейшее распространение события.

- `stopImmediatePropagation()` — дополнительно прекращает выполнение остальных обработчиков на текущем узле.

- `preventDefault()` — отменяет стандартное действие браузера, если событие допускает отмену.

- `event.target` — исходная цель события.

- `event.currentTarget` — элемент, на котором выполняется обработчик.

**На интервью:** `preventDefault()` не останавливает bubbling, а `stopPropagation()` не отменяет стандартное действие браузера.

## 5. Event Delegation

**Event Delegation** — установка одного обработчика на общего предка вместо отдельных обработчиков на дочерних элементах.

JavaScript

```javascript
document.querySelector("#list")
  .addEventListener("click", event => {
    const button = event.target.closest("button");

    if (!button || !event.currentTarget.contains(button))
      return;

    console.log(button.dataset.id);
  });
```

Преимущества:

- Меньше зарегистрированных обработчиков.

- Работает с динамически добавленными дочерними элементами.

- Централизует обработку событий.

Ограничения:

- Не все события всплывают (`focus`, `blur`); для них можно использовать `focusin`/`focusout`.

- `closest()` может найти элемент за пределами нужного контейнера — поэтому полезна проверка `contains`.

- Shadow DOM может изменять видимый путь события и `target`.

**На интервью:** делегирование основано на распространении событий, а не на автоматической подписке на новые элементы.

## 6. Fetch API

`fetch()` — браузерный API выполнения HTTP-запросов, возвращающий `Promise<Response>`.

JavaScript

```javascript
const controller = new AbortController();

const response = await fetch("/api/users", {
  method: "GET",
  signal: controller.signal
});

if (!response.ok) {
  throw new Error(`HTTP ${response.status}`);
}

const users = await response.json();
```

Ключевые особенности:

- `fetch()` не отклоняет Promise автоматически для HTTP 400/500.

- Promise отклоняется при сетевой ошибке, отмене и некоторых других ошибках запроса.

- `response.json()` — асинхронное чтение и парсинг body.

- Тело ответа обычно можно прочитать только один раз.

- `AbortController` позволяет отменить запрос и связанное чтение ответа.

- `credentials` управляет отправкой cookies и других credentials для запросов.

Потоковая обработка:

JavaScript

```javascript
const reader = response.body.getReader();
```

`ReadableStream` позволяет читать данные по частям, не буферизуя весь ответ.

**На интервью:** отличие `fetch` от Axios: у Axios есть дополнительная обработка ответов, interceptors, timeout-конфигурация и другие возможности библиотеки.

## 7. HTTP Caching

HTTP-кеширование снижает количество сетевых запросов, задержку и нагрузку на сервер.

Основные заголовки:

| Заголовок | Назначение |
| --- | --- |
| `Cache-Control: max-age=3600` | Ответ считается свежим 3600 секунд |
| `Cache-Control: no-cache` | Перед повторным использованием нужна revalidation |
| `Cache-Control: no-store` | Не сохранять ответ в HTTP-кеше |
| `Cache-Control: private` | Не сохранять в shared cache |
| `ETag` | Валидатор версии ресурса |
| `Last-Modified` | Время изменения ресурса |
| `Vary` | Какие request headers влияют на cache key |

Пример conditional request:

http`GET /api/products/42
If-None-Match: "v3"`

Если представление ресурса не изменилось:

http`HTTP/1.1 304 Not Modified
ETag: "v3"`

Браузер может использовать сохранённое тело ответа.

Важно:

- `no-cache` не означает отсутствие хранения.

- `no-store` не является механизмом удаления уже сохранённых копий.

- `ETag` позволяет проверять актуальность, а не гарантирует отсутствие сетевого запроса.

- Версионированные статические ресурсы обычно кешируют с большим `max-age` и `immutable`.

**На интервью:** обязательно различать freshness, revalidation и cache invalidation.

## 8. LocalStorage / SessionStorage / Cookies

| Свойство | localStorage | sessionStorage | Cookies |
| --- | --- | --- | --- |
| Время жизни | До удаления или очистки | Обычно до закрытия вкладки | По `Expires` / `Max-Age` или до окончания сессии |
| Доступ из JS | Да | Да | Да, кроме HttpOnly |
| Отправка с HTTP | Нет | Нет | Автоматически по правилам cookies |
| API | Синхронный | Синхронный | `document.cookie`, Cookie Store API |
| Объём | Обычно несколько МБ | Обычно несколько МБ | Обычно около 4 КБ на cookie |

Важные моменты:

- `localStorage` и `sessionStorage` доступны JavaScript и не подходят для хранения секретов, которые нужно защитить от XSS.

- `HttpOnly` запрещает чтение cookie через JavaScript, но не предотвращает использование cookie браузером в запросах.

- `Secure` ограничивает передачу cookie защищёнными соединениями с некоторыми оговорками для localhost.

- `SameSite` управляет отправкой cookie в cross-site контексте.

- Для больших структурированных данных лучше использовать IndexedDB.

- `localStorage` синхронный и при интенсивной работе способен блокировать main thread.

**На интервью:** для browser-based authentication нередко используют `HttpOnly; Secure; SameSite` cookie, но необходимо учитывать CSRF и архитектуру приложения.

## 9. CORS

**Cross-Origin Resource Sharing** — механизм, позволяющий серверу явно разрешить браузерному JavaScript читать cross-origin ответы.

Origin определяется тройкой:

`scheme + hostname + port`

Например, `https://example.com` и `https://api.example.com` — разные origins.

Основные заголовки:

http`Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Allow-Credentials: true`

**Preflight** — предварительный `OPTIONS` запрос для проверки разрешений при определённых cross-origin запросах.

Важные тезисы:

- CORS применяется браузером, а не является общей защитой HTTP API от любых клиентов.

- Postman и серверные HTTP-клиенты обычно не применяют браузерные ограничения CORS.

- При credentialed CORS нельзя использовать `Access-Control-Allow-Origin: *`.

- CORS не заменяет authentication и authorization.

- Простой cross-origin запрос может отправляться без preflight, но браузер всё равно проверяет разрешение читать ответ.

- CORS и Same-Origin Policy взаимосвязаны, но не идентичны.

**На интервью:** CORS не запрещает отправку всех cross-origin запросов. Он в первую очередь ограничивает доступ JavaScript к ответам.

## 10. Browser Security: XSS / CSRF / CSP

### XSS (Cross-Site Scripting)

Внедрение вредоносного JavaScript или HTML в контекст доверенного сайта.

Типы:

- Stored XSS — payload хранится на сервере.

- Reflected XSS — payload отражается в ответе.

- DOM-based XSS — уязвимость возникает при обработке данных клиентским кодом.

Основная защита:

- Контекстно-зависимое экранирование вывода.

- Безопасные DOM API, например `textContent`.

- Sanitization для HTML, который действительно нужно отображать.

- CSP как дополнительный уровень защиты.

### CSRF (Cross-Site Request Forgery)

Злоумышленник инициирует нежелательный запрос из браузера пользователя, который уже аутентифицирован на целевом сайте.

Типичные средства защиты:

- Anti-forgery tokens.

- `SameSite` cookies.

- Проверка `Origin` или `Referer`, где применимо.

- Дополнительная проверка нестандартных request headers/API-дизайн.

### CSP (Content Security Policy)

Политика ограничения источников скриптов, стилей и других ресурсов.

http`Content-Security-Policy: default-src 'self'; script-src 'self'`

CSP снижает вероятность успешной эксплуатации XSS, но не заменяет безопасную обработку данных.

**На интервью:** XSS связан с выполнением внедрённого кода, CSRF — с использованием браузером полномочий пользователя. CORS сам по себе не является надёжной защитой от CSRF.

## 11. Web Workers

**Web Workers** позволяют выполнять JavaScript вне основного UI thread.

JavaScript

```javascript
// main.js
const worker = new Worker("/worker.js");

worker.postMessage({ value: 42 });

worker.onmessage = event => {
  console.log(event.data);
};
```

JavaScript

```javascript
// worker.js
self.onmessage = event => {
  const result = event.data.value * 2;
  self.postMessage(result);
};
```

Ключевые особенности:

- Worker выполняется в отдельном execution context.

- Не имеет прямого доступа к DOM.

- Общается с основным потоком через `postMessage`.

- Данные обычно передаются через structured clone algorithm.

- Transferable objects позволяют передавать владение некоторыми ресурсами без копирования их содержимого.

- `SharedArrayBuffer` и `Atomics` позволяют организовать разделяемую память при выполнении необходимых требований безопасности.

- Workers полезны для CPU-heavy вычислений, парсинга и обработки больших массивов данных.

**На интервью:** Web Worker — это не аналог `async/await`. Worker позволяет вынести вычисления с main thread, тогда как `async/await` сам по себе не создаёт параллельное выполнение JavaScript.

## 12. Memory Leaks в браузере

JavaScript использует Garbage Collector, но утечки памяти возможны, когда объекты остаются достижимыми, хотя больше не нужны.

Типичные причины:

- Неудалённые event listeners.

- Активные интервалы и таймеры.

- Замыкания, удерживающие большие объекты.

- Detached DOM nodes, на которые остались ссылки.

- Неограниченно растущие caches.

- WebSocket, observers, subscriptions без cleanup.

Пример:

JavaScript

```javascript
const interval = setInterval(() => {
  updateUI();
}, 1000);

// Cleanup
clearInterval(interval);
```

Для подписок:

JavaScript

```javascript
const controller = new AbortController();

element.addEventListener("click", handler, {
  signal: controller.signal
});

// Cleanup
controller.abort();
```

Диагностика:

- Chrome DevTools → Memory → Heap Snapshot.

- Allocation instrumentation on timeline.

- Comparison heap snapshots.

- Retaining paths — анализ ссылок, удерживающих объекты.

- Performance Monitor — наблюдение за JS heap, DOM nodes и listeners.

**На интервью:** GC не освобождает объект, пока он достижим из GC roots. Утечка в managed-memory среде чаще всего означает нежелательное удержание объектов, а не отсутствие сборщика мусора.

---

## Что особенно важно на Senior-интервью

Помимо определений, обычно требуется объяснить причинно-следственные связи и диагностировать проблемы.

| Сценарий | Что необходимо объяснить |
| --- | --- |
| UI зависает при обработке 100 000 элементов | Main thread, long tasks, batching, Web Workers |
| Прокрутка страницы работает рывками | Forced reflow, layout thrashing, Paint, Composite |
| После нескольких переходов по SPA память растёт | Listeners, subscriptions, timers, detached DOM |
| API возвращает 200, но браузер показывает CORS error | Preflight, CORS headers, credentials, origins |
| После деплоя пользователь видит старую версию приложения | HTTP caching, ETag, cache invalidation, service worker |
| Авторизованный пользователь подвергается CSRF | Cookies, SameSite, anti-forgery tokens |
| Кнопки в динамически созданном списке не реагируют | Event delegation, bubbling, binding lifecycle |

Для уверенного Senior-level ответа по каждой теме стоит уметь объяснить не только **как это работает**, но и **какие ограничения существуют, как обнаружить проблему в DevTools и почему выбранное решение лучше альтернатив**.

---

# JavaScript (ES6+) — Browser & Web Platform

Краткий конспект по всем 12 темам для Senior Fullstack .NET Developer. Основной акцент — что нужно помнить, как это работает внутри браузера и какие нюансы часто проверяют на собеседованиях.

## 1. DOM / BOM

**DOM (Document Object Model)** — объектная модель HTML-документа в виде дерева узлов, которым можно управлять через JavaScript.

- `document.querySelector()` — получение первого элемента по CSS-селектору.

- `querySelectorAll()` — возвращает статический `NodeList`.

- `getElementsByClassName()` — возвращает живую коллекцию `HTMLCollection`.

- `append()`, `remove()`, `replaceChildren()` — изменение DOM.

- `innerHTML` — интерпретирует HTML, потенциальный источник XSS.

- `textContent` — устанавливает текст без интерпретации HTML.

**BOM (Browser Object Model)** — набор браузерных API вне модели документа.

- `window` — глобальный объект браузерного контекста.

- `location` — текущий URL и навигация.

- `history` — управление историей переходов.

- `navigator` — информация о среде и браузерные возможности.

- `screen` — параметры экрана.

**Senior-нюанс:** DOM — не сам HTML, а его объектное представление. Изменения DOM могут запускать пересчёт стилей и геометрии страницы, но не обязательно немедленно.

## 2. Browser Rendering Pipeline

Основная последовательность от HTML до изображения на экране:

**HTML → DOM / CSS → CSSOM**

Parsing

**Style Calculation**

Вычисление применяемых CSS-стилей

**Layout**

Размеры и позиции элементов

**Paint**

Создание команд отрисовки

**Composite**

Объединение слоёв для отображения

Что важно:

- JavaScript обычно выполняется на основном потоке и может блокировать rendering.

- Браузер старается группировать изменения DOM и CSS.

- Не каждое визуальное изменение требует прохождения всего pipeline.

- `requestAnimationFrame()` планирует выполнение callback перед очередной отрисовкой.

- Анимации `transform` и `opacity` часто могут обрабатываться без layout и paint.

**Senior-нюанс:** длительная JavaScript-задача может блокировать обработку событий и рендеринг, даже если CPU не загружен полностью.

## 3. Reflow / Repaint

**Reflow (Layout)** — перерасчёт размеров и положения элементов.

**Repaint** — перерисовка внешнего вида элементов без обязательного пересчёта геометрии.

| Изменение | Типичный результат |
| --- | --- |
| `width`, `height` | Layout + Paint |
| `margin`, `padding` | Layout + Paint |
| `background-color` | Paint |
| `color` | Paint |
| `transform` | Часто Composite |
| `opacity` | Часто Composite |

Основная проблема — **layout thrashing**.

JavaScript

```javascript
elements.forEach(el => {
    el.style.width = "200px";
    console.log(el.offsetWidth);
});
```

Чтение `offsetWidth` после изменения стиля может принудительно вызвать синхронный layout.

Как оптимизировать:

- Группировать чтение и запись DOM.

- Использовать `requestAnimationFrame` для визуальных обновлений.

- Для анимаций предпочитать `transform` и `opacity`, когда это возможно.

- Минимизировать частые изменения геометрии большого количества элементов.

**Senior-нюанс:** не всякая DOM-операция дорогая. Дороже всего частые вынужденные перерасчёты layout.

## 4. Event Bubbling / Capturing

Событие в DOM проходит три фазы:

1. **Capturing** — от корня дерева к целевому элементу.

2. **Target** — обработка на целевом элементе.

3. **Bubbling** — распространение от целевого элемента обратно к предкам, если событие всплывает.

JavaScript

```javascript
parent.addEventListener("click", handler, true);  // Capturing
parent.addEventListener("click", handler, false); // Bubbling
```

Важные различия:

- `event.target` — элемент, на котором изначально произошло событие.

- `event.currentTarget` — элемент, обработчик которого сейчас выполняется.

- `stopPropagation()` — прекращает дальнейшее распространение.

- `stopImmediatePropagation()` — также предотвращает вызов последующих обработчиков на текущем узле.

- `preventDefault()` — отменяет стандартное действие браузера, если оно отменяемое.

**Senior-нюанс:** `preventDefault()` не останавливает bubbling. `stopPropagation()` не отменяет стандартное действие.

## 5. Event Delegation

Event Delegation — использование одного обработчика на родительском элементе для обработки событий дочерних элементов.

JavaScript

```javascript
document.querySelector("#list")
    .addEventListener("click", event => {
        const button = event.target.closest("button");

        if (!button || !event.currentTarget.contains(button))
            return;

        console.log(button.dataset.id);
    });
```

Преимущества:

- Меньше обработчиков.

- Работает с динамически созданными элементами.

- Упрощает управление жизненным циклом подписок.

Ограничения:

- Не все события всплывают.

- `focus`/`blur` можно заменить на `focusin`/`focusout`.

- Shadow DOM влияет на видимый путь распространения событий.

**Senior-нюанс:** делегирование особенно полезно для больших динамических списков, но не является обязательной оптимизацией для каждого обработчика.

## 6. Fetch API

`fetch()` — API для выполнения HTTP-запросов.

JavaScript

```javascript
const response = await fetch("/api/users");

if (!response.ok) {
    throw new Error(`HTTP ${response.status}`);
}

const users = await response.json();
```

Что важно:

- `fetch()` возвращает `Promise<Response>`.

- HTTP 400/500 сами по себе не вызывают rejection.

- Сетевые ошибки обычно приводят к rejection.

- `response.json()` асинхронно читает и парсит body.

- Тело ответа обычно можно прочитать только один раз.

- `AbortController` обеспечивает отмену запроса.

- `credentials` определяет правила отправки credentials, включая cookies.

Пример cancellation:

JavaScript

```javascript
const controller = new AbortController();

fetch("/api/data", {
    signal: controller.signal
});

controller.abort();
```

**Senior-нюанс:** отмена клиентского HTTP-запроса не гарантирует отмену серверной операции. Например, ASP.NET Core может наблюдать отключение через `HttpContext.RequestAborted`, но серверный код должен корректно передавать и учитывать этот токен.

## 7. HTTP Caching

HTTP caching позволяет уменьшить задержку и сетевую нагрузку.

| Заголовок | Значение |
| --- | --- |
| `Cache-Control: max-age=3600` | Срок свежести ответа — 3600 секунд |
| `no-cache` | Перед повторным использованием нужна revalidation |
| `no-store` | Запрещает сохранять ответ в HTTP-кеше |
| `private` | Ответ предназначен для приватного кеша |
| `ETag` | Валидатор версии представления ресурса |
| `Last-Modified` | Время последнего изменения |
| `Vary` | Какие заголовки запроса влияют на кеширование |

Пример:

http`GET /api/products/1
If-None-Match: "v5"`

Ответ:

http`HTTP/1.1 304 Not Modified`

Браузер может повторно использовать кешированное тело ответа.

**Senior-нюансы:**

- `no-cache` не означает «не кешировать».

- `304` не содержит новое тело ресурса.

- Смена URL с content hash позволяет эффективно инвалидировать кеш статических ресурсов.

- HTTP cache и Service Worker Cache API — разные механизмы.

## 8. LocalStorage / SessionStorage / Cookies

| Характеристика | localStorage | sessionStorage | Cookie |
| --- | --- | --- | --- |
| Время жизни | До очистки | Обычно до закрытия вкладки | По параметрам cookie |
| Доступность JS | Да | Да | Если не HttpOnly |
| Передаётся с HTTP | Нет | Нет | Да, при соблюдении условий |
| API | Синхронный | Синхронный | Разные API |
| Объём | Обычно МБ | Обычно МБ | Обычно около 4 КБ |

Важные особенности:

- `localStorage` и `sessionStorage` блокируют поток на время синхронных операций.

- `HttpOnly` cookie недоступна через JavaScript.

- `Secure` ограничивает передачу cookies защищёнными соединениями с некоторыми исключениями.

- `SameSite` контролирует отправку cookie в cross-site контексте.

- Для большого объёма структурированных данных используется IndexedDB.

**Senior-нюанс:** хранение access token в `localStorage` делает его доступным JavaScript, включая внедрённый при XSS код. `HttpOnly` cookie защищает значение от прямого чтения JS, но требует учитывать CSRF.

## 9. CORS

**CORS (Cross-Origin Resource Sharing)** — браузерный механизм контролируемого доступа к cross-origin ответам.

Origin состоит из:

`scheme + host + port`

Например:

- `https://site.com`

- `https://api.site.com`

Это разные origins.

Пример заголовков:

http`Access-Control-Allow-Origin: https://site.com
Access-Control-Allow-Methods: GET, POST
Access-Control-Allow-Headers: Authorization
Access-Control-Allow-Credentials: true`

Основные тезисы:

- Браузер применяет CORS в рамках Same-Origin Policy.

- Некоторые запросы требуют предварительного `OPTIONS` — preflight.

- При использовании credentials нельзя указать `Access-Control-Allow-Origin: *`.

- CORS не заменяет authentication/authorization.

- Postman и серверные HTTP-клиенты обычно не ограничиваются CORS.

- Запрос может физически дойти до сервера, даже если браузер запретит JavaScript читать ответ.

**Senior-нюанс:** CORS — не механизм запрета обращений к API вообще. Это механизм контроля доступа браузерного JavaScript к cross-origin ответам.

## 10. Browser Security: XSS / CSRF / CSP

### XSS

Cross-Site Scripting — внедрение кода в контекст доверенного сайта.

Типы:

- Stored XSS.

- Reflected XSS.

- DOM-based XSS.

Основная защита:

- Контекстно-зависимое экранирование.

- Использование `textContent` вместо небезопасного `innerHTML`.

- Sanitization недоверенного HTML.

- CSP в качестве дополнительной защиты.

### CSRF

Cross-Site Request Forgery — выполнение нежелательного запроса с использованием браузерной авторизации пользователя.

Средства защиты:

- Anti-forgery tokens.

- `SameSite` cookies.

- Проверка `Origin`.

- Продуманные правила обработки изменяющих состояние HTTP-запросов.

### CSP

Content Security Policy — ограничение допустимых источников исполняемого кода и других ресурсов.

http`Content-Security-Policy: default-src 'self'; script-src 'self'`

**Senior-нюанс:** XSS и CSRF — принципиально разные классы атак. CORS сам по себе не защищает от CSRF, а CSP не заменяет правильную обработку пользовательского ввода.

## 11. Web Workers

Web Workers позволяют выполнять JavaScript вне основного UI thread.

JavaScript

```javascript
// main.js
const worker = new Worker("/worker.js");

worker.postMessage({ value: 42 });

worker.onmessage = event => {
    console.log(event.data);
};
```

JavaScript

```javascript
// worker.js
self.onmessage = event => {
    self.postMessage(event.data.value * 2);
};
```

Особенности:

- Worker имеет отдельный execution context.

- Нет прямого доступа к DOM.

- Взаимодействие через `postMessage`.

- Обычно данные копируются с использованием structured clone algorithm.

- Transferable objects могут передаваться без копирования содержимого.

- `SharedArrayBuffer` и `Atomics` позволяют работать с разделяемой памятью при соблюдении соответствующих требований.

Когда использовать:

- CPU-intensive вычисления.

- Обработка больших массивов данных.

- Парсинг крупных файлов.

- Вычисления, вызывающие зависание UI.

**Senior-нюанс:** `async/await` не переносит CPU-intensive код в другой поток. Web Workers позволяют добиться реального параллелизма с основным потоком.

## 12. Memory Leaks в браузере

GC освобождает память объектов, которые больше недостижимы из корневых ссылок.

Утечки появляются, когда ненужные объекты остаются достижимыми.

Типичные причины:

- Event listeners, жизненный цикл которых не контролируется.

- `setInterval`, не остановленный при удалении компонента.

- Замыкания, удерживающие крупные объекты.

- Detached DOM nodes.

- Неограниченные кеши.

- Незакрытые WebSocket и активные подписки.

Пример:

JavaScript

```javascript
const interval = setInterval(updateUI, 1000);

// Cleanup
clearInterval(interval);
```

Инструменты диагностики:

- Chrome DevTools → Memory.

- Heap Snapshots.

- Allocation Timeline.

- Retaining Paths.

- Performance Monitor.

**Senior-нюанс:** удаление элемента из DOM не гарантирует освобождение его памяти, если остались ссылки на него. Однако сам по себе detached DOM node ещё не означает утечку.

---

## Практические вопросы Senior-интервью

6 вопросов для самопроверки

---

---

---

---

---

Главное на Senior-уровне — понимать взаимосвязь **JavaScript execution, DOM, rendering, network и browser security**, а также уметь объяснить, как диагностировать проблемы через DevTools и какие архитектурные решения позволяют их избежать.
