<a id='top'></a>

## Enums

An ordinary `enum` <sup>TS 0.9</sup> gives a set of named values a
type. It also creates a JavaScript object that holds those values.

### Numeric enums

The first member defaults to `0`. An uninitialized member following a
numeric constant takes the previous value plus one.

```ts
enum Status {
  Queued,
  Running = 4,
  Done
}

const current: Status = Status.Done;
current;            // 5
Status[5];          // "Done"
Status["Running"];  // 4
```

`Status` in the annotation is a type. In `Status.Done` it refers to
the object. The initializer lets TypeScript
[narrow](./09-narrowing.md) `current` to the member type `Status.Done`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Generated JavaScript

A numeric enum supports **reverse mapping**. Given a member's number,
we can look up its name.

```ts
export enum State { Idle, Busy }
```

The compiler emits both directions of the mapping.

```js
export var State;
(function (State) {
    State[State["Idle"] = 0] = "Idle";
    State[State["Busy"] = 1] = "Busy";
})(State || (State = {}));
```

The inner assignment sets `State.Idle` to `0` and produces `0`.
The outer assignment uses that result as a key, setting `State[0]`
to `"Idle"`. Reusing a number overwrites its reverse mapping.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### String enums

String members <sup>TS 2.4</sup> require initializers. They have no
reverse mapping, and their values can be meaningful in logs or JSON.

```ts
enum Mode {
  Read = "r",
  Write = "w"
}

const mode: Mode = Mode.Read;
mode; // "r"
// const raw: Mode = "r"; // Error: use a member of Mode
```

A [literal union](./08-unions-and-intersections.md#unions) such as
`type Mode = "r" | "w"` accepts those strings directly and disappears
during compilation. Use an enum when the code also needs named members
such as `Mode.Read` at runtime.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Const enums

A `const enum` <sup>TS 1.4</sup> requires constant member values.
The compiler can inline those values at their use sites.

```ts
const enum Level { Low, High }
export const level = Level.High;
```

With ordinary inlining, the generated assignment uses `1` and the
enum object disappears. With `verbatimModuleSyntax` enabled in
[this guide's project](./20-compiler.md#build-a-project), TypeScript
7.1.2 keeps both the object and the `Level.High` access.

The `erasableSyntaxOnly` option rejects both forms of `enum`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [09. Narrowing](./09-narrowing.md) ·
[Contents](./README.md#contents) ·
[11. Functions](./11-functions.md) →
