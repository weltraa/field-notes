<a id='top'></a>

## Type system

TypeScript checks JavaScript before it runs. A **type** describes which
values are allowed in a given position and which operations are safe
on those values.

### Assignability

A value is **assignable** to a type when the checker accepts it in a
position that requires that type. This applies to assignments, arguments
and return values.

```ts
interface Point {
  x: number;
  y: number;
}

export function sum(p: Point): number {
  return p.x + p.y;
}

const position = { x: 2, y: 3, z: 4 };
sum(position); // 5
// sum({ x: 2 }); // Error: missing y
```

The parameter requires a `Point`. The return annotation requires a
`number`. The variable `position` has both required properties with
compatible types, so the extra `z` is fine.

This is **structural typing**. Compatibility depends on the members
a value provides. A fresh object literal can also trigger an
[excess property check](./05-object-types.md#structural-typing).

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Types and values

In `p: Point`, `p` names a value and `Point` names a type. Some
declarations introduce a name in both roles.

| Declaration | In a type position | In a value position |
|---|---|---|
| `interface Point` | The object shape | Unavailable |
| `type ID = number` | An alias for `number` | Unavailable |
| `const n = 3` | Use `typeof n` | The number `3` |
| `class Box` | An instance of `Box` | The constructor |
| `enum State` | The enum type | The enum object |

Use [`typeof` in a type](./14-type-operators.md#types-from-values) to
refer to the type of an existing value.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Type erasure

The compiler removes type annotations, interfaces and type aliases
when it emits JavaScript. This is **type erasure**. The emitted
function from the first example has no check for `Point`.

```js
export function sum(p) {
    return p.x + p.y;
}
```

The [`instanceof` operator][instanceof] needs a runtime value on its
right. An interface cannot serve as that value. Use
[type guards](./09-narrowing.md#type-guards) to check input at runtime.

Some features generate code. An ordinary [enum](./10-enums.md) creates
an object, and [parameter properties](./12-classes.md#parameter-properties)
initialize instance fields.

[instanceof]: ../js/06-expressions-and-operators.md#other-operators

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

[Contents](./README.md#contents) ·
[02. Types and inference](./02-types-and-inference.md) →
