<a id="readme-top"></a>

## Functions

A *function* is a **value we can call**. Writing `area` gives us the
function itself. Writing `area(3, 4)` runs its body and gives us the
result.

### Declarations and calls

```javascript
area(3, 4); // 12

function area(width, height) {
  return width * height;
}
```

- `area` is the **name** of the function.
- `width` and `height` are **parameters**, local names for the inputs.
- `3` and `4` are **arguments**, the values supplied by this call.
- [`return`](./5-control-flow.md#return-keyword) sends the result back
  to the caller. An ordinary function that reaches the end of its body
  returns `undefined`.

We write the *signature* as `area(width, height)`. The declaration
also supplies the body. We omit parameter and return types.
We can call `area` earlier in the same scope because JavaScript
initializes the function before running the statements. This is
called *hoisting*.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Function expressions and arrows

We can also create a function in an expression. If we store it in
a `const` <sup>ES6</sup>, we can call it by that name once the declaration runs.

```javascript
const double = function (n) { return n * 2; };
const triple = n => n * 3;
const point = (x, y) => ({ x, y });

double(4);   // 8
triple(4);   // 12
point(3, 4); // { x: 3, y: 4 }
```

An *arrow function* <sup>ES6</sup> returns the value of an expression directly.
With a block body, as in `n => { return n * 3; }`, we write `return`
ourselves. The parentheses in `({ x, y })` make the braces part of
an object literal. The shorthand `{ x, y }` <sup>ES6</sup> means `{ x: x, y: y }`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Default, rest and spread

| Syntax | What happens? |
|---|---|
| `function f(x) {}` | A missing argument gives `x` the value `undefined`. |
| `function f(x = 1) {}` <sup>ES6</sup> | The default applies if we omit the argument or pass `undefined`. Passing `null` keeps `null`. |
| `function f(x, ...rest) {}` <sup>ES6</sup> | The last parameter collects the remaining arguments in an array. |
| `f(...values)` <sup>ES6</sup> | Spread passes each value of an iterable as a separate argument. |

```javascript
function greet(greeting = "Hi", ...names) {
  return greeting + " " + names.join(" and ");
}

const guests = ["Ana", "Leo"];
greet("Hello", ...guests); // "Hello Ana and Leo"
greet(undefined, "Ana");   // "Hi Ana"
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Passing arguments by value

Each parameter receives a **copy of the argument's value**. For an
object, including an array, that copy refers to the same object.

```javascript
function update(scores, bonus) {
  bonus += 1;
  scores[0] += bonus;
  scores = [];
}

const points = [10, 20];
const extra = 2;
update(points, extra); // undefined
points;                // [13, 20]
extra;                 // 2
```

Reassigning `bonus` or `scores` affects only the local parameter.
Writing to `scores[0]` changes the array that `points` still refers to.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Callbacks

A *callback* is a function we pass to another function to call.
We can split a task into smaller steps this way. Here, `isEven` tests
one number and [`filter()`](./7-collections.md#operations) collects the matches.

```javascript
function isEven(n) {
  return n % 2 === 0;
}

const numbers = [1, 2, 3, 4];
numbers.filter(isEven); // [2, 4]
```

We pass `isEven` itself. Writing `isEven(2)` would pass the result
`true`. A callback can run immediately, as it does here, or later.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Closures

**How can a variable keep its value between calls?** A *closure*
lets a function keep access to variables in the scope where we
created it, even after the outer function returns.

```javascript
function makeCounter() {
  let count = 0;
  return () => ++count;
}

const visits = makeCounter();
const downloads = makeCounter();

visits();    // 1
visits();    // 2
downloads(); // 1
```

Each call to `makeCounter()` creates a separate `count`. Calling
`visits()` again updates the same variable as before.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Methods and `this`

When we call an ordinary function as a *method*, `this` refers to
the object before the dot. In `cart.total(3)`, `this` is `cart`.

The method shorthand `total(quantity) { ... }` <sup>ES6</sup> defines the
function directly in the object literal.

```javascript
const cart = {
  price: 5,
  total(quantity) {
    return this.price * quantity;
  }
};

const total = cart.total;
const cartTotal = total.bind(cart);

cart.total(3);               // 15
total.call({ price: 4 }, 3); // 12
total.apply(cart, [2]);      // 10
cartTotal(3);                // 15
```

- `call()` and `apply()` call the function immediately with a chosen
  `this`. Use `call()` for separate arguments and `apply()` for an
  array or an array-like object.
- `bind()` returns a new function with `this` fixed for later calls.
  This is useful when passing a method as a callback. A plain call
  such as `total(3)` loses `cart` and, in strict mode, `this` is
  `undefined`.
- An arrow function <sup>ES6</sup> uses `this` from the surrounding scope. Use method syntax
  when we want `this` to refer to the object making the call.

<details>
<summary><strong>Under the hood</strong> · How can the same function give us two different totals?</summary>

Reading `cart.total` gives us a function. Calling `cart.total(3)`
also tells JavaScript which object to use as `this`. Watch what
happens when a second cart uses the same function.

```javascript
const sale = { price: 2, total: cart.total };

sale.total === cart.total; // true
cart.total(3);             // 15
sale.total(3);             // 6
```

For this method, `sale.total(3)` has the same effect as
`cart.total.call(sale, 3)`. The call supplies the cart whose
price we read.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [5. Control flow](./5-control-flow.md) · [Contents](./README.md#contents) · [7. Collections](./7-collections.md) →
