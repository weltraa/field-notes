<a id="readme-top"></a>

## Collections

| What do we need? | Collection | Size |
|---|---|---|
| A sequence we can read by position | [`Array`](#arrays) | `length` |
| A value for each key | [`Map`](#maps-and-sets) <sup>ES6</sup> | `size` |
| A set of distinct values | [`Set`](#maps-and-sets) <sup>ES6</sup> | `size` |

### Arrays

An *array* is an object whose elements have **zero-based indices**.
We write an array literal with brackets. An empty array is `[]`.

```javascript
const scores = [8, 5, 9];

scores[0];                 // 8
scores[scores.length - 1]; // 9
scores[1] = 7;
scores.push(10);
scores.length;             // 4
scores[4];                 // undefined
Array.isArray(scores);     // true
```

The expression inside the brackets selects the element. In a nonempty
array, the last position is always `length - 1`.

#### Traversal

A [`for` loop](./5-control-flow.md#for-keyword) gives us control over
the indices. A `for...of` loop <sup>ES6</sup> gives us each value. Combine
`entries()` with destructuring <sup>ES6</sup> to read both the index and the value.

```javascript
const names = ["Ada", "Lin"];

for (let i = names.length - 1; i >= 0; i--) {
  console.log(names[i]); // "Lin", "Ada"
}

for (const [index, name] of names.entries()) {
  console.log(index, name); // 0 "Ada", 1 "Lin"
}
```

#### Operations

**Which methods change the array?** Each row starts with
`const a = [2, 4, 6]`.

| Expression | Result | Array after the call |
|---|---|---|
| `a.push(8)` | `4` | `[2, 4, 6, 8]` |
| `a.pop()` | `6` | `[2, 4]` |
| `a.unshift(0)` | `4` | `[0, 2, 4, 6]` |
| `a.shift()` | `2` | `[4, 6]` |
| `a.splice(1, 1, 5)` | `[4]` | `[2, 5, 6]` |
| `a.slice(1, 2)` | `[4]` | `[2, 4, 6]` |

- `splice(start, count, ...items)` removes up to `count` elements,
  inserts the new items there and returns the removed elements.
- `slice(start, end)` copies the range up to, but excluding, `end`.

**How do we find or transform values?** These expressions leave
`a` unchanged. The arrow function `n => n > 2` <sup>ES6</sup> is a
[callback](./6-functions.md#callbacks) that tests one element at a time.

| Operation | Expression | Result |
|---|---|---|
| Test membership | `a.includes(4)` <sup>ES2016</sup> | `true` |
| Find a position | `a.indexOf(4)` | `1` |
| Find the first match | `a.find(n => n > 2)` <sup>ES6</sup> | `4` |
| Find its position | `a.findIndex(n => n > 2)` <sup>ES6</sup> | `1` |
| Test at least one element | `a.some(n => n > 2)` | `true` |
| Test every element | `a.every(n => n > 2)` | `false` |
| Keep all matches | `a.filter(n => n > 2)` | `[4, 6]` |
| Transform each element | `a.map(n => n * 2)` | `[4, 8, 12]` |
| Sum from an initial value of `0` | `a.reduce((sum, n) => sum + n, 0)` | `12` |
| Join as text | `a.join("-")` | `"2-4-6"` |

When a search fails, `find()` returns `undefined`. Both `indexOf()`
and `findIndex()` return `-1`.

Use `forEach()` to perform an action for each element. For example,
`a.forEach(n => console.log(n))` prints each number and returns
`undefined`.

#### Pitfalls

**Why does `10` come before `2`?** By default, `sort()` compares
elements as strings. It rearranges the original array. Array spread
(`[...prices]`) <sup>ES6</sup> lets us sort a copy with a numeric comparison function.

```javascript
const prices = [2, 10, 3];

[...prices].sort();                // [10, 2, 3]
[...prices].sort((a, b) => a - b); // [2, 3, 10]
prices;                            // [2, 10, 3]
```

The copy is **shallow**. If an element is an object, both arrays
still refer to that same object.

**Does `length` count the elements present?** An array can have empty
positions, called *holes*. Assigning `undefined` creates an element.
Deleting an element leaves a hole. Reducing `length` removes elements
at and beyond the new length.

```javascript
const slots = [undefined, "B"];

0 in slots;   // true
delete slots[0];
0 in slots;   // false
slots.length; // 2
slots.length = 1;
slots[1];     // undefined
```

**Why does `new Array(3).map(...)` skip every position?** The array
starts with three holes. To fill each position as we create the array,
use `Array.from({ length: 3 }, (_, i) => i + 1)` <sup>ES6</sup> to get `[1, 2, 3]`.

<details>
<summary><strong>Under the hood</strong> · Why can copying an array make a missing element appear?</summary>

`map()` checks whether each index exists before calling the callback.
The array iterator reads every position. Here, reading the hole
gives us `undefined`. Spread stores each value it receives.

```javascript
const seats = [, "Ada"];
const copy = [...seats];

0 in seats; // false
0 in copy;  // true
copy[0];    // undefined
```

Now `copy.map(...)` visits both positions. `seats.map(...)` visits
only the second.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Maps and sets

A **map** associates each key with one value. A **set** keeps one
copy of each distinct value. Both `Map` and `Set` <sup>ES6</sup> iterate in
insertion order.

```javascript
const orders = ["tea", "coffee", "tea"];
const drinks = new Set(orders);

drinks.add("tea");
drinks.size;        // 2
drinks.has("tea");  // true
[...drinks];        // ["tea", "coffee"]

const counts = new Map();
for (const drink of orders) {
  counts.set(drink, (counts.get(drink) ?? 0) + 1);
}

counts.get("tea");  // 2
counts.has("milk"); // false
[...counts];        // [["tea", 2], ["coffee", 1]]
```

The `??` operator <sup>ES2020</sup> supplies the initial count of `0` when
`counts.get(drink)` returns `undefined`.

- `get()` returns `undefined` for a missing key. Use `has()` if
  `undefined` could itself be a stored value.
- Use `delete()` to remove one entry and `clear()` to remove them all.
- Any value can be a map key or a set member. Objects match by
  identity. Two `NaN` values match, as do `+0` and `-0`.

Use a **`WeakMap`** or **`WeakSet`** <sup>ES6</sup> to track objects without keeping
them alive solely because they appear as keys or members. Neither
collection exposes its size or lets us list its entries.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Iterators and generators

An *iterable* supplies an **iterator** through
[`Symbol.iterator`](./2-data-types.md#the-symbol-type) <sup>ES6</sup>. Each call to
`next()` asks the iterator for a value. A `done` flag tells us when
the iteration is over.

A **generator function** (`function*`) <sup>ES6</sup> lets us produce values on
demand. Calling it returns a generator, which is both an iterator
and an iterable. Each `yield` <sup>ES6</sup> supplies one value and pauses the function.

```javascript
function* countdown(n) {
  while (n > 0) yield n--;
}

const timer = countdown(2);
timer.next();      // { value: 2, done: false }
timer.next();      // { value: 1, done: false }
timer.next();      // { value: undefined, done: true }
[...timer];        // []
[...countdown(3)]; // [3, 2, 1]
```

Once we exhaust a generator, we call the function again to start a
new sequence.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [6. Functions](./6-functions.md) · [Contents](./README.md#contents) · [8. Classes](./8-classes.md) →
