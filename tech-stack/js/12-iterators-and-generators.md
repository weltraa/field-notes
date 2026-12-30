<a id='top'></a>

## Iterators and generators

An *iterable* supplies a sequence of values. An *iterator* tracks
the current position in that sequence.

### Iteration

`for...of` and array spread <sup>ES6</sup> call an iterable's
[`Symbol.iterator`](./02-data-types.md#well-known-symbols) method to get an
iterator. Arrays, strings, [maps and sets](./11-maps-and-sets.md)
implement this method.

Each call to `next()` returns an object. While `done` is false, `value`
holds the next item. A true `done` signals the end of the sequence.

```js
const letters = ["a", "b"];
const iterator = letters[Symbol.iterator]();

iterator.next(); // { value: "a", done: false }
iterator.next(); // { value: "b", done: false }
iterator.next(); // { value: undefined, done: true }
[...letters];    // ["a", "b"]
```

An array supplies a fresh iterator each time. Consuming one iterator
leaves the array available for another pass.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Generator functions

Calling a **generator function** (`function*`) <sup>ES6</sup> returns a
generator. The body starts on the first `next()`. Each `yield` supplies
a value and pauses execution until the next request.

```js
function* countdown(n) {
  while (n > 0) {
    yield n--;
  }
}

const timer = countdown(3);
timer.next();      // { value: 3, done: false }
[...timer];        // [2, 1]
[...timer];        // []
[...countdown(3)]; // [3, 2, 1]
```

A generator is both an iterator and an iterable. Its `[Symbol.iterator]()`
returns the generator itself. Spreading `timer` consumes the values
remaining after the first `next()`. Call `countdown(3)` again for a
fresh sequence.

An explicit `return` ends the generator. Its final value appears in the
`next()` result with `done: true`. Loops and spread collect only the
values produced by `yield`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [11. Maps and sets](./11-maps-and-sets.md) ·
[Contents](./README.md#contents) ·
[13. Classes](./13-classes.md) →
