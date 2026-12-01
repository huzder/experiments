# JavaScript (ES6+) — Language Fundamentals

Основные тезисы по всем 13 темам для подготовки к техническому интервью Senior Fullstack .NET Developer. Акцент на механизмах работы JavaScript, типичных вопросах и нюансах, которые ожидают знать на Senior-уровне.

## 1. `var`, `let`, `const`

Все три используются для объявления переменных, но отличаются областью видимости, возможностью повторного объявления и поведением при инициализации.

| Характеристика | `var` | `let` | `const` |
| --- | --- | --- | --- |
| Scope | Function | Block | Block |
| Повторное объявление в одном scope | Да | Нет | Нет |
| Переприсваивание | Да | Да | Нет |
| Hoisting | `undefined` | TDZ | TDZ |
| Инициализация обязательна | Нет | Нет | Да |

JavaScript

```javascript
var a = 10;
let b = 20;
const c = 30;

if (true) {
    var x = 1;
    let y = 2;
}

console.log(x); // 1
console.log(y); // ReferenceError
```

**Важные нюансы:**

- `const` запрещает переприсваивание переменной, но не изменение содержимого объекта.

- `var` имеет function scope, а не block scope.

- `let` и `const` предпочтительнее в современном JS.

- На верхнем уровне обычного browser script `var` создаёт свойство глобального объекта, а `let` и `const` — нет.

JavaScript

```javascript
const user = { name: "John" };

user.name = "Mike"; // OK
user = {};          // TypeError
```

## 2. Hoisting и Temporal Dead Zone

**Hoisting** — поведение, при котором объявления доступны в области видимости ещё до строки объявления, но с разными правилами инициализации.

JavaScript

```javascript
console.log(a); // undefined
var a = 10;

console.log(b); // ReferenceError
let b = 20;
```

- `var` инициализируется значением `undefined` при создании контекста выполнения.

- `let` и `const` существуют в scope до объявления, но остаются неинициализированными.

- TDZ (Temporal Dead Zone) — период от начала области видимости до выполнения объявления.

- Function declarations обычно позволяют вызывать функцию до её объявления.

JavaScript

```javascript
sayHello(); // OK

function sayHello() {
    console.log("Hello");
}
```

В отличие от function declaration, function expression подчиняется правилам переменной, которой присваивается.

**На собеседовании:** важно объяснять, что hoisting — не буквальное перемещение кода вверх, а результат создания bindings при подготовке контекста выполнения.

## 3. Lexical Scope

Lexical Scope означает, что доступность переменных определяется местом объявления функций в исходном коде, а не местом их вызова.

JavaScript

```javascript
const value = 10;

function outer() {
    const value = 20;

    function inner() {
        console.log(value);
    }

    return inner;
}

const fn = outer();
fn(); // 20
```

Основные тезисы:

- JavaScript использует lexical scoping.

- Функция имеет доступ к переменным внешних лексических областей.

- Поиск переменной происходит по цепочке внешних scopes.

- Внутренняя переменная может затенять внешнюю — variable shadowing.

- Scope и `this` — разные механизмы.

**Senior-нюанс:** лексическая область видимости лежит в основе closures. Она не означает, что каждая переменная обязательно физически хранится в отдельном heap-объекте: движок может оптимизировать представление окружений.

## 4. Closures (замыкания)

**Closure — функция, которая сохраняет доступ к переменным своего внешнего lexical environment даже после завершения внешней функции.**

JavaScript

```javascript
function createCounter() {
    let count = 0;

    return function () {
        return ++count;
    };
}

const counter = createCounter();

console.log(counter()); // 1
console.log(counter()); // 2
console.log(counter()); // 3
```

Применение:

- Инкапсуляция состояния.

- Factory functions.

- Currying и partial application.

- Callbacks и обработчики событий.

- Memoization.

- Debounce и throttle.

Важный момент: замыкание сохраняет доступ к переменной (binding), а не обязательно копию её значения.

Классический вопрос:

JavaScript

```javascript
for (var i = 0; i < 3; i++) {
    setTimeout(() => console.log(i), 0);
}

// 3, 3, 3
```

С `let` результат будет `0, 1, 2`, потому что для каждой итерации создаётся отдельный binding.

**Senior-нюанс:** замыкания могут удерживать объекты в памяти дольше ожидаемого, если на функцию продолжают существовать ссылки.

## 5. `this` Binding

В обычной функции значение `this` зависит от способа вызова, а не от места объявления.

JavaScript

```javascript
const user = {
    name: "John",

    greet() {
        console.log(this.name);
    }
};

user.greet(); // John

const fn = user.greet;
fn(); // this потерян
```

Основные правила:

| Вызов | `this` |
| --- | --- |
| `obj.method()` | `obj` |
| `fn()` | `undefined` в strict mode |
| `fn.call(obj)` | `obj` |
| `fn.apply(obj)` | `obj` |
| `fn.bind(obj)` | Фиксируется `obj` |
| `new Constructor()` | Новый экземпляр |

`call` и `apply` вызывают функцию с указанным `this`, а `bind` возвращает новую функцию с привязанным `this`.

JavaScript

```javascript
const greet = user.greet.bind(user);
greet(); // John
```

**Важный нюанс:** потеря контекста при передаче метода как callback — одна из классических ошибок JavaScript.

## 6. Arrow Functions

Стрелочные функции отличаются от обычных не только синтаксисом.

JavaScript

```javascript
const sum = (a, b) => a + b;
```

Основные отличия:

- Не имеют собственного `this`, используют `this` окружающего контекста.

- Не имеют собственного `arguments`.

- Не могут использоваться с `new`.

- Не имеют собственного `prototype` для создания экземпляров.

- Не могут быть generator functions.

Пример:

JavaScript

```javascript
class Timer {
    constructor() {
        this.seconds = 0;
    }

    start() {
        setInterval(() => {
            this.seconds++;
        }, 1000);
    }
}
```

Здесь стрелочная функция сохраняет `this` метода `start`.

**Senior-нюанс:** стрелочные функции удобны для callbacks, но не всегда подходят для объектных методов, особенно когда необходим динамический `this`.

## 7. Prototypes и Prototype Chain

JavaScript использует прототипное наследование.

У объекта есть внутренняя ссылка `[[Prototype]]` на другой объект или `null`.

При обращении к свойству:

1. Движок ищет свойство в самом объекте.

2. Если не находит, переходит к его прототипу.

3. Продолжает поиск по prototype chain.

4. Если цепочка заканчивается, возвращает `undefined`.

JavaScript

```javascript
const animal = {
    eat() {
        console.log("Eating");
    }
};

const dog = Object.create(animal);

dog.bark = () => console.log("Woof");

dog.eat();  // Eating
dog.bark(); // Woof
```

Важно различать:

- `Object.getPrototypeOf(obj)` — фактический прототип объекта.

- `Constructor.prototype` — объект, который обычно становится прототипом экземпляров при вызове `new Constructor()`.

- `Object.hasOwn(obj, key)` — проверка собственного свойства.

- `in` — проверка свойства с учётом prototype chain.

**Senior-нюанс:** понимание prototype chain полезно при диагностике property shadowing, наследования и проблем с prototype pollution.

## 8. Classes и Inheritance

`class` — синтаксис для построения объектов и наследования поверх прототипной модели JavaScript.

JavaScript

```javascript
class Animal {
    constructor(name) {
        this.name = name;
    }

    speak() {
        console.log(this.name);
    }
}

class Dog extends Animal {
    constructor(name) {
        super(name);
    }

    speak() {
        super.speak();
        console.log("Woof");
    }
}

const dog = new Dog("Rex");
dog.speak();
```

Основные тезисы:

- `extends` настраивает наследование через prototype chain.

- `super()` вызывает родительский конструктор.

- В derived constructor нельзя обращаться к `this` до `super()`.

- Методы класса обычно находятся в `Class.prototype`, а не копируются в каждый экземпляр.

- Методы класса по умолчанию non-enumerable.

- Классы выполняются в strict mode.

- `#field` обеспечивает настоящую приватность на уровне языка.

JavaScript

```javascript
class Account {
    #balance = 0;

    deposit(amount) {
        this.#balance += amount;
    }
}
```

**На собеседовании:** отличие от C# заключается в том, что JavaScript сохраняет прототипную модель, имеет динамическую типизацию и не требует заранее объявленной структуры объектов.

## 9. Equality: `==` vs `===`

`===` — строгое сравнение без приведения типов.

`==` — сравнение с возможными преобразованиями типов по правилам Abstract Equality Comparison.

JavaScript

```javascript
5 == "5"       // true
5 === "5"      // false

null == undefined  // true
null === undefined // false

0 == false     // true
0 === false    // false
```

Особые случаи:

JavaScript

```javascript
NaN === NaN         // false
Object.is(NaN, NaN) // true

0 === -0            // true
Object.is(0, -0)    // false
```

Объекты сравниваются по идентичности:

JavaScript

```javascript
{} === {} // false

const a = {};
const b = a;

a === b // true
```

Нужно также знать `Object.is()` и алгоритм SameValueZero, который используется, например, в `Set` и `Map` при сравнении ключей.

**Практическое правило:** обычно используется `===`. Одно из осознанных применений `==` — проверка `value == null`, которая покрывает и `null`, и `undefined`.

## 10. Type Coercion

JavaScript выполняет неявные преобразования типов в зависимости от операции.

JavaScript

```javascript
"5" + 2  // "52"
"5" - 2  // 3

true + 1 // 2

Number("10") // 10
String(10)    // "10"
Boolean(0)    // false
```

Важные falsy-значения:

- `false`

- `0` и `-0`

- `0n`

- `""`

- `null`

- `undefined`

- `NaN`

Обычные объекты, включая пустые массивы и объекты, truthy.

JavaScript

```javascript
Boolean([]) // true
Boolean({}) // true

[] == false // true
```

Оператор `+` может выполнять конкатенацию строк, тогда как `-`, `*`, `/` обычно инициируют численное преобразование.

Разница `||` и `??`:

JavaScript

```javascript
0 || 100 // 100
0 ?? 100 // 0
```

**Senior-нюанс:** `??` проверяет исключительно `null` и `undefined`, поэтому часто безопаснее для значений конфигурации, где `0`, `false` или пустая строка имеют смысл.

## 11. Primitive vs Reference Values

В JavaScript есть семь примитивных типов:

`string`, `number`, `bigint`, `boolean`, `undefined`, `symbol`, `null`.

Остальное относится к объектам, включая массивы и функции.

Примитивы являются immutable-значениями:

JavaScript

```javascript
let a = 10;
let b = a;

b = 20;

console.log(a); // 10
```

Для объектов копируется значение ссылки:

JavaScript

```javascript
const a = { count: 1 };
const b = a;

b.count = 10;

console.log(a.count); // 10
```

Важно:

- JavaScript передаёт аргументы по значению.

- Для объектов передаваемое значение представляет ссылку на объект.

- Изменения свойств видны через другие ссылки на тот же объект.

- Переприсваивание параметра не меняет переменную вызывающего кода.

JavaScript

```javascript
function update(obj) {
    obj.name = "Updated";
    obj = { name: "Other" };
}
```

Первое действие изменяет исходный объект, второе — только локальную переменную `obj`.

**Senior-нюанс:** JavaScript не гарантирует конкретное размещение примитивов в stack, а объектов в heap на уровне языка. Это детали реализации движка.

## 12. Destructuring, Spread и Rest

### Destructuring

Позволяет извлекать значения из объектов и массивов.

JavaScript

```javascript
const user = {
    name: "John",
    age: 30
};

const { name, age } = user;

const numbers = [10, 20, 30];
const [first, second] = numbers;
```

Поддерживаются значения по умолчанию и переименование:

JavaScript

```javascript
const { name: userName, role = "user" } = user;
```

Default срабатывает при `undefined`, но не при `null`.

### Spread `...`

Разворачивает массивы или копирует перечисляемые собственные свойства объектов.

JavaScript

```javascript
const numbers = [1, 2, 3];
const extended = [...numbers, 4];

const userCopy = { ...user };
```

**Ключевой нюанс:** spread создаёт shallow copy, а не deep copy.

JavaScript

```javascript
const a = {
    profile: { city: "Tallinn" }
};

const b = { ...a };

b.profile.city = "London";

console.log(a.profile.city); // London
```

### Rest `...`

Собирает оставшиеся значения.

JavaScript

```javascript
function sum(...numbers) {
    return numbers.reduce((a, b) => a + b, 0);
}
```

Нужно различать rest в позициях объявления и spread в выражениях.

## 13. Symbols, Iterators, Generators

### Symbol

`Symbol` создаёт уникальное примитивное значение.

JavaScript

```javascript
const a = Symbol("id");
const b = Symbol("id");

a === b // false
```

Применяется для:

- Уникальных ключей свойств.

- Протоколов языка, например `Symbol.iterator`.

- Настройки поведения объектов через well-known symbols.

Свойства с Symbol-ключами не отображаются в `Object.keys()` и не сериализуются обычным `JSON.stringify()`.

### Iterators

Iterator — объект с методом `next()`, который возвращает объект результата:

JavaScript

```javascript
{
    value: 10,
    done: false
}
```

Iterable — объект, реализующий `Symbol.iterator`.

JavaScript

---

# JavaScript (ES6+) — Language Fundamentals

Краткий конспект по 13 темам для собеседования Senior Fullstack .NET Developer. Основной акцент — как работают механизмы JavaScript, какие есть подводные камни и что важно понимать на Senior-уровне.

## 1. `var`, `let`, `const`

|  | `var` | `let` | `const` |
| --- | --- | --- | --- |
| Область видимости | Function | Block | Block |
| Повторное объявление | Да | Нет | Нет |
| Переприсваивание | Да | Да | Нет |
| Hoisting | `undefined` | TDZ | TDZ |

- `var` имеет область видимости функции, а не блока.

- `let` и `const` имеют блочную область видимости.

- `const` запрещает переприсваивание переменной, но не изменение свойств объекта.

- Для современного кода предпочтителен `const`, а `let` используется при необходимости переприсваивания.

JavaScript

```javascript
const user = { name: "John" };
user.name = "Alex"; // OK
user = {};          // TypeError
```

## 2. Hoisting и Temporal Dead Zone

**Hoisting** — механизм, благодаря которому объявления обрабатываются при создании контекста выполнения до исполнения соответствующих строк кода.

JavaScript

```javascript
console.log(a); // undefined
var a = 10;

console.log(b); // ReferenceError
let b = 20;
```

- `var` инициализируется `undefined`.

- `let` и `const` существуют до строки объявления, но остаются неинициализированными.

- **TDZ** — участок выполнения от начала scope до инициализации переменной.

- Function Declaration обычно доступна до её текстового объявления.

Важно: JavaScript физически не перемещает объявления вверх — это упрощённая модель объяснения.

## 3. Lexical Scope

Область видимости определяется местом объявления функции, а не местом её вызова.

JavaScript

```javascript
const x = 10;

function outer() {
    const x = 20;

    return function inner() {
        console.log(x);
    };
}

const fn = outer();
fn(); // 20
```

- Функция имеет доступ к переменным внешних lexical scopes.

- Поиск переменной идёт из текущей области наружу.

- Внутренние переменные могут затенять внешние — shadowing.

- Scope определяется лексически, в отличие от динамического `this` обычных функций.

Это фундамент для понимания closures.

## 4. Closures

**Closure — функция, сохраняющая доступ к переменным внешнего лексического окружения даже после завершения вызова внешней функции.**

JavaScript

```javascript
function counter() {
    let count = 0;

    return () => ++count;
}

const c = counter();

c(); // 1
c(); // 2
```

- Замыкание сохраняет доступ к binding, а не просто копию значения.

- Используется для инкапсуляции, callbacks, memoization, debounce, фабрик функций.

- Может удерживать объекты в памяти, пока живо замыкание, с учётом оптимизаций движка.

Классический вопрос:

JavaScript

```javascript
for (var i = 0; i < 3; i++) {
    setTimeout(() => console.log(i), 0);
}

// 3, 3, 3
```

С `let` результат будет `0, 1, 2`, потому что каждая итерация получает отдельный binding.

## 5. `this` Binding

У обычных функций `this` определяется способом вызова.

JavaScript

```javascript
const user = {
    name: "John",
    say() {
        console.log(this.name);
    }
};

user.say(); // John

const fn = user.say;
fn(); // undefined в strict mode: this === undefined
```

Основные правила:

| Вызов | `this` |
| --- | --- |
| `obj.method()` | `obj` |
| `fn()` | `undefined` в strict mode |
| `fn.call(obj)` | `obj` |
| `fn.apply(obj)` | `obj` |
| `fn.bind(obj)` | Привязанный `obj` |
| `new Constructor()` | Создаваемый объект |

- `call` и `apply` сразу вызывают функцию.

- `bind` возвращает новую функцию с привязанным контекстом.

- Стрелочные функции используют лексический `this`.

**Senior-нюанс:** при передаче метода как callback часто теряется ожидаемый контекст.

## 6. Arrow Functions

JavaScript

```javascript
const sum = (a, b) => a + b;
```

Отличия от обычных функций:

- Нет собственного `this`.

- Нет собственного `arguments`.

- Нельзя вызывать через `new`.

- Нет собственного свойства `prototype` для конструирования.

- Не могут быть generator functions.

JavaScript

```javascript
class Timer {
    constructor() {
        this.count = 0;
    }

    start() {
        setInterval(() => {
            this.count++;
        }, 1000);
    }
}
```

Стрелочная функция берёт `this` из `start()`.

Не стоит бездумно использовать стрелочные функции как методы объектов, если нужен динамический `this`.

## 7. Prototypes и Prototype Chain

JavaScript реализует наследование через прототипы.

Каждый обычный объект имеет внутреннюю ссылку `[[Prototype]]` на другой объект или `null`.

При обращении к свойству движок ищет его:

1. В самом объекте.

2. В его прототипе.

3. Далее по prototype chain.

4. До нахождения свойства или окончания цепочки.

JavaScript

```javascript
const animal = {
    eat() {
        console.log("Eating");
    }
};

const dog = Object.create(animal);
dog.eat(); // Eating
```

Нужно различать:

- `Object.getPrototypeOf(obj)` — прототип объекта.

- `Constructor.prototype` — объект, используемый как прототип экземпляров при обычном `new Constructor()`.

- `Object.hasOwn(obj, "x")` — проверяет собственное свойство.

- `"x" in obj` — проверяет всю цепочку.

**Senior-нюанс:** prototype chain связан с inheritance, shadowing, property lookup и prototype pollution.

## 8. Classes и Inheritance

`class` предоставляет синтаксис для прототипно-ориентированной модели JavaScript.

JavaScript

```javascript
class Animal {
    constructor(name) {
        this.name = name;
    }

    speak() {
        return this.name;
    }
}

class Dog extends Animal {
    speak() {
        return super.speak() + " barks";
    }
}
```

- `extends` настраивает цепочки прототипов.

- `super` предоставляет доступ к родительскому поведению.

- В производном конструкторе до использования `this` требуется `super()`.

- Методы обычно находятся в `prototype`, а не копируются в каждый экземпляр.

- `#field` — приватное поле на уровне языка.

- Поддерживаются `static`, getters/setters.

Отличие от C#: JavaScript остаётся динамическим языком с прототипным наследованием, несмотря на похожий синтаксис классов.

## 9. Equality: `==` vs `===`

- `===` — сравнение без неявного преобразования типов.

- `==` — сравнение с возможным приведением типов.

JavaScript

```javascript
5 == "5"        // true
5 === "5"       // false

null == undefined // true
null === undefined // false

NaN === NaN     // false
Object.is(NaN, NaN) // true
```

Объекты сравниваются по идентичности:

JavaScript

```javascript
{} === {} // false

const a = {};
const b = a;

a === b // true
```

Дополнительно:

- `Object.is()` различает `+0` и `-0`, считает `NaN` равным самому себе.

- `Map` и `Set` используют SameValueZero для ключей и элементов.

- В обычном коде предпочтителен `===`.

## 10. Type Coercion

JavaScript может неявно приводить значения к другим типам.

JavaScript

```javascript
"5" + 2   // "52"
"5" - 2   // 3
true + 1  // 2
[] + []   // ""
```

Falsy-значения:

`false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`.

Пустые массивы и объекты — truthy.

Важное отличие операторов:

JavaScript

```javascript
0 || 100  // 100
0 ?? 100  // 0
```

- `||` использует проверку truthy/falsy.

- `??` проверяет только `null` и `undefined`.

- `?.` позволяет безопасно прерывать доступ при `null` или `undefined`.

**Senior-нюанс:** ошибки с coercion особенно часто проявляются при работе с API-данными, формами и конфигурациями.

## 11. Primitive vs Reference Values

Семь примитивных типов:

`string`, `number`, `bigint`, `boolean`, `undefined`, `symbol`, `null`.

Массивы, функции, классовые экземпляры и обычные объекты относятся к объектам.

JavaScript

```javascript
let a = 10;
let b = a;

b = 20;
console.log(a); // 10
```

Для объектов копируется значение ссылки:

JavaScript

```javascript
const a = { count: 1 };
const b = a;

b.count = 10;
console.log(a.count); // 10
```

Главные тезисы:

- Примитивы immutable.

- Объекты могут быть mutable.

- Аргументы функций передаются по значению.

- При передаче объекта копируется значение ссылки, а не сам объект.

- Переприсваивание параметра не заменяет объект у вызывающей стороны.

Не следует утверждать, что все примитивы обязательно находятся в stack, а все объекты в heap: конкретное размещение зависит от JS-движка.

## 12. Destructuring, Spread, Rest

**Destructuring** позволяет извлекать значения:

JavaScript

```javascript
const user = { name: "John", age: 30 };
const { name, age } = user;

const [first, second] = [10, 20];
```

**Spread** разворачивает элементы или свойства:

JavaScript

```javascript
const arr = [...oldArr, 10];
const copy = { ...original };
```

**Rest** собирает оставшиеся значения:

JavaScript

```javascript
function sum(...numbers) {
    return numbers.reduce((a, b) => a + b, 0);
}
```

Основной подвох — shallow copy:

JavaScript

```javascript
const a = { profile: { age: 20 } };
const b = { ...a };

b.profile.age = 30;

console.log(a.profile.age); // 30
```

Для глубокой копии некоторых типов данных подходит `structuredClone()`, но он не поддерживает произвольные значения, например функции.

## 13. Symbols, Iterators, Generators

### Symbol

Создаёт уникальное примитивное значение.

JavaScript

```javascript
Symbol("id") === Symbol("id") // false
```

Применение: уникальные ключи, метапротоколы языка, `Symbol.iterator`, `Symbol.toStringTag`.

### Iterator

Объект с методом `next()`, возвращающим:

JavaScript

```javascript
{ value: 10, done: false }
```

Iterable реализует метод `Symbol.iterator`.

Массивы, строки, `Map` и `Set` — iterable.

### Generator

Функция, которую можно приостанавливать через `yield` и возобновлять через `next()`.

JavaScript

```javascript
function* numbers() {
    yield 1;
    yield 2;
    yield 3;
}

for (const n of numbers()) {
    console.log(n);
}
```

Генераторы полезны для ленивых последовательностей и реализации собственных iterables. Асинхронные генераторы (`async function*`) работают с `for await...of`.

---

## Что обязательно уметь объяснить на Senior-интервью

| Вопрос | Ключевой механизм |
| --- | --- |
| Почему `var` в цикле ведёт себя иначе, чем `let`? | Scope, closures, bindings |
| Почему теряется `this` при передаче метода? | Call-site binding |
| Может ли `const`-объект изменяться? | Binding vs mutability |
| Как устроено наследование `class`? | Prototype chain |
| Почему `{} !== {}`? | Identity |
| Почему `"5" + 2` и `"5" - 2` дают разные типы? | Type coercion |
| Почему spread не копирует вложенные объекты? | Shallow copy |
| Как closures влияют на память? | Reachability, GC |
| Чем iterator отличается от iterable? | `next()` vs `Symbol.iterator` |
| Когда нужен generator? | Lazy evaluation |

**Рекомендуемый порядок повторения:** Closures и Lexical Scope → Hoisting → `this` и Arrow Functions → Prototypes и Classes → Equality и Coercion → Reference Semantics → Iterators и Generators.

Именно эти механизмы позволяют отвечать на вопросы не только о результате выполнения JavaScript-кода, но и о причинах такого поведения.
