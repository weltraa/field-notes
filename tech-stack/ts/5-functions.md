<a id="readme-top"></a>

## Functions

A *signature* tells us which arguments we can pass to a
[JavaScript function](../js/6-functions.md) and what type of value
we get back.

### Signatures

```typescript
function area(width: number, height: number): number {
  return width * height;
}

area(3, 4); // 12
// area("3", 4); // Error: the first argument must be a number.
```

The last `: number` checks the return value. If we leave it out,
TypeScript infers `number` from the multiplication. A standalone
function like `area` still needs parameter types under `strict`.

We can also describe the whole function with a *function type*.

```typescript
type Measure = (width: number, height: number) => number;

const perimeter: Measure = (w, h) => 2 * (w + h);
perimeter(3, 4); // 14
```

**Where did `w` and `h` get their types?** The expected type `Measure`
supplies them by position. This is called *contextual typing*.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Parameters

| Parameter | What can we pass? | Type inside the function |
|---|---|---|
| `name: string` | One string | `string` |
| `name?: string` | A string, `undefined` or nothing | `string \| undefined` |
| `name = "Guest"` | A string, `undefined` or nothing | `string` |
| `...names: string[]` | Zero or more strings | `string[]` |
| `...pair: [string, number]` <sup>TS 3.0</sup> | A string followed by a number | `[string, number]` |

An optional parameter can still be `undefined` inside the function.
A [default](../js/6-functions.md#default-rest-and-spread) supplies a
value before the body runs.

```typescript
function greet(name = "Guest", title?: string) {
  return title ? `Hello, ${title} ${name}` : `Hello, ${name}`;
}

greet();            // "Hello, Guest"
greet("Lee", "Dr"); // "Hello, Dr Lee"
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Callbacks

A callback type describes how the **caller** will use the function.
The callback itself may ignore arguments it receives.

```typescript
function visit(names: string[], fn: (name: string, index: number) => void) {
  names.forEach(fn);
}

const initials: string[] = [];
visit(["Ada", "Lin"], name => initials.push(name.charAt(0)));
initials; // ["A", "L"]
```

Here `name` is inferred as `string`. We can omit `index` in the arrow.
Writing `index?: number` in the callback type would let `visit` call
`fn` without an index.

<details>
<summary><strong>Under the hood</strong> · Why can a callback returning a number fit <code>void</code>?</summary>

`push()` returns the new array length. The callback type tells `visit`
to ignore that result. JavaScript still computes it.

```typescript
const save: (name: string) => void = name => initials.push(name);
const result = save("M"); // TypeScript sees void. JavaScript returns 3.
```

An explicit return annotation on the function body has a different
effect. In `function saveName(): void { ... }`, a statement such as
`return 3;` is a type error.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Overloads

Use *overloads* when a function accepts distinct combinations of
arguments. Suppose we can total a list of prices or multiply one
price by a quantity.

```typescript
function total(prices: number[]): number;
function total(price: number, quantity: number): number;
function total(input: number[] | number, quantity = 1) {
  if (typeof input === "number") return input * quantity;
  return input.reduce((sum, price) => sum + price, 0);
}

total([2, 3, 5]); // 10
total(5, 3);      // 15
// total(5); // Error: no overload accepts a single number.
```

Only the first two signatures are visible to callers. The third
supplies the single JavaScript implementation. Its default value
cannot make `total(5)` a valid call in TypeScript.

If the same operation works for both input types with the same
result type, a single union parameter is often simpler.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Typing `this`

A leading `this` parameter <sup>TS 2.0</sup> specifies the object a
[method call](../js/6-functions.md#methods-and-this) needs.
The compiler removes it from the JavaScript parameter list.

```typescript
function subtotal(this: { price: number }, quantity: number) {
  return this.price * quantity;
}

const cart = { price: 5, subtotal };
cart.subtotal(3);               // 15
subtotal.call({ price: 4 }, 3); // 12
// subtotal(3); // Error: the call has no receiver with a price.
```

With `strictBindCallApply` <sup>TS 3.2</sup>, included in `strict`,
TypeScript also checks the arguments to `call`, `bind` and `apply`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Async functions

An [`async` function](../js/10-asynchronous-code.md#async-and-await)
returns a promise. Its type tells us what we get if it fulfills.
ES2015 targets gained full support <sup>TS 1.7</sup> after an
experimental release in TS 1.6.

```typescript
async function getPrice(): Promise<number> {
  return 5;
}

const pending = getPrice();  // Promise<number>
const price = await pending; // 5
```

The top-level `await` <sup>TS 3.8</sup> gives `price` the type `number`.
The promise can still reject. Run this example in a [module](./9-modules-and-declarations.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [4. Narrowing](./4-narrowing.md) · [Contents](./README.md#contents) · [6. Objects and classes](./6-objects-and-classes.md) →
