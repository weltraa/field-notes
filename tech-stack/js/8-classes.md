<a id="readme-top"></a>

## Classes

A *class* <sup>ES6</sup> defines how to create objects that share the same methods.
Each object we create with `new` is an **instance** of the class.

### Constructors and instances

Suppose we need several [timers](./2-data-types.md#the-object-type).
Each one keeps its own time, but they all count seconds the same way.

The constructor, default parameter and methods use ES6 syntax.
Running this example requires ES2022 because it declares both
a private field (`#seconds;`) and a public field (`paused = false;`).

```javascript
class Timer {
  #seconds;
  paused = false;

  constructor(seconds = 0) {
    this.#seconds = seconds;
  }

  tick() {
    if (!this.paused) this.#seconds++;
  }

  read() {
    return `${this.#seconds} s`;
  }

  static fromMinutes(minutes) {
    return new Timer(minutes * 60);
  }
}

const game = new Timer(10);
const oven = Timer.fromMinutes(2);

game.tick();
game.read(); // "11 s"
oven.read(); // "120 s"
```

`new Timer(10)` creates an object and runs the **constructor** with
that object as [`this`](./6-functions.md#methods-and-this). Calling
`Timer(10)` without `new` throws a `TypeError`. A class declaration
has block scope. Using `Timer` before its declaration runs gives us
a [`ReferenceError`](./4-variables.md#hoisting-and-the-temporal-dead-zone).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Fields and methods

| Member | Where do we use it? | What does it do? |
|---|---|---|
| Public field <sup>ES2022</sup> | `game.paused` | Stores a value we can read or change directly. |
| Private field <sup>ES2022</sup> | `this.#seconds` | Only code inside `Timer` can read or change this field directly. |
| Instance method <sup>ES6</sup> | `game.tick()` | Works with the instance we called it on. |
| Static method <sup>ES6</sup> | `Timer.fromMinutes(2)` | Runs on the class. Here it creates a timer from minutes. |

**What do two instances share?** Each timer has its own fields.
Both timers find `tick` and `read` on the same *prototype*.

```javascript
game.paused = true;
game.tick();
game.read();             // "11 s"
oven.paused;             // false

game.tick === oven.tick;                        // true
Object.getPrototypeOf(game) === Timer.prototype; // true
```

The `#` is part of the private name. Writing `game.#seconds` outside
the class is a `SyntaxError`. Use `game.read()` to get the time.

<details>
<summary><strong>Under the hood</strong> · Is <code>class</code> syntactic sugar?</summary>

For sharing methods, yes. *Syntactic sugar* means a simpler way to
express the same idea. Here is the older pattern with a constructor
function and one shared `tick` method.

```javascript
function SimpleTimer(seconds) {
  this.seconds = seconds;
}

SimpleTimer.prototype.tick = function () {
  this.seconds++;
};

const watch = new SimpleTimer(10);
watch.tick();
watch.seconds;                             // 11
watch.tick === SimpleTimer.prototype.tick; // true
```

`new` links `watch` to `SimpleTimer.prototype`. When we call
`watch.tick()`, JavaScript finds `tick` there and uses `watch` as
`this`. Our `Timer` class uses the same lookup.

[Classes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)
also add rules. For example, class methods are **non-enumerable**.
We can see the difference by listing the keys on each prototype.

```javascript
Object.keys(SimpleTimer.prototype); // ["tick"]
Object.keys(Timer.prototype);       // []
```

Class bodies also run in strict mode, and calling `Timer` without
`new` throws. In `SimpleTimer`, `seconds` is public. The original
`#seconds` is private.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Inheritance

With `extends` <sup>ES6</sup>, a *subclass* can reuse methods from a *base class*
and **override** the ones it needs to change. Here we keep `tick()`
and add a name to the result of `read()`.

```javascript
class NamedTimer extends Timer {
  constructor(name, seconds) {
    super(seconds);
    this.name = name;
  }

  read() {
    return `${this.name}: ${super.read()}`;
  }
}

const tea = new NamedTimer("Tea", 30);
tea.tick();
tea.read();                // "Tea: 31 s"
tea instanceof NamedTimer; // true
tea instanceof Timer;      // true
```

- `super(seconds)` <sup>ES6</sup> calls the base constructor. In a subclass constructor,
  call `super()` before using `this`. If we omit the constructor, the
  default one forwards the arguments to the base class.
- `super.read()` calls the base method with `tea` as `this`. That method
  can read `#seconds` because we defined it inside `Timer`.

<details>
<summary><strong>Under the hood</strong> · How does a subclass inherit a static method?</summary>

`extends` sets up two [prototype chains](./2-data-types.md#the-object-type).
One lets `tea` find instance methods such as `tick`. The other lets
`NamedTimer` find static methods such as `fromMinutes`.

```javascript
Object.getPrototypeOf(NamedTimer.prototype) === Timer.prototype; // true
Object.getPrototypeOf(NamedTimer) === Timer;                     // true

const minute = NamedTimer.fromMinutes(1);
minute instanceof Timer;      // true
minute instanceof NamedTimer; // false
```

Why a plain `Timer`? We inherited the method exactly as written,
including its `return new Timer(...)`.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [7. Collections](./7-collections.md) · [Contents](./README.md#contents) · [9. Errors](./9-errors.md) →
