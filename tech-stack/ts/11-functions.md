<a id='top'></a>

## Functions

A **signature** describes which arguments a
[JavaScript function](../js/08-functions.md) accepts and what type of
value it returns.

### Signatures

```ts
function area(width: number, height: number): number {
  return width * height;
}

area(3, 4); // 12
// area("3", 4); // Error: the first argument must be a number.
```

The last `: number` checks the return value. Without it, TypeScript
infers `number` from the multiplication. Under `strict`, parameters
need annotations when the compiler would otherwise infer an implicit
`any`.

A **function type** describes the entire call. In the assignment below,
the expected type supplies the parameter types by position. This is
**contextual typing**.

```ts
type Measure = (width: number, height: number) => number;

const perimeter: Measure = (w, h) => 2 * (w + h);
perimeter(3, 4); // 14
```

Both `w` and `h` are numbers. Their names can differ from the names in
the function type.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Parameters

| Declaration | Arguments | Type in the body |
|---|---|---|
| `x: string` | One string | `string` |
| `x?: string` | Optional string | `string \| undefined` |
| `x = "a"` | Optional string | `string` |
| `...xs: string[]` | Zero or more strings | `string[]` |
| `...xs: [string, number]` | A string and a number | `[string, number]` |

An optional parameter can still be `undefined` inside the body. A
[default](../js/08-functions.md#default-rest-and-spread) supplies a
value when we omit that argument or pass `undefined`. A required
parameter typed `string | undefined` still occupies an argument slot.

A [tuple](./04-arrays-and-tuples.md#tuple-positions) as a rest parameter
<sup>TS 3.0</sup> specifies the type at each position. Spreading a
tuple into a call preserves the argument count and order.

```ts
function repeat(...pair: [string, number]) {
  return pair[0].repeat(pair[1]);
}

const args: [string, number] = ["ab", 2];
repeat(...args); // "abab"
// repeat(2, "ab"); // Error: the argument types are reversed.
```

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Callbacks

A [callback](../js/08-functions.md#callbacks) type describes how the
caller invokes it. The implementation can ignore trailing arguments.

```ts
type Visit = (value: string, index: number) => void;

function visit(values: string[], fn: Visit) {
  values.forEach(fn);
}

const initials: string[] = [];
visit(["Ada", "Lin"], name => initials.push(name.charAt(0)));
initials; // ["A", "L"]
```

- Omitting `index` in the arrow is valid. Writing `index?: number`
  in `Visit` would let the caller omit the index entirely.
- The [`void` return type](./03-special-types.md#void) lets the caller
  ignore the number returned by `push()`.

With `strictFunctionTypes` <sup>TS 2.6</sup>, a function assigned to
a callback must accept every input the caller is allowed to supply.

```ts
type Write = (input: string | number) => void;
const trim = (s: string) => s.trim();
// const write: Write = trim; // Error: trim cannot accept numbers.
```

This direction of checking is called **contravariance**. It applies
to function properties such as `write: (x: T) => void`.
[Method syntax](./07-interfaces.md#properties-and-methods) allows
parameter compatibility in either direction.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Overloads

Use **overload signatures** to describe different valid combinations
of arguments. A single implementation must support all of them.

```ts
function sum(values: number[]): number;
function sum(a: number, b: number): number;
function sum(input: number[] | number, b = 0) {
  if (typeof input === "number") return input + b;
  return input.reduce((total, n) => total + n, 0);
}

sum([1, 2, 3]); // 6
sum(2, 3);      // 5
// sum(2); // Error: no overload accepts a single number.
```

Only the first two signatures are visible to callers. The default
for `b` belongs to the implementation. A single union parameter is
often simpler when the argument count and result type stay the same.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Typing `this`

A leading `this` parameter <sup>TS 2.0</sup> specifies the receiver
that a [method call](../js/08-functions.md#methods-and-this) requires.
TypeScript removes this parameter from the emitted JavaScript.

```ts
function add(this: { x: number }, n: number) {
  return this.x + n;
}

const point = { x: 3, add };
point.add(2);          // 5
add.call({ x: 5 }, 2); // 7
// add(2); // Error: the call needs a receiver with an x property.
```

`strictBindCallApply` <sup>TS 3.2</sup> also checks the receiver and
arguments passed through `bind`, `call` and `apply`. Both this check
and `strictFunctionTypes` are part of `strict`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Async functions

An [`async` function](../js/15-asynchronous-code.md#async-and-await)
returns a promise. `Promise<T>` describes the type `T` of its fulfillment
value. The promise can still reject.

```ts
async function getCount(): Promise<number> {
  return 5;
}

const pending = getCount();  // Promise<number>
const count = await pending; // number
```

Inside `getCount`, the returned number becomes the fulfillment value.
Outside, `await` gives us that number.

TS 1.7 added full `async` support for ES2015 targets. Top-level
`await` <sup>TS 3.8</sup> requires a compatible
[module](./18-modules.md) and target.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [10. Enums](./10-enums.md) ·
[Contents](./README.md#contents) ·
[12. Classes](./12-classes.md) →
