<a id='top'></a>

## Utility types

TypeScript includes [utility types][utilities] for common transformations.
They operate during type checking and require no imports.

[utilities]: https://www.typescriptlang.org/docs/handbook/utility-types.html

### Object properties

| Utility | Effect |
|---|---|
| `Partial<T>` <sup>TS 2.1</sup> | Make all properties optional. |
| `Required<T>` <sup>TS 2.8</sup> | Make all properties required. |
| `Readonly<T>` <sup>TS 2.1</sup> | Prevent reassignment through this type. |
| `Pick<T, K>` <sup>TS 2.1</sup> | Keep the properties named by `K`. |
| `Omit<T, K>` <sup>TS 3.5</sup> | Leave out properties named by `K`. |
| `Record<K, V>` <sup>TS 2.1</sup> | Give each key in `K` a value of type `V`. |

These transformations are **shallow**. A `Readonly<T>` view can still
refer to mutable nested objects. With a finite key union,
`Record<"x" | "y", number>` requires both properties.

```ts
const file = { name: "notes.txt", size: 120, draft: true };
type FileInfo = typeof file;
type Summary = Omit<FileInfo, "draft">;

const view: Summary = file;
// view.draft; // Error: Summary has no draft property.
"draft" in view; // true

const { draft, ...copy } = file;
"draft" in copy; // false
```

`Omit` changes which properties the type exposes. The original object
still contains `draft`. To create a copy without it, use
[destructuring](../js/05-variables.md#destructuring) with object rest.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Union members

`Exclude<T, U>` and `Extract<T, U>` <sup>TS 2.8</sup> test each member
of `T` for assignability to `U`. `Exclude` drops matches and `Extract`
keeps them. `NonNullable<T>` <sup>TS 2.8</sup> removes `null` and
`undefined`.

```ts
type Value = string | number | null | undefined;

type Text = Extract<Value, string>;     // string
type Rest = Exclude<Value, string>;     // number | null | undefined
type Present = NonNullable<Value>;      // string | number
```

Filtering operates on [whole union members][distribution].
`Exclude<string, "x">` still gives `string` because `string` as a
whole is too broad to assign to `"x"`.

[distribution]: ./16-conditional-types.md#distribution-over-unions

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Functions and constructors

Use [`typeof`](./14-type-operators.md#types-from-values) to supply the
type of a function or constructor to a utility.

| Utility | Result |
|---|---|
| `Parameters<F>` <sup>TS 3.1</sup> | Tuple of function parameters. |
| `ReturnType<F>` <sup>TS 2.8</sup> | Function return type. |
| `ConstructorParameters<C>` <sup>TS 3.1</sup> | Constructor parameter tuple. |
| `InstanceType<C>` <sup>TS 2.8</sup> | Type of the constructed instance. |

```ts
function scale(n: number, factor = 2) {
  return n * factor;
}

type Args = Parameters<typeof scale>;   // [n: number, factor?: number]
type Result = ReturnType<typeof scale>; // number
```

The default makes the second argument optional. For an overloaded
function, `Parameters` and `ReturnType` use the last overload signature.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Promises

`Awaited<T>` <sup>TS 4.5</sup> models the result of
[`await`](../js/15-asynchronous-code.md#async-and-await). It recursively unwraps
promises and compatible thenables, leaving ordinary values unchanged.

```ts
async function load() {
  return { id: 1 };
}

type Pending = ReturnType<typeof load>; // Promise<{ id: number }>
type Data = Awaited<Pending>;           // { id: number }
type Mixed = Awaited<Promise<number> | string>; // number | string
```

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [16. Conditional types](./16-conditional-types.md) ·
[Contents](./README.md#contents) ·
[18. Modules](./18-modules.md) →
