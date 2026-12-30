<a id='top'></a>

## Unions and intersections

A **union** describes alternatives. An **intersection** combines
requirements. Both operate on types and disappear from the emitted
JavaScript.

### Unions

`A | B` <sup>TS 1.4</sup> accepts a value that fits `A`, `B` or both.
A union of literal types can limit a choice to specific values.

```ts
type Axis = "x" | "y";

const horizontal: Axis = "x";
// const depth: Axis = "z"; // Error: "z" is outside the union
```

For a union of object types, we can read any property present in
every alternative. A property unique to one alternative requires
[narrowing](./09-narrowing.md#checking-object-properties) first.

```ts
type FileInfo = { name: string; bytes: number };
type FolderInfo = { name: string; children: number };

function describe(item: FileInfo | FolderInfo): string {
  const name = item.name;
  // item.bytes; // Error: FolderInfo has no bytes property
  if ("bytes" in item) return `${name} (${item.bytes} bytes)`;
  return `${name} (${item.children} entries)`;
}

describe({ name: "notes", bytes: 120 }); // "notes (120 bytes)"
```

If a shared property has different types in the alternatives, reading
it produces a union of those types.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Intersections

`A & B` <sup>TS 1.6</sup> requires a value that satisfies both types.
We can use the members of either type on the same object.

```ts
type Named = { name: string };
type Sized = { bytes: number };
type FileInfo = Named & Sized;

const file: FileInfo = { name: "notes", bytes: 120 };
// const empty: FileInfo = { bytes: 0 }; // Error: name is missing
```

The intersection adds requirements to the type. The program still
has to supply the actual properties.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Conflicting properties

If both sides require the same property, its value must satisfy
both types. No value can be both a number and a string, so the
property type becomes [`never`](./03-special-types.md#never).

```ts
type Conflict = { id: number } & { id: string };
// const entry: Conflict = { id: 7 }; // Error: id must have type never

const original = { id: 7 };
const copy = { ...original, id: "A" };
copy.id; // "A"
```

[JavaScript object spread][spread] creates a new object at runtime.
The later `id` replaces the earlier value. An intersection gives
neither side priority.

When a [discriminant](./09-narrowing.md#discriminated-unions) has
incompatible types such as `kind: "file"` and `kind: "folder"`,
TypeScript can reduce the **entire intersection** to `never`
<sup>TS 3.9</sup>.

[spread]: ../js/09-objects-and-prototypes.md#working-with-objects

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [07. Interfaces](./07-interfaces.md) ·
[Contents](./README.md#contents) ·
[09. Narrowing](./09-narrowing.md) →
