## Modern JavaScript — Complete Summary

---

### Variables

`const` by default. `let` when you need to reassign. Never `var`. `const` doesn't mean immutable — objects and arrays declared with `const` can still be modified, you just can't reassign the variable to point to something else. Both `let` and `const` are block-scoped — they only exist inside the `{}` they were declared in.

---

### Template Literals

Backtick strings with `${}` for embedding expressions. Any valid JavaScript expression works inside the braces — variables, function calls, ternary operators, arithmetic. Multi-line strings work naturally without `\n`.

```javascript
const name = "Chinedu"
console.log(`Hello ${name}, you are ${age >= 18 ? "an adult" : "a minor"}.`)
```

---

### Destructuring

Pulling values out of objects and arrays into variables.

Object destructuring extracts by key name. You can rename while destructuring, provide defaults for missing keys, and destructure nested objects. Array destructuring extracts by position. You can skip items with commas and collect the rest with `...rest`. Destructuring in function parameters is extremely common in React.

```javascript
const { name, age = 18, address: { city } } = user
const [first, , third, ...rest] = scores
function greet({ name, age }) { ... }
```

---

### Spread and Rest

Both use `...` but in different contexts. Spread expands — it unpacks an array or object into individual elements. Rest collects — it gathers remaining items into an array. Spread is used for copying and merging arrays and objects without mutation. Rest is used in function parameters to accept any number of arguments and in destructuring to collect what's left over.

```javascript
const merged = { ...defaults, ...overrides }
const copy = [...original, newItem]
function sum(...numbers) { return numbers.reduce((a, b) => a + b, 0) }
const { name, ...rest } = user
```

---

### Arrow Functions

Shorter function syntax with implicit return when the body is a single expression. The critical difference from regular functions is `this` binding — arrow functions don't have their own `this`, they inherit it from the surrounding scope. This makes them the correct choice for callbacks and methods inside classes.

```javascript
const add = (a, b) => a + b
const double = n => n * 2
const greet = () => "Hello"
const process = (x) => {
    const result = x * 2
    return result
}
```

---

### Default Parameters

Same concept as Python. Defaults must come after required parameters. The default is used when the argument is `undefined` — not when it's `null` or `0`.

```javascript
function greet(name, greeting = "Hello") {
    return `${greeting}, ${name}`
}
```

---

### Object Shorthand and Computed Properties

When a variable name matches the key name you want, you can write just the name once. Methods can be written without the `function` keyword. Keys can be dynamic using `[]` around an expression.

```javascript
const user = { name, age }
const obj = { greet() { return "Hello" } }
const key = "score"
const record = { [key]: 85 }
```

---

### Array Methods

These replace most for loops in modern JavaScript. They all take a callback function and all return a new array except `find`, `findIndex`, `some`, `every`, `forEach`, and `reduce`. Chain them together for powerful data transformations.

`map` transforms every item and returns a new array of the same length. `filter` keeps only items that pass the test. `find` returns the first matching item or `undefined`. `findIndex` returns the index of the first match or `-1`. `some` returns `true` if at least one item passes. `every` returns `true` if all items pass. `reduce` accumulates all items into a single value. `forEach` iterates for side effects — returns nothing. `flat` flattens nested arrays. `flatMap` maps then flattens in one step.

```javascript
const passing = students
    .filter(s => s.score >= 50)
    .map(s => ({ ...s, grade: "Pass" }))
    .sort((a, b) => b.score - a.score)
```

---

### Asynchronous JavaScript

JavaScript is single-threaded but non-blocking. It offloads async operations — network requests, timers — and continues running. When the async operation completes, its callback runs via the event loop.

**Callbacks** were the original approach — passing a function to run when the operation completes. They lead to deeply nested code when chained.

**Promises** represent a future value. They have three states — pending, resolved, rejected. Chain `.then()` for success, `.catch()` for errors, `.finally()` for cleanup. `Promise.all` runs multiple in parallel and waits for all. `Promise.allSettled` waits for all regardless of failures. `Promise.race` resolves as soon as the first settles.

**`async/await`** is the modern standard. `async` functions always return a Promise. `await` pauses execution inside the async function until a Promise resolves without blocking the rest of the program. Always wrap in `try/catch` for error handling.

```javascript
async function loadData(id) {
    try {
        const response = await fetch(`/api/users/${id}`)
        if (!response.ok) throw new Error(`HTTP error: ${response.status}`)
        return await response.json()
    } catch (error) {
        console.error(error)
        throw error
    }
}
```

---

### The `fetch` API

The standard way to make HTTP requests from the browser. `fetch` only rejects on network failure — a 404 or 500 response is still a resolved Promise so always check `response.ok`. The response body must be explicitly parsed with `response.json()` for JSON or `response.text()` for plain text. Pass an options object for POST requests with method, headers, and body.

```javascript
const response = await fetch('/api/users', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(userData)
})
const data = await response.json()
```

---

### ES Modules

Named exports allow multiple exports per file — imported with curly braces. Default export is one main thing per file — imported without curly braces and can be named anything. Re-exporting from an index file creates a clean public API for a module folder.

```javascript
export const add = (a, b) => a + b          // named export
export default function User(name) { ... }   // default export

import { add } from './utils.js'             // named import
import User from './User.js'                 // default import
import { add as sum } from './utils.js'      // aliased import
```

---

### Classes

Syntactic sugar over JavaScript's prototype system. Same concepts as Python OOP — constructor, inheritance with `extends`, `super()` to call the parent, getters and setters with `get` and `set`, static methods with `static`. Private fields use `#` prefix — truly private, not just convention.

```javascript
class Student extends Person {
    #gpa = 0

    constructor(name, age, course) {
        super(name, age)
        this.course = course
    }

    get gpa() { return this.#gpa }
}
```

---

### Error Handling

`try/catch/finally` — same structure as Python. Custom errors extend the `Error` class. Always set `this.name` in custom errors so the error type is readable in logs.

```javascript
class ValidationError extends Error {
    constructor(message, field) {
        super(message)
        this.name = "ValidationError"
        this.field = field
    }
}
```

---

### Optional Chaining and Nullish Coalescing

Optional chaining `?.` safely accesses nested properties — returns `undefined` instead of throwing if anything in the chain is `null` or `undefined`. Works on properties, method calls, and array access.

Nullish coalescing `??` returns the right side only when the left side is `null` or `undefined` — unlike `||` which triggers on any falsy value including `0`, `""`, and `false`. Use `??` when `0` or empty string are valid values you want to preserve.

```javascript
const street = user?.address?.street
const name = user.name ?? "Anonymous"
const count = value ?? 0    // 0 is kept if value is 0, not replaced
```

---

### Key Differences From Python

Always use `===` for equality — never `==` which does type coercion. JavaScript has two empty values — `null` is intentional absence, `undefined` is an uninitialised variable. Arrays and empty objects `[]` `{}` are truthy in JavaScript unlike Python. Array length is a property not a function — `array.length` not `len(array)`. String methods use camelCase — `.toUpperCase()` not `.upper()`. Semicolons are optional due to automatic semicolon insertion — be consistent either way.

---

### The DOM

How JavaScript interacts with HTML in the browser. Select elements with `querySelector` and `querySelectorAll`. Modify content with `textContent` and `innerHTML`. Manage classes with `classList.add`, `classList.remove`, `classList.toggle`. Listen for events with `addEventListener`. Always call `e.preventDefault()` on form submit handlers to prevent page reload.

```javascript
const btn = document.querySelector('#submit')
btn.addEventListener('click', (e) => {
    e.preventDefault()
    const name = document.querySelector('#name').value
})
```

---

### Golden Rules of Modern JavaScript

Always use `const` by default, `let` when reassigning, never `var`. Always use `===` not `==`. Always use `async/await` over raw Promises for readability. Always check `response.ok` after a `fetch` call. Always use `??` instead of `||` when `0` or empty string are valid values. Never mutate arrays or objects directly when immutability matters — use spread to create copies. Chain array methods instead of writing multiple loops.
