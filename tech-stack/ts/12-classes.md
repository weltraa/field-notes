<a id='top'></a>

## Classes

A [JavaScript class](../js/13-classes.md) creates objects at runtime.
TypeScript also lets us use the class name as the type of its instances.

### Instance and constructor types

In a type position, `Point` describes an instance. `typeof Point`
describes the constructor and its static members.

```ts
class Point {
  x = 0;
  y = 0;

  static origin() {
    return new Point();
  }
}

const makePoint: typeof Point = Point;
const p: Point = new makePoint();
const q: Point = makePoint.origin();
// p.origin(); // Error: origin is a static method.
```

When a function only needs to create an instance, a
[construct signature](./07-interfaces.md#call-and-construct-signatures)
such as `new () => Point` specifies the required arguments and instance
type. It imposes no requirement for an `origin` method.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Class members

| Member | Who can access it? | Enforced by |
|---|---|---|
| `public` (default) | Anyone | TypeScript |
| `protected` <sup>TS 1.3</sup> | Class and subclasses | TypeScript |
| `private` | Declaring class | TypeScript |
| `#field` <sup>TS 3.8</sup> | Declaring class | JavaScript |

```ts
class Counter {
  private count = 0;
  #step = 1;

  next() {
    this.count += this.#step;
    return this.count;
  }
}

const counter = new Counter();
counter.next();       // 1
Object.keys(counter); // ["count"]
// counter.count; // Error: count is private.
```

The compiler erases the `private` modifier. The emitted `count` field
is an ordinary property. A [JavaScript private field][js-fields] such
as `#step` remains private at runtime.

Class instances usually follow
[structural typing](./05-object-types.md#structural-typing). When the
target type includes a `private` or `protected` member, the
corresponding member must originate in the same class declaration.
Matching the name and type alone is insufficient.

[js-fields]: ../js/13-classes.md#fields-and-methods

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Field initialization

`strictPropertyInitialization` <sup>TS 2.7</sup> is part of `strict`.
A field whose type excludes `undefined` normally needs an initializer
or an assignment on every path that completes the constructor.

```ts
class Range {
  readonly start: number;
  end?: number;

  constructor(start: number) {
    this.start = start;
  }
}

const range = new Range(3);
range.end; // undefined
// range.start = 0; // Error: start is read-only.
```

An [optional property](./05-object-types.md#optional-properties) can
be absent. A definite assignment assertion such as `start!: number`
<sup>TS 2.7</sup> tells the compiler to trust that some other code
initializes the field. The assertion supplies no runtime value.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Parameter properties

A constructor parameter prefixed with `public`, `private`, `protected`
or `readonly` also declares an instance property. TypeScript emits
code that assigns the argument to that property.

```ts
class Segment {
  length: number;

  constructor(public readonly start: number, end: number) {
    this.length = end - start;
  }
}

const part = new Segment(3, 8);
part.start;  // 3
part.length; // 5
// part.end; // Error: end is only a constructor parameter.
```

With ES2022 class fields, instance field initializers run before the
constructor body assigns parameter properties. Compute values that
depend on them inside the constructor.

The [compiler option](./20-compiler.md) `erasableSyntaxOnly`
<sup>TS 5.8</sup> rejects parameter properties because they require
JavaScript generation. Declare the field and assign it explicitly
when using this option.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Inheritance

`extends` inherits behavior from a base class. An `abstract` class
<sup>TS 1.6</sup> can share implementations and leave some members
for concrete subclasses to implement.

```ts
abstract class Shape {
  abstract area(): number;

  describe() {
    return String(this.area());
  }
}

class Square extends Shape {
  constructor(private side: number) {
    super();
  }

  override area() {
    return this.side ** 2;
  }
}

const shape: Shape = new Square(3);
shape.describe(); // "9"
// new Shape(); // Error: Shape is abstract.
```

- `override` <sup>TS 4.3</sup> checks that the base member exists.
  If we rename it, the compiler flags the old name in the subclass.
- `noImplicitOverride` <sup>TS 4.3</sup> requires the modifier when
  replacing inherited implementations.
- [`implements`](./07-interfaces.md#implementing-an-interface) checks
  the public instance type against a contract. The class must provide
  the implementation.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [11. Functions](./11-functions.md) ·
[Contents](./README.md#contents) ·
[13. Generics](./13-generics.md) →
