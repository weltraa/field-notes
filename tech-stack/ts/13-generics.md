<a id='top'></a>

## Generics

**Generics** <sup>TS 0.9</sup> express relationships between types.
For instance, the type of the first element depends on what the
array contains.

### Type parameters and inference

```ts
function first<T>(items: readonly T[]): T | undefined {
  return items[0];
}

const word = first(["a", "b"]);  // string | undefined
const num = first([5, 8]);       // number | undefined
const empty = first<number>([]); // number | undefined
```

- `T` is a **type parameter**. It names the same type in the input and
  return type. A descriptive name such as `Item` works too.
- [`readonly T[]`](./04-arrays-and-tuples.md#array-types) <sup>TS 3.4</sup> lets
  us read elements without mutating the array. An empty array has no
  first element, so the return type includes `undefined`.
- TypeScript infers `T` from the first two arrays. For the empty array,
  we supply `number` explicitly as a **type argument**.

The compiler [erases](./01-type-system.md#type-erasure) type parameters
and type arguments. All three calls use the same JavaScript function.
A type parameter alone gives us no runtime value to check with
`instanceof` or call with `new`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Relating inputs and outputs

An operation like [`map()`](../js/10-arrays.md#operations) can change
the element type. Two type parameters let the callback accept one
type and produce another.

```ts
function transform<Input, Output>(
  items: readonly Input[],
  fn: (item: Input) => Output
): Output[] {
  return items.map(fn);
}

const lengths = transform(["a", "abc"], s => s.length);
lengths; // [1, 3]
```

The array supplies `string` for `Input`. That gives `s` its type.
The callback returns a `number`, so TypeScript infers `number` for
`Output` and `number[]` for `lengths`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Constraints

A **constraint** limits the types a caller can supply. Read
`T extends { id: number }` as “every `T` must have a numeric `id`”.

```ts
function findById<T extends { id: number }>(
  rows: readonly T[],
  id: number
): T | undefined {
  return rows.find(row => row.id === id);
}

const rows = [{ id: 1, name: "Ada" }];
const match = findById(rows, 1);
match?.name; // "Ada"
// findById(["a"], 1); // Error: a string has no numeric id.
```

The constraint lets the body read `row.id`. Returning `T` preserves
the caller's other properties, including `name`. Returning `{ id: 0 }`
for a missing row would break that promise. A caller might require
more fields than the constraint lists.

One type parameter can also constrain another. In `K extends keyof T`,
`K` must be a [key of `T`](./14-type-operators.md#keys-and-indexed-access).

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Where to declare a type parameter

The position of `<T>` determines when we choose the type.

```ts
type Identity = <T>(value: T) => T;
type Transform<T> = (value: T) => T;

const identity: Identity = value => value;
const double: Transform<number> = n => n * 2;

identity(3);    // 3
identity("a");  // "a"
double(3);      // 6
// double("a"); // Error: double accepts a number.
```

`Identity` has a generic call signature. Each call chooses a fresh
`T`. The [type alias](./06-type-aliases.md#generic-aliases) `Transform<T>`
<sup>TS 1.6</sup> takes its type argument when we use the alias.
Every call to `double` therefore expects and returns a `number`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Default type arguments

A **default type argument** <sup>TS 2.3</sup> lets us omit a common
choice. Required type parameters must come before optional ones.

```ts
type Page<T = string> = {
  items: T[];
  total: number;
};

const names: Page = { items: ["Ada"], total: 1 };
const ids: Page<number> = { items: [5], total: 1 };
```

`Page` means `Page<string>`. The default selects an element type.
The caller still supplies the actual items and total.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Preserving literal types

A `const` type parameter <sup>TS 5.0</sup> asks TypeScript to preserve
literal types when inferring a type argument from an inline expression.

```ts
function labels<const T extends readonly string[]>(values: T): T {
  return values;
}

const pair = labels(["x", "y"]); // readonly ["x", "y"]
const axes = ["x", "y"];         // string[]
const saved = labels(axes);      // string[]
```

The `readonly` constraint admits the inferred tuple. A mutable
`string[]` constraint could force inference back to a wider type.
Once `axes` has widened to `string[]`, the call cannot recover the
literal types. Use `as const` <sup>TS 3.4</sup> when declaring the
array to keep them. Neither feature freezes the array at runtime.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Controlling inference with `NoInfer`

`NoInfer<T>` <sup>TS 5.4</sup> checks a value against `T` while
preventing that argument from contributing to the inference of `T`.

```ts
function choose<T extends string>(
  options: readonly T[],
  fallback: NoInfer<T>
): T {
  return options[0] ?? fallback;
}

choose(["x", "y"], "x"); // "x"
// choose(["x", "y"], "z"); // Error: "z" is outside the inferred union.
```

Here only `options` determines `T`, so the fallback must be `"x"` or
`"y"`. Without `NoInfer`, the fallback could widen the union to include
`"z"`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [12. Classes](./12-classes.md) ·
[Contents](./README.md#contents) ·
[14. Type operators](./14-type-operators.md) →
