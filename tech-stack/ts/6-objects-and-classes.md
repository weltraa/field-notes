<a id="readme-top"></a>

## Objects and classes

An object type describes the members we need. A
[JavaScript class](../js/8-classes.md) gives us a way to create
objects with those members.

### Structural typing

Suppose a display needs only a method that returns text. Any object
with a compatible `read` method can supply it.

```typescript
interface Display {
  read(): string;
}

function show(source: Display) {
  return source.read();
}

const clock = { read: () => "10 s", paused: false };
show(clock); // "10 s"
// show({ read: clock.read, paused: false }); // Error: unknown property paused.
```

**Why does the second call fail?** TypeScript checks that `clock`
has the required members. A fresh object literal passed directly
to `show` also gets an **excess property check** <sup>TS 1.6</sup>.
This can catch misspelled keys.

If the caller genuinely needs to supply `paused`, we can include
`paused?: boolean` in the interface.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Readonly properties

**How far does [`readonly`](./3-type-composition.md#optional-and-readonly-properties)
<sup>TS 2.0</sup> reach?** It protects the property we mark. A nested
property can still change.

```typescript
interface Panel {
  readonly settings: { paused: boolean };
}

const panel: Panel = { settings: { paused: false } };
panel.settings.paused = true;
panel.settings.paused; // true
// panel.settings = { paused: false }; // Error: settings is read-only.
```

To protect the nested value too, declare `paused` as `readonly`.
These checks disappear from the emitted JavaScript.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Class members

| Member | Who can access it? | Who checks access? |
|---|---|---|
| `public` (the default) | Anyone | TypeScript |
| `protected` <sup>TS 1.3</sup> | The class and its subclasses | TypeScript |
| `private` | The declaring class | TypeScript |
| `#privateField` <sup>TS 3.8</sup> | Code inside the declaring class | JavaScript |

With `strictPropertyInitialization` <sup>TS 2.7</sup>, included in
`strict`, a required field such as `seconds: number` needs an
initializer or a definite assignment in the constructor.

```typescript
class Stopwatch {
  private seconds = 0;
  #step = 1;

  tick() {
    this.seconds += this.#step;
  }

  read() {
    return this.seconds;
  }
}

const watch = new Stopwatch();
watch.tick();
watch.read(); // 1
// watch.seconds; // Error: seconds is private.
```

<details>
<summary><strong>Under the hood</strong> · Can JavaScript see a TypeScript <code>private</code> field?</summary>

The compiler removes the `private` modifier. The emitted `seconds`
field is an ordinary property. With an ES2022 target, `#step` remains
a JavaScript [private field](../js/8-classes.md#fields-and-methods).

```typescript
Object.keys(watch); // ["seconds"]
```

Writing `watch.#step` outside the class is a syntax error even in
plain JavaScript. Use `#` when privacy must also hold at runtime.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Inheritance

| Keyword | What does it do? |
|---|---|
| `implements` | Checks that instances satisfy a type. |
| `extends` | Inherits behavior from a base class. |
| `abstract` <sup>TS 1.6</sup> | Prevents direct construction in TypeScript and lets the base class leave members for subclasses to implement. |
| `override` <sup>TS 4.3</sup> | Checks that a member exists on the base class. |

```typescript
abstract class Timer implements Display {
  constructor(public readonly name: string, protected seconds: number) {}

  abstract tick(): void;

  read() {
    return `${this.name}: ${this.seconds} s`;
  }
}

class Countdown extends Timer {
  override tick() {
    if (this.seconds > 0) this.seconds--;
  }
}

const tea = new Countdown("Tea", 30);
tea.tick();
show(tea); // "Tea: 29 s"
// new Timer("Tea", 30); // Error: Timer is abstract.
// tea.seconds; // Error: seconds is protected.
```

The modifiers on `name` and `seconds` make them **parameter properties**.
TypeScript creates both fields and assigns the constructor arguments
to them. A plain parameter would stay local to the constructor.

- `implements Display` checks the public `read` method. We still
  write its body ourselves.
- `extends Timer` gives `Countdown` that implementation of `read`.
- If we rename `tick` in `Timer`, `override` flags the old name in
  `Countdown`. Enable `noImplicitOverride` <sup>TS 4.3</sup> to require
  the modifier when replacing inherited implementations.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [5. Functions](./5-functions.md) · [Contents](./README.md#contents) · [7. Generics](./7-generics.md) →
