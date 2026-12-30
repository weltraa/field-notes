<a id='top'></a>

## Mapped and template literal types

### Mapped types

A **mapped type** <sup>TS 2.1</sup> builds an object type from a set
of keys. In `[K in keyof T]`, `K` takes each key in turn. The
[indexed access](./14-type-operators.md#keys-and-indexed-access) `T[K]`
gives the original property type.

```ts
type Changes<T> = {
  [K in keyof T]?: T[K];
};

type Point = { x: number; y: number };
const move: Changes<Point> = { x: 3 };
// const bad: Changes<Point> = { x: "3" }; // Error: x must be a number.
```

The `?` makes every property optional. The built-in
[`Partial<T>`](./17-utility-types.md#object-properties) does the same.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Property modifiers

Mapping directly over `keyof T` preserves the original `readonly` and
optional modifiers by default. Use `+` to add a modifier or `-` to
remove one <sup>TS 2.8</sup>. A modifier without a sign adds it.

| Modifier | Effect |
|---|---|
| `readonly` or `+readonly` | Prevent assignment through this type. |
| `-readonly` | Allow assignment. |
| `?` or `+?` | Allow omission of the property. |
| `-?` | Require the property. |

```ts
type Editable<T> = {
  -readonly [K in keyof T]-?: T[K];
};

type Draft = { readonly title?: string };
const doc: Editable<Draft> = { title: "Notes" };
doc.title = "Index";
```

The `readonly` modifier goes before the key. The optional modifier
goes after it. Both affect type checking only.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Template literal types

A **template literal type** <sup>TS 4.1</sup> builds a string type by
interpolating other types. When several positions contain unions, the
result includes every combination.

```ts
type Axis = "x" | "y";
type Edge = "min" | "max";
type Bound = `${Axis}-${Edge}`; // "x-min" | "x-max" | "y-min" | "y-max"

type DataKey = `data-${string}`;
const key: DataKey = "data-id";
// const bad: DataKey = "id"; // Error: missing the "data-" prefix.
```

Interpolating `string` describes an open set of names. A JavaScript
[template literal](../js/04-strings-and-regular-expressions.md#string-literals)
in a value position builds an actual string.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Key remapping

Use `as` <sup>TS 4.1</sup> inside a mapped type to change the output
key. A key that maps to `never` disappears from the result.

```ts
type Handlers<T> = {
  [K in keyof T as K extends string ? `${K}Changed` : never]:
    (value: T[K]) => void;
};

type Events = Handlers<{ size: number; name: string; 0: boolean }>;
type Keys = keyof Events;            // "sizeChanged" | "nameChanged"
type OnSize = Events["sizeChanged"]; // (value: number) => void
```

The [conditional type](./16-conditional-types.md#testing-assignability)
keeps string keys and drops the numeric key `0`. When `K` is `"size"`,
the new name is `"sizeChanged"` and the parameter type comes from the
original property. We still need to implement the callbacks.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [14. Type operators](./14-type-operators.md) ·
[Contents](./README.md#contents) ·
[16. Conditional types](./16-conditional-types.md) →
