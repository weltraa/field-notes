<a id='top'></a>

## Arrays

An *array* is an object that stores values at **zero-based indices**.
`Array.isArray(value)` tests whether a value is an array. The literal
`[]` creates an empty array.

### Indices and length

Use brackets to read or write a position. The last index of a nonempty
array is `length - 1`. Reading a missing position gives `undefined`.

```js
const nums = [8, 5, 9];
nums[0];               // 8
nums[nums.length - 1]; // 9
nums[1] = 7;
nums;                  // [8, 7, 9]
nums[3];               // undefined
```

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Traversal

Use a `for` loop to control the index. A `for...of` loop <sup>ES6</sup>
reads values in order. Combine `entries()` with destructuring to get
both the index and the value.

```js
const letters = ["a", "b"];
const pairs = [];

for (const [index, letter] of letters.entries()) {
  pairs.push([index, letter]);
}
pairs; // [[0, "a"], [1, "b"]]
```

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Operations

Each row starts with `const a = [2, 4, 6]`.

| Expression | Return value | Array after the call |
|---|---|---|
| `a.push(8)` | `4` | `[2, 4, 6, 8]` |
| `a.pop()` | `6` | `[2, 4]` |
| `a.unshift(0)` | `4` | `[0, 2, 4, 6]` |
| `a.shift()` | `2` | `[4, 6]` |
| `a.splice(1, 1, 5)` | `[4]` | `[2, 5, 6]` |
| `a.slice(1, 2)` | `[4]` | `[2, 4, 6]` |

- `push()` and `unshift()` return the new length. On an empty array,
  `pop()` and `shift()` return `undefined`.
- `splice(start, count, ...items)` replaces up to `count` elements
  with the supplied items and returns the removed elements.
- `slice(start, end)` copies the range up to, but excluding, `end`.

These searches and transformations leave `a` unchanged. A
[callback](./08-functions.md#callbacks) can test or transform each value.

| Operation | Expression | Result |
|---|---|---|
| Membership | `a.includes(4)` <sup>ES2016</sup> | `true` |
| Position | `a.indexOf(4)` | `1` |
| First match | `a.find(n => n > 2)` <sup>ES6</sup> | `4` |
| First matching index | `a.findIndex(n => n > 2)` <sup>ES6</sup> | `1` |
| Any match | `a.some(n => n > 2)` | `true` |
| All match | `a.every(n => n > 2)` | `false` |
| Keep matches | `a.filter(n => n > 2)` | `[4, 6]` |
| Transform | `a.map(n => n * 2)` | `[4, 8, 12]` |
| Accumulate | `a.reduce((sum, n) => sum + n, 0)` | `12` |
| Combine arrays | `a.concat([8, 10])` | `[2, 4, 6, 8, 10]` |
| Join as text | `a.join("-")` | `"2-4-6"` |

- On failure, `find()` returns `undefined`. Both `indexOf()` and
  `findIndex()` return `-1`.
- `reduce()` starts with the supplied accumulator. Without an initial
  value, reducing an empty array throws a `TypeError`.
- `forEach()` runs a callback for each present element and returns
  `undefined`. Use `map()` to collect the callback results in a new array.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Sorting and copying

`sort()` rearranges the original array. By default, it compares numbers
as strings, so `10` comes before `2`. Use a numeric comparator for
ascending order and spread <sup>ES6</sup> to sort a copy.

```js
const values = [2, 10, 3];
[...values].sort();                // [10, 2, 3]
[...values].sort((a, b) => a - b); // [2, 3, 10]
values;                            // [2, 10, 3]
```

Both spread and `slice()` make **shallow copies**. If an element is an
object, both arrays still refer to that object.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Sparse arrays

A **hole** is a missing position within the array's length. Deleting
an element leaves a hole. Reducing `length` removes all elements at
and beyond the new length.

```js
const slots = [undefined, "b"];
0 in slots;      // true
delete slots[0];
0 in slots;      // false
slots.length;    // 2
0 in [...slots]; // true
```

`map()` skips holes. The [array iterator](./12-iterators-and-generators.md)
reads every position, so spreading this array creates an explicit
`undefined` at index `0`.

`new Array(3)` creates three holes. To initialize every position, use
`Array.from({ length: 3 }, (_, i) => i + 1)` <sup>ES6</sup> for `[1, 2, 3]`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [09. Objects and prototypes](./09-objects-and-prototypes.md) ·
[Contents](./README.md#contents) ·
[11. Maps and sets](./11-maps-and-sets.md) →
