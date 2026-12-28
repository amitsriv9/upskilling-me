# JavaScript & TypeScript — 3-Week Learning Plan
### For Python developers with no prior JS/TS experience

---

## About this plan

This plan assumes solid Python knowledge — functions, classes, decorators, async/await, type hints. No JavaScript or TypeScript experience needed. Every day pairs focused concepts with a hands-on mini-build. The Python↔JS comparisons throughout will make concepts click faster than starting from scratch.

**Quick setup:**
- Run JS instantly in the browser console (F12 → Console)
- For files: install Node.js, then run scripts with `node script.js`
- For TypeScript: `npm install -g typescript` then `tsc file.ts && node file.js`
- Editor: VS Code with the ESLint and Prettier extensions

---

## Week 1 — JavaScript fundamentals

### Day 1: Variables, types, and the JS mental model
- JS vs Python: interpreted, dynamically typed, runs in browser AND server (Node)
- `var`, `let`, `const` — always use `const` by default, `let` when reassignment needed, never `var`
- Primitive types: `string`, `number`, `boolean`, `null`, `undefined`, `symbol`, `bigint`
- `typeof` operator — understand why `typeof null === 'object'` (a historic bug)
- Template literals: `` `Hello ${name}` `` — equivalent to Python f-strings
- Type coercion: why `'5' + 3 === '53'` and `'5' - 3 === 2` — JS implicit conversion traps
- `===` vs `==` — always use `===` (strict equality, no coercion)
- **Project:** Rewrite a simple Python script (e.g. a temperature converter) in JS

### Day 2: Functions — declarations, expressions, and arrows
- Function declaration: `function greet(name) {}` — hoisted to top of scope
- Function expression: `const greet = function(name) {}` — not hoisted
- Arrow functions: `const greet = (name) => {}` — the most common modern syntax
- Default parameters: `function greet(name = 'World') {}` — same as Python
- Rest parameters: `function sum(...nums) {}` — equivalent to Python `*args`
- Destructuring in parameters: `function display({ name, age }) {}`
- Higher-order functions: passing functions as arguments (like Python's `map`, `filter`)
- **Project:** Build a small function library — map, filter, reduce implementations from scratch

### Day 3: Objects and arrays
- Objects as Python dicts: `{ key: value }` — but keys don't need quotes
- Dot notation vs bracket notation: `obj.name` vs `obj['name']`
- Object destructuring: `const { name, age } = person` — like Python tuple unpacking
- Spread operator: `{ ...obj1, ...obj2 }` — like `{**dict1, **dict2}` in Python
- Arrays as Python lists: `[1, 2, 3]` with similar methods
- Array methods: `map()`, `filter()`, `reduce()`, `find()`, `some()`, `every()`, `flat()`
- Array destructuring: `const [first, ...rest] = arr`
- **Project:** Process a JSON array of users — filter, transform, sort, and display

### Day 4: Scope, closures, and `this`
- `var` is function-scoped (avoid it); `let`/`const` are block-scoped like Python
- Hoisting: `var` declarations are hoisted, `let`/`const` are not
- Closures: a function that remembers its outer scope — equivalent to Python closures
- The `this` keyword: context-dependent (the most confusing JS concept for Python devs)
- `this` in a regular function vs arrow function — arrow functions inherit outer `this`
- `bind()`, `call()`, `apply()` — explicitly set `this`
- **Project:** Build a counter using closures — a factory function returning increment/decrement/reset

### Day 5: Prototypes, classes, and OOP
- Prototypal inheritance vs Python's class inheritance — different mechanism, similar result
- ES6 classes: `class Animal {}` with `constructor`, methods, `extends`, `super`
- `static` methods and properties
- Getters and setters: `get name() {}` and `set name(val) {}`
- Private fields with `#`: `#privateField` — available in modern JS
- Understanding `instanceof` and `typeof`
- **Project:** Build a class hierarchy: `Shape` → `Circle`, `Rectangle` with area and perimeter methods

### Day 6: The event loop, callbacks, and Promises
- JS is single-threaded — understand the call stack and event loop
- The problem with callbacks: callback hell and why it was painful
- Promises: `new Promise((resolve, reject) => {})` — like Python's `concurrent.futures.Future`
- `.then()`, `.catch()`, `.finally()` chaining
- `Promise.all()`, `Promise.race()`, `Promise.allSettled()`, `Promise.any()`
- Error handling in promise chains
- **Project:** Build a promise-based delay function and chain 3 async operations

### Day 7: Async/await and error handling
- `async`/`await` — syntactic sugar over Promises, nearly identical to Python's `async`/`await`
- `await` can only be used inside `async` functions (or top-level in modern Node)
- `try`/`catch`/`finally` for async error handling — same pattern as Python
- Running tasks in parallel: `await Promise.all([task1(), task2()])` vs sequential await
- `fetch()` API: making HTTP requests from JS (like Python's `requests` library)
- Handling fetch errors — `fetch()` only rejects on network failure, not HTTP errors
- **Project:** Fetch data from a public API (JSONPlaceholder), handle loading and error states

---

## Week 2 — Intermediate JavaScript

### Day 8: Modules and project structure
- ES Modules: `export` and `import` — like Python's `from module import func`
- Named exports: `export const add = () => {}` and `import { add } from './math.js'`
- Default exports: `export default class App {}` and `import App from './app.js'`
- CommonJS (Node.js): `module.exports` and `require()` — the older Node module system
- When you'll see each: ESM in modern frontend, CommonJS in older Node codebases
- Dynamic imports: `const module = await import('./module.js')` for lazy loading
- **Project:** Refactor your week 1 utilities into a proper module structure

### Day 9: Error handling and debugging
- Error types: `Error`, `TypeError`, `RangeError`, `ReferenceError`, `SyntaxError`
- Creating custom error classes: `class ValidationError extends Error {}`
- Throwing errors: `throw new Error('message')` — same as Python's `raise`
- Global error handling: `window.onerror` and `process.on('uncaughtException')`
- Debugging with `console`: `log`, `warn`, `error`, `table`, `time`, `group`
- Using VS Code's built-in debugger with breakpoints — far more powerful than `print()`
- **Project:** Build a form validator that throws typed custom errors with meaningful messages

### Day 10: Iterators, generators, and symbols
- Iterables and the iterator protocol — equivalent to Python's `__iter__` and `__next__`
- `for...of` loop — iterates over any iterable (arrays, strings, Maps, Sets)
- `for...in` loop — iterates over object keys (avoid on arrays, use on objects)
- Generator functions: `function* gen() { yield value }` — same concept as Python generators
- Lazy evaluation with generators — infinite sequences, streaming data
- `Symbol` — unique primitive for object property keys, used in iterator protocol
- **Project:** Build a paginated data generator that lazily yields pages of results

### Day 11: Maps, Sets, WeakMap, and WeakRef
- `Map` vs plain object: `Map` allows any key type, maintains insertion order — like Python `dict`
- `Set` vs array: unique values only — identical to Python `set`
- `Map` methods: `set()`, `get()`, `has()`, `delete()`, `size`, `entries()`
- `Set` methods: `add()`, `has()`, `delete()`, iteration
- `WeakMap` and `WeakSet`: keys are weakly referenced (garbage collected when no other refs)
- When to use each: `Map` for key-value with non-string keys, `Set` for unique collections
- **Project:** Build a cache using `Map` with TTL expiry, and a tag deduplicator with `Set`

### Day 12: Functional programming patterns
- Pure functions: same input always produces same output, no side effects
- Immutability: `Object.freeze()`, spread operator patterns, avoiding mutation
- Function composition: `const composed = (x) => f(g(x))` — like Python's `functools`
- Currying: transforming `f(a, b)` into `f(a)(b)` — partial application
- Memoization: caching function results — like Python's `@functools.lru_cache`
- Method chaining: `arr.filter().map().reduce()` — fluent interface pattern
- **Project:** Build a data transformation pipeline using composition and currying

### Day 13: Regular expressions and string manipulation
- Regex in JS: `/pattern/flags` literal syntax — same concepts as Python `re` module
- Flags: `g` (global), `i` (case insensitive), `m` (multiline), `s` (dotAll)
- `String` methods: `match()`, `matchAll()`, `replace()`, `replaceAll()`, `search()`, `split()`
- Named capture groups: `/(?<year>\d{4})-(?<month>\d{2})/`
- String methods worth knowing: `trim()`, `padStart()`, `padEnd()`, `repeat()`, `includes()`, `startsWith()`
- Template literal tags: advanced template processing
- **Project:** Build a markdown-to-HTML converter using regex and string methods

### Day 14: Week 2 project — build a CLI tool in Node.js
- Build a command-line task manager using Node.js (like a Python Click app)
- Read and write tasks to a JSON file using `fs.promises` (async file I/O)
- Parse command-line arguments with `process.argv`
- Commands: `add <task>`, `list`, `done <id>`, `delete <id>`
- Use ES Modules, custom error classes, and async/await throughout
- Coloured terminal output with ANSI escape codes

---

## Week 3 — TypeScript

### Day 15: Why TypeScript and basic types
- TypeScript = JavaScript + static types — like Python's type hints but enforced at compile time
- TS catches errors at compile time; Python hints are optional and runtime-ignored by default
- Install and configure: `npm install -g typescript`, create `tsconfig.json`
- Basic types: `string`, `number`, `boolean`, `null`, `undefined`, `any`, `unknown`, `never`, `void`
- `any` turns off type checking — avoid it; use `unknown` instead and narrow it
- Type annotations: `const name: string = 'Amit'`
- Function annotations: `function add(a: number, b: number): number {}`
- **Project:** Rewrite your Day 2 function library in TypeScript with full type annotations

### Day 16: Interfaces and type aliases
- `interface` vs `type` alias — both define object shapes; prefer `interface` for objects
- Defining object shapes: `interface User { name: string; age: number }`
- Optional properties: `age?: number` — same concept as Python's `Optional[int]`
- Readonly properties: `readonly id: string`
- `type` aliases for unions, intersections, and primitives: `type ID = string | number`
- Union types: `string | number` — like Python's `Union[str, int]` or `str | int`
- Intersection types: `TypeA & TypeB` — combines both shapes
- **Project:** Define interfaces for a blog system: `Post`, `Author`, `Comment`, `Tag`

### Day 17: Generics
- Generics = TypeScript's equivalent of Python's `TypeVar` and `Generic`
- Generic functions: `function identity<T>(arg: T): T { return arg }`
- Generic interfaces: `interface ApiResponse<T> { data: T; error: string | null }`
- Generic constraints: `function getLength<T extends { length: number }>(arg: T): number`
- Multiple type parameters: `function pair<K, V>(key: K, value: V): [K, V]`
- Built-in generic utility types: `Array<T>`, `Promise<T>`, `Map<K, V>`
- **Project:** Build a generic `Stack<T>` and `Queue<T>` class with full type safety

### Day 18: Utility types
- `Partial<T>` — makes all properties optional (useful for update/patch operations)
- `Required<T>` — makes all properties required
- `Readonly<T>` — makes all properties readonly
- `Pick<T, K>` — select a subset of properties: `Pick<User, 'name' | 'email'>`
- `Omit<T, K>` — exclude properties: `Omit<User, 'password'>`
- `Record<K, V>` — creates an object type with keys K and values V
- `Exclude<T, U>`, `Extract<T, U>`, `NonNullable<T>`, `ReturnType<T>`, `Parameters<T>`
- **Project:** Build a type-safe API client using utility types for request/response shapes

### Day 19: Advanced types and type narrowing
- Type guards: `typeof`, `instanceof`, `in` operator checks narrow union types
- Custom type guards: `function isUser(obj: unknown): obj is User {}`
- Discriminated unions: a shared literal property used to narrow types
- Template literal types: `` type EventName = `on${string}` ``
- Conditional types: `type IsString<T> = T extends string ? true : false`
- Mapped types: transform every property of a type programmatically
- `infer` keyword: extract types from within conditional types
- **Project:** Build a type-safe event emitter using discriminated unions and generics

### Day 20: TypeScript with classes and decorators
- Class type annotations: properties, constructor parameters, return types
- Access modifiers: `public`, `private`, `protected` — enforced at compile time unlike Python's `_` convention
- `readonly` on class properties
- Abstract classes: `abstract class Shape {}` — like Python's `ABC`
- Implementing interfaces: `class Dog implements Animal {}`
- Introduction to decorators: `@Injectable`, `@Component` — like Python decorators but with TS metadata
- `tsconfig.json` deep dive: `strict`, `target`, `module`, `paths`, `baseUrl`
- **Project:** Rewrite your Day 5 class hierarchy in TypeScript with interfaces and abstract classes

### Day 21: Capstone project — typed REST API client
- Build a fully typed API client for a public REST API (e.g. GitHub or JSONPlaceholder)
- Define TypeScript interfaces for every request and response shape
- Use generics for a reusable `fetchJson<T>(url: string): Promise<T>` function
- Handle errors with a typed custom error class: `class ApiError extends Error`
- Use utility types (`Partial`, `Pick`, `Omit`) for create/update/list operations
- Write a CLI that uses the client to list, create, and delete resources
- Zero `any` types — full strict mode throughout

---

## Python → JavaScript/TypeScript mental model

| Python | JavaScript / TypeScript |
|---|---|
| `None` | `null` and `undefined` (JS has both) |
| `f"Hello {name}"` | `` `Hello ${name}` `` |
| `*args` | `...rest` rest parameters |
| `**kwargs` | destructured object parameter `{ ...opts }` |
| `dict` | object `{}` or `Map` |
| `list` | array `[]` |
| `set` | `Set` |
| `async def` / `await` | `async function` / `await` (nearly identical) |
| `Optional[str]` | `string \| null` or `string?` |
| `Union[str, int]` | `string \| number` |
| `TypeVar('T')` | `<T>` generic |
| `@dataclass` | `interface` or typed class |
| `@functools.lru_cache` | manual memoization with `Map` |
| `from module import func` | `import { func } from './module'` |
| `raise ValueError()` | `throw new Error()` |
| `try/except/finally` | `try/catch/finally` |

---

## Key differences to internalise

- **`null` vs `undefined`:** Python has only `None`. JS has both — `null` is intentional absence, `undefined` is uninitialised. You'll see both constantly
- **Semicolons:** Optional in JS due to ASI (Automatic Semicolon Insertion). Use Prettier to handle this automatically
- **`this` has no Python equivalent:** It's the most JS-specific concept. Arrow functions don't have their own `this` — they inherit from the enclosing scope
- **Prototypal inheritance:** Under the hood, JS classes are syntactic sugar over prototypes. You rarely need to care, but knowing it exists helps when debugging
- **Type coercion:** Python raises `TypeError` for `'5' + 3`. JS silently converts. Always use `===` and be explicit about types
- **Hoisting:** Variable and function declarations are moved to the top of their scope at runtime. `let`/`const` are hoisted but not initialised (temporal dead zone)

---

## Study tips

- **Use the browser console constantly** — it is your Python REPL equivalent
- **TypeScript strict mode from day 1** — set `"strict": true` in `tsconfig.json` and never turn it off
- **Don't fight `this`** — use arrow functions by default and `this` confusion disappears
- **Read error messages carefully** — TypeScript errors are verbose but precise, like a strict compiler
- **After this plan:** learn React.js — TypeScript + React is the dominant frontend stack and everything from this plan applies directly
