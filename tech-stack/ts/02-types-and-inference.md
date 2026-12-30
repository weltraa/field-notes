<a id='top'></a>

## Types and inference

A type **annotation** states a type explicitly. With **inference**,
TypeScript works out a type from the code.

### Basic types

Use lowercase names for [JavaScript primitives](../js/02-data-types.md).

| Type | Values |
|---|---|
| `string`, `number`, `boolean` | Text, numbers, truth values |
| `bigint` <sup>TS 3.2</sup> | Integers such as `42n` |
| `symbol` <sup>TS 1.5</sup> | Symbols such as `Symbol("id")` |
| `null`, `undefined` | Two distinct forms of absence |
| `object` <sup>TS 2.2</sup> | Any non-primitive, including functions |

With `strictNullChecks` <sup>TS 2.0</sup>, `number` excludes both `null`
and `undefined`. Write `number | null` to allow a number or `null`.

The empty object type `{}` accepts any non-nullish value under these
settings, including `0` and `""`. Use `object` to exclude primitives
or an [object type](./05-object-types.md) to require specific members.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Inferring a type

An initializer can supply a type. An expected type can also flow into
an expression. This second direction is called **contextual typing**.

```ts
let count: number = 2;
let step = 3;
step = 4;
// step = "4"; // Error: step expects a number

const nums = [count, step];
nums.map(n => n.toFixed(1)); // ["2.0", "4.0"]
```

The initial value gives `step` the type `number`. The array has type
`number[]`, so the signature of [`map`](../js/10-arrays.md#operations)
supplies `number` as the type of `n`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Literal types and widening

A **literal type** describes one value. For example, `"left"`
<sup>TS 1.8</sup> is more specific than `string`. A writable location
often gets a wider type <sup>TS 2.1</sup> so it can hold other values.

```ts
const side = "left";       // "left"
let current = side;        // string
current = "right";

const panel = { side: "left" };
panel.side = "right";      // allowed
```

The [`const` binding](../js/05-variables.md#declaration-and-initialization)
keeps the same object. Its writable `side` property widens to `string`.

A **const assertion** <sup>TS 3.4</sup> preserves literal types and
gives object and array literals readonly properties and tuple positions.

```ts
const panel = { side: "left", size: [8, 5] } as const;
panel.side; // type "left"
panel.size; // type readonly [8, 5]
// panel.side = "left"; // Error: side is readonly
```

The assertion disappears during compilation. The runtime object
remains mutable.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Annotations, assertions and `satisfies`

| Syntax | Effect |
|---|---|
| `const x: T = value` | Check the initializer and declare `x` as `T`. |
| `value as T` <sup>TS 1.6</sup> | Treat the value as `T` if allowed. |
| `value satisfies T` <sup>TS 4.9</sup> | Check compatibility with `T`. |

An annotation exposes the declared type. The `satisfies` operator can
supply context while preserving more specific information about the
expression.

```ts
type Limit = { max: number | "auto" };

const a: Limit = { max: 10 };
const b = { max: 10 } satisfies Limit;

// a.max.toFixed(); // Error: max could be "auto"
b.max.toFixed();    // "10"
```

A **type assertion** changes the checker's view of a value. A
JavaScript conversion changes the value itself.

```ts
const input: unknown = "42";
const claimed = input as number;
const converted = Number(input);

typeof claimed;   // "string"
typeof converted; // "number"
```

`claimed.toFixed()` passes the type check and throws a `TypeError` at
runtime. For external data, start with [`unknown`](./03-special-types.md)
and check the value.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [01. Type system](./01-type-system.md) ·
[Contents](./README.md#contents) ·
[03. Special types](./03-special-types.md) →
