<a id='top'></a>

## Type operators

Type operators derive a type from a value or another type. Changes to
the original declaration flow through to the derived types.

### Types from values

In a type position, `typeof` <sup>TS 0.9.1</sup> asks the compiler for
the type of a variable or property.

```ts
const point = { x: 3, y: 4, label: "A" };

type Point = typeof point;
type Label = typeof point.label; // string

typeof point; // "object"
```

`Point` includes the names and types of all three properties. The
mutable property `label` widens to `string`. At runtime,
[JavaScript's `typeof`](../js/06-expressions-and-operators.md#other-operators)
returns a string describing the value.

For a function `f`, `typeof f` gives its function type. Use
[`ReturnType<typeof f>`](./17-utility-types.md#functions-and-constructors)
to get its return type without calling it.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Keys and indexed access

`keyof T` <sup>TS 2.1</sup> gives the keys of `T`. An **indexed access
type** `T[K]` <sup>TS 2.1</sup> gives the type we read at key `K`.
Indexing with a union of keys gives a union of their value types.

```ts
type Row = { id: number; name: string; active?: boolean };

type Key = keyof Row;            // "id" | "name" | "active"
type Name = Row["name"];         // string
type Field = Row["id" | "name"]; // number | string
type Active = Row["active"];     // boolean | undefined
type Value = Row[keyof Row];     // number | string | boolean | undefined
```

- For a [union](./08-unions-and-intersections.md), `keyof` gives the
  keys available on every member.
- Keys can include numbers and symbols <sup>TS 2.9</sup>. A string
  index signature such as `{ [key: string]: number }` gives
  `string | number` because `obj[0]` and `obj["0"]` access the same property.
- [`Object.keys()`](../js/09-objects-and-prototypes.md#working-with-objects)
  lists an object's own enumerable string keys at runtime.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Array and tuple elements

Index an array type with `number` to get its element type. A tuple
also accepts a specific index to select one position.

```ts
const axes = ["x", "y", "z"] as const;
type Axes = typeof axes;    // readonly ["x", "y", "z"]
type Axis = Axes[number];   // "x" | "y" | "z"
type First = Axes[0];       // "x"
```

`as const` <sup>TS 3.4</sup> preserves the literal types and positions.
Without it, the array above would have type `string[]` and indexing
with `number` would give `string`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Checking a property name

The [constraint](./13-generics.md#constraints) `K extends keyof T` ties
the key to the object. Returning `T[K]` preserves the type of the
selected property.

```ts
function get<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const file = { name: "notes.txt", size: 120 };
const name = get(file, "name"); // string
const size = get(file, "size"); // number
// get(file, "path"); // Error: "path" is not a key of file.
```

`obj[key]` reads a value at runtime. In `T[K]`, both `T` and `K` are types.
To use a value as a type index, query its type first. For example,
with `const key = "name";`, write `(typeof file)[typeof key]`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [13. Generics](./13-generics.md) ·
[Contents](./README.md#contents) ·
[15. Mapped and template literal types][next] →

[next]: ./15-mapped-and-template-literal-types.md
