<a id='top'></a>

## Object types

An *object type* describes the properties and methods we expect on
a value. We can write it inline, give it a [type alias](./06-type-aliases.md)
or declare an [interface](./07-interfaces.md).

### Structural typing

TypeScript checks whether a value has the required members with
compatible types. This is **structural typing**. The value can have
additional members.

```ts
function heading(item: { name: string }): string {
  return item.name.toUpperCase();
}

const node = { name: "root", id: 1 };
heading(node); // "ROOT"

// heading({ name: "root", id: 1 }); // Error: id is an excess property
```

Passing `node` works because it has a string property named `name`.
Inside `heading`, the parameter type exposes only `name`. The original
object still has both properties.

A fresh object literal passed directly to the function also gets an
**excess property check** <sup>TS 1.6</sup>. The same check applies
when assigning a literal to a variable with a declared object type.
It helps catch unexpected or misspelled keys.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Optional properties

A `?` after a property name allows the key to be absent. With
`strictNullChecks`, reading an optional property can give `undefined`.

| Declaration | Can we omit the key? | Type when read |
|---|---|---|
| `label: string` | No | `string` |
| `label?: string` | Yes | `string \| undefined` |
| `label: string \| undefined` | No | `string \| undefined` |

```ts
function title(item: { label?: string }): string {
  return item.label ?? "Untitled";
}

title({});              // "Untitled"
title({ label: "" });   // ""
```

JavaScript distinguishes [a missing key from explicit `undefined`][absence].
By default, `label?: string` also accepts `{ label: undefined }`.
With `exactOptionalPropertyTypes` <sup>TS 4.4</sup> enabled, a present
`label` must be a string. Write `label?: string | undefined` to allow
both omission and an explicit `undefined`. This option is separate
from `strict`.

[absence]: ../js/02-data-types.md#undefined-and-null

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Readonly properties

`readonly` <sup>TS 2.0</sup> prevents assignment to a property through
the annotated type. The restriction is **shallow**.

```ts
const state = { settings: { active: false } };
const view: { readonly settings: { active: boolean } } = state;

view.settings.active = true;
state.settings.active; // true

// view.settings = { active: false }; // Error: settings is read-only
```

The nested `active` property stays writable. To protect it too,
declare it as `readonly active: boolean`. Both variables refer to
the same object, so `state` can still replace `settings`. TypeScript
erases `readonly` when it emits JavaScript.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [04. Arrays and tuples](./04-arrays-and-tuples.md) ·
[Contents](./README.md#contents) ·
[06. Type aliases](./06-type-aliases.md) →
