<a id='top'></a>

## Functions

A *function* is a value we can call. `area` refers to a function.
`area(3, 4)` calls it and produces a result.

### Declarations and calls

```js
area(3, 4); // 12

function area(width, height) {
  return width * height;
}
```

`width` and `height` are **parameters**. The call supplies `3` and `4`
as **arguments**. In an ordinary function, `return` sends a value back
to the caller. A bare `return;` or reaching the end yields `undefined`.

Function declarations are **hoisted**. JavaScript initializes the
function before running the statements in its scope, so a call can
appear before the declaration.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Function expressions and arrows

A **function expression** creates a function when evaluated. A `const`
binding becomes available once its initializer runs.

```js
const double = function (n) { return n * 2; };
const triple = n => n * 3;
const point = (x, y) => ({ x, y });

double(4);   // 8
triple(4);   // 12
point(3, 4); // { x: 3, y: 4 }
```

An **arrow function** <sup>ES6</sup> with an expression body returns
its value directly. A block body needs an explicit `return` to produce
a value. Parentheses around `{ x, y }` make it an object literal.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Default, rest and spread

A missing argument gives the parameter `undefined`. Default parameters,
rest and spread <sup>ES6</sup> let us handle variable input.

| Form | Meaning |
|---|---|
| `x = 1` | Use the default when the argument is missing or `undefined`. |
| `...rest` | Collect remaining arguments in an array. Must come last. |
| `f(...values)` | Pass each value of an iterable as a separate argument. |

```js
function group(first = 0, ...rest) {
  return [first, rest];
}

group();             // [0, []]
group(null, 2);      // [null, [2]]
group(...[1, 2, 3]); // [1, [2, 3]]
```

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Passing arguments by value

Each parameter receives a **copy of the argument's value**. For objects
and arrays, both copies refer to the same object. Mutating that object
is visible to the caller. Reassigning the parameter only changes the
local binding.

```js
function update(nums) {
  nums[0] = 5;
  nums = [];
}

const values = [1, 2];
update(values);
values; // [5, 2]
```

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Callbacks

A **callback** is a function passed to another function to call
immediately or later. [`filter()`](./10-arrays.md#operations) calls its
callback for each element and keeps the ones that pass the test.

```js
const isEven = n => n % 2 === 0;
[1, 2, 3, 4].filter(isEven); // [2, 4]
```

`isEven` supplies the function. Writing `isEven(2)` would supply `true`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Closures

A **closure** keeps access to the bindings in the scope where a
function was created, even after the outer function returns.

```js
function makeCounter() {
  let count = 0;
  return () => ++count;
}

const a = makeCounter();
const b = makeCounter();
a(); // 1
a(); // 2
b(); // 1
```

Each call to `makeCounter()` creates a separate `count`. Repeated calls
to the same closure update the same variable.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Methods and `this`

An ordinary method gets `this` from the call. In `obj.f()`, the
**receiver** is `obj`, so `this` refers to `obj`. Two objects can share
a function and supply different receivers.

```js
const left = {
  x: 3,
  add(n) { return this.x + n; }
};
const right = { x: 5, add: left.add };
const add = left.add;
const addThree = add.bind(left);

left.add(2);          // 5
right.add(2);         // 7
add.call(right, 2);   // 7
add.apply(left, [2]); // 5
addThree(2);          // 5
```

- Extracting `left.add` loses the receiver. In strict mode, a plain
  call to `add(2)` sets `this` to `undefined`, so `this.x` throws a
  `TypeError`.
- `call()` takes separate arguments. `apply()` takes an array or
  array-like object. Both call the function immediately.
- `bind()` returns a new function with a fixed receiver for later calls.
- An arrow function uses the surrounding `this`. Neither the call site
  nor `call()`, `apply()` or `bind()` can change it.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [07. Control flow](./07-control-flow.md) ·
[Contents](./README.md#contents) ·
[09. Objects and prototypes](./09-objects-and-prototypes.md) →
