<a id="readme-top"></a>

## Types and inference

A *type* describes the values we can use in a particular place.
Sometimes we write it ourselves. Often TypeScript can work it out
from the code.

### Annotations and inference

An **annotation** follows a colon. With **inference**, TypeScript
uses clues such as the initial value or the surrounding expression.

```typescript
let quantity: number = 2;
let price = 5;

price = 7;
// price = "7"; // Error: a string cannot be assigned to a number

const prices = [2, 5, 7];
prices.map(value => value.toFixed(2)); // ["2.00", "5.00", "7.00"]
```

TypeScript infers `number` for `price`. It also knows that `map()`
passes a number to the callback, so `value` gets its type from the
context. This is called *contextual typing*.

| Which values do we expect? | Type |
|---|---|
| Text, numbers or truth values | `string`, `number`, `boolean` |
| Arbitrarily large integers | `bigint` <sup>TS 3.2</sup> |
| Symbols | `symbol` <sup>TS 1.5</sup> |
| The two forms of absence | `null`, `undefined` |
| Any non-primitive value, including a function | `object` <sup>TS 2.2</sup> |

Use lowercase names for [JavaScript primitives](../js/2-data-types.md).
With `strictNullChecks` <sup>TS 2.0</sup>, a `number` excludes both `null` and
`undefined`. Write `number | null` when `null` is a valid alternative.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Literal types and widening

A string **literal type** <sup>TS 1.8</sup> such as `"tea"` allows one
specific value. The type `string` allows any string.

```typescript
const drink = "tea";       // Inferred type: "tea"
let selection = drink;     // Inferred type: string
selection = "coffee";

const order = { item: "tea" };
order.item = "coffee";     // Allowed

const ticket = { item: "tea" } as const;
// ticket.item = "coffee"; // Error: item is read-only
```

A `const` assertion (`as const`) <sup>TS 3.4</sup> preserves the literal
types in the expression and marks its object properties as read-only.
The JavaScript object remains mutable at runtime.

<details>
<summary><strong>Under the hood</strong> · Why does <code>order.item</code> accept another drink?</summary>

A `const` declaration keeps the same object in `order`. Its properties
can still change. TypeScript *widens* the literal `"tea"` to `string`
for that writable property. The same widening <sup>TS 2.1</sup> happens when
we initialize the `let` variable `selection` from `drink`.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Arrays and tuples

An [array](../js/7-collections.md#arrays) type tells us which values
can appear at any index. A *tuple* <sup>TS 1.3</sup> describes each position
separately.

```typescript
const menu: string[] = ["tea", "coffee"];
const line: [string, number] = ["tea", 2];

line[0].toUpperCase(); // "TEA"
line[1].toFixed(2);    // "2.00"
// line[2];            // Error: this tuple has no third position
```

| Type | What can it hold? |
|---|---|
| `string[]` or `Array<string>` | Any number of strings |
| `[string, number]` | A string followed by a number |
| `[string, number?]` <sup>TS 3.0</sup> | A string with an optional second element |
| `[item: string, quantity: number]` <sup>TS 4.0</sup> | A string and a number with labels for the reader |
| `readonly [string, number]` <sup>TS 3.4</sup> | A pair we can read but cannot update through this type |

**Does a tuple stay the same length?** The type of `line.length` is
the literal `2` <sup>TS 2.7</sup>. A mutable tuple still has array
methods such as `push()`. Calling `line.push(3)` changes the runtime
length to `3` while the compiler still expects `2`. Use a `readonly`
tuple to prevent such calls.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Special types

| Type | When do we use it? |
|---|---|
| `unknown` <sup>TS 3.0</sup> | Any value may arrive. Check it before using operations that require a specific type. |
| `any` | Skip most checks on a value. Mistakes can surface at runtime. |
| `void` | The caller has no use for a function's return value. |
| `never` <sup>TS 2.0</sup> | No value is possible. Use it as the return type of a function that always throws. |

**How do we handle input we haven't checked yet?** A successful
`JSON.parse()` can return many kinds of values. Assigning its result
to `unknown` makes us check which one we received.

```typescript
const input: unknown = JSON.parse('"tea"');

// input.toUpperCase(); // Error: input is unknown
if (typeof input === "string") {
  input.toUpperCase(); // "TEA"
}
```

This check is an example of [narrowing](./4-narrowing.md#type-guards).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [1. The type system](./1-type-system.md) · [Contents](./README.md#contents) · [3. Type composition](./3-type-composition.md) →
