<a id='top'></a>

## Maps and sets

`Map` and `Set` <sup>ES6</sup> keep entries in insertion order. A map
associates each key with a value. A set keeps distinct values.

| Operation | Map | Set |
|---|---|---|
| Add or update | `map.set(key, value)` | `set.add(value)` |
| Test membership | `map.has(key)` | `set.has(value)` |
| Remove one entry | `map.delete(key)` | `set.delete(value)` |
| Remove all entries | `map.clear()` | `set.clear()` |
| Count entries | `map.size` | `set.size` |

### Maps

Create an empty map with `new Map()` or pass an iterable of
`[key, value]` pairs. `get(key)` returns the stored value or `undefined`
for a missing key. Use `has(key)` to distinguish a missing key from
one whose value is `undefined`.

```js
const counts = new Map();
for (const letter of "aba") {
  counts.set(letter, (counts.get(letter) ?? 0) + 1);
}

counts.get("a"); // 2
counts.has("c"); // false
[...counts];     // [["a", 2], ["b", 1]]
```

Here `??` <sup>ES2020</sup> supplies an initial count of zero. Updating
an existing key keeps its position. Iterating a map yields `[key, value]`
pairs. Use `keys()` or `values()` for just one part of each pair.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Sets

The constructor accepts an [iterable](./12-iterators-and-generators.md).
Adding a duplicate leaves the set unchanged. Iteration yields each
value once.

```js
const unique = new Set([3, 1, 3]);
unique.add(1);
unique.size;      // 2
[...unique];      // [3, 1]
unique.delete(3); // true
unique.has(3);    // false
```

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Key and value equality

Any value can be a map key or a set member. Both use **SameValueZero**
for comparison. It works like `===` except that `NaN` matches itself.
`0` and `-0` also match. Objects match by identity.

```js
const key = {};
new Set([key, key]).size; // 1
new Set([{}, {}]).size;   // 2
new Set([NaN, NaN]).size; // 1
```

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Weak collections

`WeakMap` and `WeakSet` <sup>ES6</sup> let us associate data with an
object or track its membership without keeping it alive solely through
the collection. Once the object becomes unreachable elsewhere, the
garbage collector can reclaim it.

Keys and members must be objects or, since ES2023, nonregistered
[symbols](./02-data-types.md#symbols). A symbol created with
`Symbol.for()` cannot serve as a weak key or member.

Look up a known key or member with `has()`. Weak collections expose
no `size`, iteration or `clear()` method.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [10. Arrays](./10-arrays.md) ·
[Contents](./README.md#contents) ·
[12. Iterators and generators](./12-iterators-and-generators.md) →
