<a id='top'></a>

## Classes

A *class* <sup>ES6</sup> defines how to create objects that share
methods. Each object created with `new` is an **instance**.

### Constructors and instances

`new` creates an instance and runs the **constructor** with that
instance as [`this`](./08-functions.md#methods-and-this).

```js
class Point {
  constructor(x, y) {
    this.x = x;
    this.y = y;
  }
}

const p = new Point(3, 4);
p.x;                 // 3
p instanceof Point;  // true
```

A class declaration has block scope. Accessing the class before its
declaration runs throws a `ReferenceError`. Calling the class without
`new` throws a `TypeError`. Class bodies run in strict mode.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Fields and methods

Each object gets its own **instance fields** <sup>ES2022</sup> and
shares methods through the class's
[prototype](./09-objects-and-prototypes.md#prototype-chain).
Static fields and methods belong to the class itself.

```js
class Counter {
  #value = 0;
  step = 1;

  next() {
    this.#value += this.step;
    return this.#value;
  }

  static withStep(step) {
    const counter = new Counter();
    counter.step = step;
    return counter;
  }
}

const a = new Counter();
const b = Counter.withStep(2);
a.next();                       // 1
b.next();                       // 2
a.next === b.next;              // true
Object.keys(Counter.prototype); // []
```

- `step` is a public field. We can read or change it on each instance.
- `#value` is private. The `#` is part of its name. Writing `a.#value`
  outside the class is a syntax error.
- Class methods are **non-enumerable**, so `Object.keys()` skips them.
  Assigning a new method directly to a constructor function's prototype
  normally creates an enumerable property.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Inheritance

`extends` defines a **subclass** that inherits methods from a base
class. Defining a method under the same name **overrides** it.

```js
class Label {
  constructor(text) { this.text = text; }
  read() { return this.text; }
  static empty() { return new Label(""); }
}

class Tag extends Label {
  constructor(text) {
    super(text);
    this.prefix = "#";
  }

  read() {
    return this.prefix + super.read();
  }
}

const tag = new Tag("js");
tag.read();                 // "#js"
tag instanceof Tag;         // true
tag instanceof Label;       // true
Tag.empty() instanceof Tag; // false
```

Call `super()` before using `this` in a subclass constructor. Omitting
the constructor forwards the arguments to the base constructor.
`super.read()` calls the base method with the current instance as
`this`. A base method can still access its own class's private fields.

`extends` links two prototype chains. `Tag.prototype` inherits from
`Label.prototype` for instance methods. `Tag` inherits from `Label`
for static methods. The inherited `empty()` still returns a `Label`
because its body explicitly calls `new Label("")`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [12. Iterators and generators](./12-iterators-and-generators.md) ·
[Contents](./README.md#contents) ·
[14. Errors](./14-errors.md) →
