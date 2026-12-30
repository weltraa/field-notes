<a id='top'></a>

## Type aliases

A *type alias* <sup>TS 1.4</sup> gives a type another name. The
compiler uses that name during type checking and erases the
declaration from the emitted JavaScript.

### Naming a type

Write `type`, a name, `=` and a type expression. An alias can name
a primitive, an object, a tuple, a function or a combination of types.

```ts
type Seconds = number;
type Milliseconds = number;

const delay: Milliseconds = 250;
const duration: Seconds = delay;
duration; // 250
```

Both names stand for `number`. TypeScript accepts the assignment
because aliases preserve the original type's identity. The names
document the units. To convert milliseconds to seconds, divide
by `1000`.

| Use | Declaration |
|---|---|
| Fixed choices | `type Axis = "x" \| "y";` |
| Coordinates | `type Point = [number, number];` |
| Named properties | `type Size = { width: number; height: number };` |
| Callback | `type Test = (value: number) => boolean;` |

A second type alias with the same name in the same scope is an
error. [Interfaces](./07-interfaces.md#declaration-merging) can
combine declarations.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Generic aliases

A **generic alias** <sup>TS 1.6</sup> takes one or more
[type parameters](./13-generics.md). Use the same parameter wherever
the same type should appear.

```ts
type Pair<T> = [T, T];

const bounds: Pair<number> = [0, 10];
const axes: Pair<string> = ["x", "y"];

// const mixed: Pair<number> = [0, "x"]; // Error: expected a number
```

Substituting `number` for `T` gives `[number, number]`. Each use of
`Pair` supplies its own type argument.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Recursive aliases

A **recursive alias** refers to itself inside its definition.
Recursion through arrays and tuples <sup>TS 3.7</sup> lets us
describe nested sequences.

```ts
type Nested = number | Nested[];

function sum(value: Nested): number {
  if (typeof value === "number") return value;
  return value.reduce<number>((total, item) => total + sum(item), 0);
}

sum([1, [2, 3], []]); // 6
```

Each entry can be a number or another array of entries. A number
ends the recursion. The checker rejects a direct cycle such as
`type Loop = Loop;` because it never resolves to a type.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [05. Object types](./05-object-types.md) ·
[Contents](./README.md#contents) ·
[07. Interfaces](./07-interfaces.md) →
