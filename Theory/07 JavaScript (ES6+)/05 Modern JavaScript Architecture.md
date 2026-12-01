# JavaScript (ES6+) — Modern JavaScript Architecture

Краткий конспект по всем 10 темам для технического интервью Senior Fullstack .NET Developer. Акцент на принципах работы, практическом применении, ограничениях и типичных вопросах.

## 1. ES Modules (ESM)

ES Modules — стандартная модульная система JavaScript, позволяющая разделять код на независимые модули с явно определёнными зависимостями.

**Основные тезисы:**

- `export` — экспорт переменных, функций, классов.

- `import` — импорт зависимостей из других модулей.

- `export default` — один default export на модуль.

- Named exports — несколько именованных экспортов.

- Импорты представляют собой live bindings: импортируемые значения отражают изменения экспортируемой переменной.

- Каждый модуль имеет собственную область видимости.

- Модуль выполняется один раз для конкретного экземпляра модуля, последующие импорты используют его же.

- Статические импорты позволяют анализировать зависимости до выполнения кода.

JavaScript

```javascript
// math.js
export const sum = (a, b) => a + b;
export const multiply = (a, b) => a * b;

// app.js
import { sum, multiply } from './math.js';

console.log(sum(2, 3));
```

**Senior-level нюанс:** циклические зависимости допустимы, но могут привести к ошибкам инициализации, в частности при обращении к `let`/`const` до их инициализации.

**Что могут спросить:** Чем live bindings отличаются от копирования значений? Как работают циклические зависимости?

## 2. ESM vs CommonJS

Две распространённые модульные системы JavaScript.

| Характеристика | ESM | CommonJS |
| --- | --- | --- |
| Синтаксис | `import/export` | `require/module.exports` |
| Загрузка | Статический граф зависимостей | Синхронный `require()` |
| Экспорт | Live bindings | Значение через `module.exports` |
| Tree shaking | Хорошо поддерживается | Ограниченная возможность |
| Top-level await | Поддерживается | Нет нативной поддержки |
| Браузеры | Нативная поддержка | Обычно нужен bundler |

**Основные тезисы:**

- CommonJS исторически использовался в Node.js.

- ESM — стандарт ECMAScript для браузеров и серверного JavaScript.

- `require()` исполняется во время выполнения, а статические `import` декларации анализируются заранее.

- ESM и CommonJS имеют различия в обработке циклических зависимостей.

- Node.js поддерживает обе системы, но правила interoperability требуют внимания.

**Senior-level нюанс:** ESM упрощает статический анализ, но это не означает автоматическое удаление неиспользуемого кода. Tree shaking зависит также от bundler и побочных эффектов модулей.

## 3. Tree Shaking

Tree shaking — удаление неиспользуемого кода из итоговой сборки.

**Основные тезисы:**

- Основан на статическом анализе импортов и экспортов.

- Эффективнее работает с ESM.

- Обычно выполняется инструментами вроде Rollup, webpack, esbuild.

- Неиспользуемые экспорты могут быть удалены из production bundle.

- Side effects ограничивают оптимизацию.

- Dead Code Elimination и tree shaking связаны, но не идентичны.

Пример:

JavaScript

```javascript
// utils.js
export const sum = (a, b) => a + b;
export const multiply = (a, b) => a * b;

// app.js
import { sum } from './utils.js';

console.log(sum(2, 3));
```

При подходящих условиях `multiply` может не попасть в итоговую сборку.

**Senior-level нюансы:**

- `sideEffects` в `package.json` помогает bundler определить модули, которые можно безопасно исключать.

- Неправильное `sideEffects: false` может удалить необходимую инициализацию.

- Tree shaking не гарантируется при динамическом доступе к экспортам.

- Размер bundle нужно проверять инструментально, а не предполагать эффективность оптимизации.

## 4. Bundling / Code Splitting

**Bundling** — объединение и преобразование модулей в ресурсы, удобные для доставки и выполнения.

**Code Splitting** — разделение приложения на несколько загружаемых частей (chunks).

Основные тезисы:

- Bundler обрабатывает граф зависимостей.

- Может выполнять transpilation, minification, tree shaking.

- Code splitting уменьшает объём JavaScript, необходимого при первоначальной загрузке.

- Разделение обычно выполняют по страницам, маршрутам или функциональности.

- Shared chunks помогают избежать дублирования общих зависимостей.

- Слишком много мелких chunks увеличивают число запросов и накладные расходы.

**Типичный пример:** административная панель не должна загружать весь свой JavaScript пользователю, который находится на публичной странице приложения.

**Senior-level нюанс:** меньший bundle не всегда означает более быстрое приложение. Важны время загрузки, parsing, compilation, execution и network waterfall.

## 5. Dynamic Imports

Dynamic import позволяет загружать модуль при необходимости.

JavaScript

```javascript
async function loadChart() {
    const module = await import('./chart.js');
    module.renderChart();
}
```

**Основные тезисы:**

- `import()` возвращает Promise с namespace object модуля.

- Используется для lazy loading.

- Помогает реализовать route-based code splitting.

- Может уменьшить initial bundle size.

- Ошибки загрузки необходимо обрабатывать.

- Результат загрузки модуля кэшируется в рамках механизма модулей.

Пример обработки:

JavaScript

```javascript
try {
    const { renderChart } = await import('./chart.js');
    renderChart();
} catch (error) {
    console.error('Failed to load chart', error);
}
```

**Senior-level нюанс:** динамический импорт не гарантирует создание отдельного chunk — это зависит от среды выполнения и bundler.

Также нужно учитывать ошибки загрузки после deployment, когда старые HTML или runtime-состояние ссылаются на уже удалённые chunks.

## 6. Immutability

Immutability — подход, при котором существующие данные не изменяются, а создаются новые значения или структуры.

**Основные тезисы:**

- Упрощает отслеживание изменений состояния.

- Улучшает предсказуемость поведения.

- Полезна для state management.

- Позволяет использовать referential equality для оптимизации обновлений.

- Упрощает тестирование и отладку.

- Может увеличить число аллокаций и затраты памяти.

JavaScript

```javascript
const user = {
    name: 'Alex',
    settings: {
        theme: 'dark'
    }
};

const updated = {
    ...user,
    settings: {
        ...user.settings,
        theme: 'light'
    }
};
```

Важно: spread оператор создаёт **shallow copy**, а не глубокую копию.

JavaScript

```javascript
const copy = { ...user };

console.log(copy.settings === user.settings); // true
```

**Senior-level нюанс:** `Object.freeze()` по умолчанию обеспечивает только поверхностную заморозку объекта. Для сложного состояния часто используют structural sharing или библиотеки вроде Immer.

## 7. Functional Programming Patterns

Функциональное программирование в JavaScript основано на использовании функций как значений и уменьшении количества изменяемого состояния.

**Основные тезисы:**

- Pure function — одинаковый результат при одинаковых входных данных, без наблюдаемых побочных эффектов.

- Higher-order function — принимает функцию или возвращает функцию.

- Function composition — комбинирование небольших функций.

- Immutability — минимизация изменений существующих данных.

- Declarative style — описание результата вместо пошагового алгоритма.

- `map`, `filter`, `reduce` — основные инструменты преобразования коллекций.

JavaScript

```javascript
const orders = [
    { total: 100, paid: true },
    { total: 50, paid: false },
    { total: 200, paid: true }
];

const revenue = orders
    .filter(order => order.paid)
    .reduce((sum, order) => sum + order.total, 0);
```

**Senior-level нюанс:** функциональный стиль не всегда производительнее. Цепочки `map/filter` могут создавать промежуточные массивы. На горячих участках кода обычный цикл иногда эффективнее.

Также важно отделять pure transformations от I/O и других side effects.

## 8. State Management Fundamentals

State management — организация хранения, обновления и распространения состояния приложения.

**Основные тезисы:**

- Local state — состояние конкретного компонента.

- Shared/global state — состояние, используемое несколькими компонентами.

- Server state — данные, полученные с backend.

- Derived state — значения, вычисляемые из другого состояния.

- Single source of truth — один авторитетный источник для конкретных данных.

- Unidirectional data flow упрощает понимание изменений.

Типичный поток:

User ActionDispatch ActionState UpdateUI Re-render

**Senior-level нюансы:**

- Не всё состояние должно быть глобальным.

- Server state требует отдельного подхода к caching, invalidation, refetching.

- Дублирование derived state создаёт риск рассинхронизации.

- Асинхронные запросы могут завершаться не в порядке запуска.

- Нужны стратегии борьбы со stale data и race conditions.

В React типичные инструменты: Context, Redux Toolkit, Zustand, TanStack Query (для server state).

## 9. Separation of UI / Business Logic / Data Access

Разделение ответственности между представлением, бизнес-логикой и доступом к данным.

**Основные тезисы:**

- UI Layer — отображает состояние, обрабатывает пользовательские события.

- Business Logic Layer — выполняет правила, вычисления, валидацию сценариев.

- Data Access Layer — взаимодействует с HTTP API, storage и другими источниками данных.

- UI не должен знать детали сетевого протокола и хранения.

- Бизнес-правила желательно тестировать независимо от UI.

- Замена backend API или UI framework должна затрагивать ограниченное число модулей.

Пример структуры:

Обычный текст`src/
├── features/
│   └── orders/
│       ├── components/
│       │   └── OrderList.jsx
│       ├── hooks/
│       │   └── useOrders.js
│       ├── services/
│       │   └── orderService.js
│       └── api/
│           └── orderApi.js
└── shared/
    └── http/
        └── client.js`

**Senior-level нюанс:** слишком большое число абстракций также вредно. Не нужно создавать отдельный service/repository/use-case для каждого простого действия, если это не решает реальную проблему.

В больших приложениях feature-based организация часто удобнее глобального разделения папок на `components`, `services`, `utils`.

## 10. Frontend Error Handling

Обработка ошибок на нескольких уровнях: сеть, бизнес-логика, асинхронное выполнение и UI.

**Основные тезисы:**

- `try/catch` обрабатывает синхронные исключения и ошибки ожидаемых (`await`) Promise.

- `.catch()` обрабатывает rejected Promise.

- `fetch()` не отклоняет Promise автоматически для HTTP 4xx/5xx.

- Ошибки сети и HTTP-ошибки необходимо различать.

- React Error Boundaries обрабатывают ошибки рендеринга в дочернем дереве, но не обычные ошибки event handlers и асинхронного кода.

- Ошибки должны приводить UI в предсказуемое состояние.

- Логирование необходимо отделять от отображения сообщения пользователю.

Пример:

JavaScript

```javascript
async function getOrders(signal) {
    const response = await fetch('/api/orders', { signal });

    if (!response.ok) {
        throw new Error(`HTTP ${response.status}`);
    }

    return response.json();
}
```

**Senior-level нюансы:**

- Retry допустим не для всех операций.

- Для повторных запросов важны idempotency и exponential backoff.

- `AbortController` позволяет отменять ненужные запросы.

- Error boundaries не заменяют обработку ошибок API.

- Желательно централизовать обработку authentication errors, validation errors и unexpected failures.

- Для диагностики production-проблем полезны structured logging, source maps и correlation IDs.

---

## Что особенно важно на Senior-собеседовании

| Тема | На чём обычно проверяют глубину знаний |
| --- | --- |
| ES Modules | Live bindings, циклические зависимости, инициализация |
| ESM vs CommonJS | Механизмы загрузки, interoperability |
| Tree shaking | Side effects, ограничения статического анализа |
| Bundling / Splitting | Размер bundle, network waterfall, производительность |
| Dynamic imports | Lazy loading, обработка ошибок и deployment |
| Immutability | Shallow copy, structural sharing, performance |
| Functional patterns | Pure functions, composition, allocations |
| State management | Server vs client state, stale data, race conditions |
| Layer separation | Testability, coupling, архитектурные компромиссы |
| Error handling | HTTP errors, retries, cancellation, recovery |

Главный критерий Senior-уровня — не только определение концепции, но и способность объяснить, **когда её применять, какие у неё ограничения и какие проблемы она может вызвать в production**.

---

# JavaScript (ES6+) — Modern JavaScript Architecture

Краткий конспект по всем 10 темам для собеседования Senior Fullstack .NET Developer. Основной акцент — механизмы работы, ограничения, trade-offs и практическое применение.

## 1. ES Modules (ESM)

Стандартная система модулей JavaScript, основанная на `import` и `export`.

- **Static imports** — зависимости определяются до выполнения модуля, что позволяет построить граф зависимостей.

- **Named exports / Default export** — именованные экспорты и один экспорт по умолчанию.

- **Live bindings** — импортируемая переменная отражает изменения экспортируемого значения, а не получает его копию.

- **Module scope** — переменные внутри модуля не попадают в глобальную область видимости.

- **Module caching** — один и тот же разрешённый модуль обычно вычисляется однократно в рамках своего module loader.

- **Circular dependencies** — циклические зависимости разрешены, но могут привести к ошибкам инициализации.

**На собеседовании:** почему ESM позволяет выполнять tree shaking? Что произойдёт при циклических зависимостях?

## 2. ESM vs CommonJS

|  | ESM | CommonJS |
| --- | --- | --- |
| Синтаксис | `import/export` | `require/module.exports` |
| Анализ зависимостей | Статический для обычных импортов | Преимущественно runtime |
| Импорты | Live bindings | Значение, возвращаемое `require()` |
| Асинхронность | Поддерживает top-level await | Синхронная модель загрузки |
| Tree shaking | Эффективный | Более ограниченный |

- CommonJS исторически был основной модульной системой Node.js.

- ESM является стандартом JavaScript и поддерживается браузерами.

- `require()` можно вызывать условно во время выполнения.

- Оба формата поддерживаются Node.js, но их взаимодействие имеет нюансы.

**На собеседовании:** почему `require()` и `import` не полностью взаимозаменяемы?

## 3. Tree Shaking

Удаление неиспользуемых частей кода из production bundle.

- Основан на статическом анализе зависимостей и экспортов.

- Эффективнее работает с ESM.

- Выполняется bundler-инструментами: Rollup, webpack, esbuild и другими.

- **Side effects** могут препятствовать удалению модуля.

- `sideEffects` в `package.json` позволяет сообщить bundler о побочных эффектах.

- Не гарантирует удаление всех неиспользуемых зависимостей.

**Важный нюанс:** `import { debounce } from 'library'` не гарантирует, что в bundle попадёт только `debounce`. Это зависит от структуры библиотеки, формата модулей и настроек сборки.

## 4. Bundling / Code Splitting

**Bundling** — подготовка и объединение модулей в ресурсы для загрузки приложением.

**Code splitting** — разделение JavaScript на части, загружаемые независимо.

- Bundler строит dependency graph.

- Выполняет minification, tree shaking, transformation и другие оптимизации.

- Code splitting уменьшает initial JavaScript payload.

- Route-based splitting загружает код только нужных страниц.

- Shared chunks позволяют повторно использовать общие зависимости.

- Избыточное дробление увеличивает число запросов и накладные расходы.

**На собеседовании:** почему уменьшение размера JavaScript bundle не всегда приводит к улучшению реальной производительности?

## 5. Dynamic Imports

Позволяют загружать модули во время выполнения.

JavaScript

```javascript
const { renderChart } = await import('./chart.js');
renderChart();
```

- `import()` возвращает `Promise`.

- Подходит для lazy loading тяжёлых компонентов.

- Может использоваться для route-based code splitting.

- Ошибки загрузки обрабатываются через `catch`.

- Bundler может создавать отдельные chunks для динамически импортируемых модулей.

**Senior-нюанс:** после deployment пользователь может оставаться на старой версии приложения, которая пытается загрузить chunk, уже отсутствующий на сервере. Необходимо учитывать versioning, caching и стратегию восстановления.

## 6. Immutability

Подход, при котором изменение состояния выполняется путём создания нового значения, а не модификации старого.

JavaScript

```javascript
const user = {
    name: 'Alex',
    settings: { theme: 'dark' }
};

const updated = {
    ...user,
    settings: {
        ...user.settings,
        theme: 'light'
    }
};
```

- Упрощает предсказуемость состояния.

- Позволяет сравнивать ссылки для обнаружения изменений.

- Полезна для React и Redux.

- Spread operator создаёт **shallow copy**.

- Для вложенных объектов нужны отдельные копии изменяемых уровней.

- Structural sharing позволяет переиспользовать неизменённые части структуры.

**Senior-нюанс:** immutability улучшает управляемость состояния, но может увеличивать allocations и GC pressure.

## 7. Functional Programming Patterns

Использование функций, композиции и минимизации побочных эффектов.

- **Pure functions** — результат определяется аргументами, отсутствуют наблюдаемые побочные эффекты.

- **Higher-order functions** — функции принимают или возвращают другие функции.

- **Composition** — сложная операция собирается из небольших функций.

- **Declarative programming** — описание желаемого результата.

- **map/filter/reduce** — основные функциональные операции над коллекциями.

- **Referential transparency** — выражение можно заменить его результатом без изменения поведения программы.

JavaScript

```javascript
const total = orders
    .filter(o => o.isPaid)
    .reduce((sum, o) => sum + o.amount, 0);
```

**Senior-нюанс:** длинные цепочки преобразований могут создавать промежуточные массивы. Функциональный стиль не гарантирует лучшую производительность.

## 8. State Management Fundamentals

Управление жизненным циклом и изменениями данных, определяющих состояние интерфейса.

- **Local state** — состояние отдельного компонента.

- **Global/shared state** — состояние, разделяемое компонентами.

- **Server state** — данные сервера, требующие caching, refetching и invalidation.

- **Derived state** — данные, вычисляемые из других данных.

- **Single source of truth** — единый авторитетный источник конкретного состояния.

- **Unidirectional data flow** — однонаправленное распространение изменений.

Типичный поток:

`User Action → State Update → UI Re-render`

**Senior-нюансы:**

- Не стоит хранить всё состояние глобально.

- Дублирование derived state приводит к рассинхронизации.

- Асинхронные запросы могут возвращаться не в порядке отправки.

- Для предотвращения stale updates используют request cancellation, request IDs и контроль актуальности ответа.

- Client state и server state часто целесообразно управлять разными механизмами.

## 9. Separation of UI / Business Logic / Data Access

Разделение ответственности между слоями приложения.

**UI Layer**

Rendering, user interactions

**Business Logic Layer**

Rules, transformations, use cases

**Data Access Layer**

HTTP API, storage, data mapping

- UI отвечает за представление и пользовательские взаимодействия.

- Business logic — за правила и сценарии приложения.

- Data access — за доступ к серверу или хранилищу.

- Разделение упрощает unit testing.

- Минимизирует coupling между компонентами.

- Позволяет заменять инфраструктурные зависимости без изменения бизнес-логики.

**Senior-нюанс:** избыточное количество абстракций приводит к unnecessary complexity. Не каждый небольшой frontend нуждается в полноценной Clean Architecture.

## 10. Frontend Error Handling

Обработка ошибок на разных уровнях приложения.

- **Synchronous errors** — `try/catch`.

- **Promise rejections** — `.catch()` или `try/catch` с `await`.

- **HTTP errors** — `fetch()` не отклоняет Promise автоматически при HTTP 4xx/5xx.

- **Network errors** — ошибки соединения и загрузки ресурсов.

- **Application errors** — нарушения бизнес-правил.

- **Rendering errors** — Error Boundaries в React.

- **Cancellation** — `AbortController` и `AbortSignal`.

JavaScript

```javascript
async function loadUsers(signal) {
    const response = await fetch('/api/users', { signal });

    if (!response.ok) {
        throw new Error(`HTTP ${response.status}`);
    }

    return response.json();
}
```

**Senior-нюансы:**

- Retry должен учитывать идемпотентность операций.

- Exponential backoff и jitter снижают риск retry storms.

- Необходимо различать ожидаемую отмену запроса и реальную ошибку.

- Error Boundaries не перехватывают все виды ошибок.

- Для production важны централизованное логирование, source maps и correlation IDs.

---

## Быстрая самопроверка перед собеседованием

**10 вопросов уровня Senior**

1. Что такое live bindings и чем они отличаются от копирования значений?

ES Modules

---

2. Почему ESM лучше подходит для tree shaking?

ESM vs CommonJS

---

3. Почему unused export иногда нельзя удалить?

Tree Shaking

---

4. Когда разделение bundle может ухудшить производительность?

Code Splitting

---

5. Какие production-проблемы связаны с dynamic import?

Dynamic Imports

---

6. Почему spread не является deep copy?

Immutability

---

7. Всегда ли map/filter быстрее обычного for?

Functional Programming

---

8. Как предотвратить перезапись UI устаревшим ответом API?

State Management

---

9. Почему API-вызовы нежелательно смешивать с UI-логикой?

Separation of Concerns

---

10. Почему try/catch вокруг fetch не обрабатывает HTTP 500 как исключение?

Error Handling

На уровне Senior особенно важно уверенно объяснять причины архитектурных решений, их ограничения, влияние на производительность и поведение приложения при ошибках и конкурентных операциях.
