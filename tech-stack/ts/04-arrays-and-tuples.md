<a id='top'></a>

## Arrays and tuples

Both use [JavaScript arrays](../js/10-arrays.md) at runtime. An array
type describes the element type across all indices. A **tuple** gives
each position its own type.

### Array types

`T[]` and `Array<T>` are equivalent. Parentheses matter when the
element type contains a union.

| Type | What it describes |
|---|---|
| `number[]` | An array of numbers |
| `(string \| number)[]` | An array that can mix strings and numbers |
| `string \| number[]` | A string or an array of numbers |
| `readonly number[]` | An array of numbers with read-only access |

Ordinary indexing assumes that the element exists. With
`noUncheckedIndexedAccess` <sup>TS 4.1</sup>, an unchecked read also
allows `undefined`. This option is separate from [`strict`][strict].

```ts
const nums: number[] = [3, 5];
const last = nums[10];      // undefined at runtime
const value = nums[10] ?? 0; // 0
```

[strict]: ./20-compiler.md#strict-checking

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Tuple positions

A tuple <sup>TS 1.3</sup> describes a sequence whose position matters.
A known index selects its own type. A numeric index that could refer
to any position gives a union of the element types.

```ts
const entry: [string, number] = ["x", 3];

entry[0].toUpperCase(); // "X"
entry[1].toFixed(1);    // "3.0"
// entry[2]; // Error: no element at index 2

function read(pair: [string, number], index: 0 | 1) {
  return pair[index]; // string | number
}
```

Without the annotation, `["x", 3]` normally infers `(string | number)[]`.
With [`as const`](./02-types-and-inference.md#literal-types-and-widening)
it infers `readonly ["x", 3]`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Optional, rest and labeled elements

A trailing `?` marks an optional element. A rest element `...T[]`
accepts any number of values of type `T` <sup>TS 3.0</sup>.

| Tuple | Valid lengths |
|---|---|
| `[string, number]` | `2` |
| `[string, number?]` | `1` or `2` |
| `[string, ...number[]]` | Any length from `1` onward |

Labels <sup>TS 4.0</sup> document positions. They do not create
properties. A tuple can also describe a function's argument list.

```ts
type Range = [start: number, end: number, step?: number];

function steps(...[start, end, step = 1]: Range) {
  return (end - start) / step;
}

steps(2, 8);    // 6
steps(2, 8, 2); // 3
```

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Readonly tuples

For a fixed pair, `length` has the literal type `2` <sup>TS 2.7</sup>.
A mutable tuple still exposes array methods such as `push`, so its
runtime length can change.

```ts
const pair: [string, number] = ["x", 3];
const view: readonly [string, number] = pair;

pair.push(4);
view.length; // type 2, runtime value 3
// view.push(5); // Error: push is unavailable on a readonly tuple
```

`readonly` <sup>TS 3.4</sup> prevents writes through `view`. The two
variables still refer to the same array. Use a readonly parameter
when a function only needs to read its input.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [03. Special types](./03-special-types.md) ·
[Contents](./README.md#contents) ·
[05. Object types](./05-object-types.md) →
