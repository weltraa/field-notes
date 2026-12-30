<a id='top'></a>

## Data types

In JavaScript, **values have types**. A variable can hold a number
and later a string. The seven primitive types have immutable values.
Objects have identity, and their properties can usually change.

### Checking types

The `typeof` operator returns a string describing its operand.

| Type | Example | `typeof` result |
|---|---|---|
| Undefined | `undefined` | `"undefined"` |
| Null | `null` | `"object"` |
| Boolean | `true` | `"boolean"` |
| [Number](./03-numbers-and-bigint.md) | `2.5` | `"number"` |
| [BigInt](./03-numbers-and-bigint.md#bigint) | `42n` | `"bigint"` |
| [String](./04-strings-and-regular-expressions.md) | `"hi"` | `"string"` |
| Symbol | `Symbol()` | `"symbol"` |
| [Object](./09-objects-and-prototypes.md) | `{}`, `[]` | `"object"` |
| Object (callable) | `() => 1` | `"function"` |

For historical reasons, `typeof null` gives `"object"` even though
`null` is a primitive. Test for it with `value === null`.
Use `Array.isArray(value)` to recognize an [array](./10-arrays.md).

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Undefined and null

Each of these types has a single value. Reading a missing property
gives `undefined`. An ordinary function also returns `undefined` when
it reaches the end of its body. We often use `null` to mark an
intentional absence.

```js
const node = { parent: null, label: undefined };

node.parent;                  // null
node.label;                   // undefined
node.color;                   // undefined
Object.hasOwn(node, "label"); // true
Object.hasOwn(node, "color"); // false
```

`Object.hasOwn()` <sup>ES2022</sup> checks whether the object itself
defines a property, even when its value is `undefined`. The `in`
operator also finds
[inherited properties](./09-objects-and-prototypes.md#prototype-chain).

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Booleans

A boolean is either `true` or `false`. Comparisons produce booleans.
`Boolean(value)` shows how a condition treats a value.

```js
3 < 5;            // true
Boolean("");      // false
Boolean("false"); // true
Boolean([]);      // true
```

An empty string is falsy. Every nonempty string is truthy. See
[truthiness](./06-expressions-and-operators.md#truthiness-and-short-circuiting)
for the full list of falsy primitives.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Symbols

A **symbol** <sup>ES6</sup> provides a unique property key. Each
call to `Symbol()` creates a new symbol. Its optional description
helps identify it while debugging.

```js
const id = Symbol("id");
const node = { id: 1, [id]: 2 };

node.id;            // 1
node[id];           // 2
node[Symbol("id")]; // undefined
Object.keys(node);  // ["id"]

const symbols = Object.getOwnPropertySymbols(node);
symbols[0] === id; // true
```

Symbol keys avoid name collisions but remain discoverable. To share
a symbol by name, use `Symbol.for()` with the global symbol registry.

```js
const key = Symbol.for("id");

key === Symbol.for("id");    // true
Symbol.keyFor(key);          // "id"
Symbol.keyFor(Symbol("id")); // undefined
String(key);                 // "Symbol(id)"
```

Use `String(key)` to include a symbol in text. Implicit conversion
to text, numeric conversion, ordering comparisons and calling
`new Symbol()` all throw a `TypeError`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Well-known symbols

JavaScript uses built-in symbols to let objects customize operations.
For example, `for...of` calls the method at `Symbol.iterator` to get
an [iterator](./12-iterators-and-generators.md#iteration). In older
specifications, `@@iterator` denotes the same symbol.

| Symbol | What it controls |
|---|---|
| `Symbol.hasInstance` | How `instanceof` tests a value. |
| `Symbol.isConcatSpreadable` | Whether `concat()` expands an object. |
| `Symbol.iterator` | How to obtain an iterator. |
| `Symbol.asyncIterator` <sup>ES2018</sup> | How to get an async iterator. |
| `Symbol.match` | How `match()` finds matches. |
| `Symbol.matchAll` <sup>ES2020</sup> | How `matchAll()` yields matches. |
| `Symbol.replace` | How `replace()` substitutes text. |
| `Symbol.search` | How `search()` locates a match. |
| `Symbol.split` | How `split()` separates text. |
| `Symbol.species` | Which constructor methods like `map()` use for results. |
| `Symbol.toPrimitive` | How an object converts to a primitive. |
| `Symbol.toStringTag` | The name used by `Object.prototype.toString()`. |
| `Symbol.unscopables` | Which names the legacy `with` statement ignores. |

These symbols have no entry in the global registry.
`Symbol.keyFor(Symbol.iterator)` returns `undefined`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [01. Program structure](./01-program-structure.md) ·
[Contents](./README.md#contents) ·
[03. Numbers and BigInt](./03-numbers-and-bigint.md) →
