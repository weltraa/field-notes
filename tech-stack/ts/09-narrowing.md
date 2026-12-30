<a id='top'></a>

## Narrowing

*Narrowing* gives a value a more specific type at a particular point
in the program. TypeScript follows the
[control flow](../js/07-control-flow.md) to determine which possibilities
can still reach that point.

### Type guards

A **type guard** is a runtime check that TypeScript uses to narrow a type.

| Check | What a true result tells us |
|---|---|
| `typeof x === "string"` <sup>TS 1.4</sup> | `x` is a string. |
| `x instanceof Date` <sup>TS 1.4</sup> | `x` is a `Date` instance. |
| `x != null` <sup>TS 2.0</sup> | `x` is neither `null` nor `undefined`. |
| `"id" in x` <sup>TS 2.7</sup> | The object has an `id` property. |

```ts
function format(value: string | number | null): string {
  if (value === null) return "Missing";
  if (typeof value === "string") return value.trim();
  return value.toFixed(2);
}

format(0);    // "0.00"
format(" ");  // ""
format(null); // "Missing"
```

**Control flow analysis** <sup>TS 2.0</sup> rules out `null` and
`string` after the early returns. Only `number` reaches `toFixed()`.
Testing `!value` would also reject valid inputs such as `0` and `""`.

An assignment can change the narrowed type again. The original
declaration still determines which values we can assign.

The non-null assertion `value!` <sup>TS 2.0</sup> removes `null` and
`undefined` from the type of that expression. It emits no runtime check.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Checking object properties

Start with [`unknown`](./03-special-types.md#unknown-and-any) for input
whose shape we need to verify. Since `typeof null` is `"object"`,
exclude `null` before using `in`.

```ts
function readId(input: unknown): number | undefined {
  if (typeof input !== "object" || input === null) return undefined;
  if (!("id" in input)) return undefined;
  return typeof input.id === "number" ? input.id : undefined;
}

readId({ id: 7 });   // 7
readId({ id: "7" }); // undefined
```

When the object type has no declared `id`, a successful `in` check
<sup>TS 4.9</sup> makes `input.id` available as `unknown`. The final
check establishes its type. The `in` operator also finds inherited
properties. A union member with an optional `id` can appear in either
branch of an `in` check.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Type predicates

A **type predicate** <sup>TS 1.6</sup> connects a boolean result to a
parameter. In `value is number`, `value` names the parameter to narrow.

```ts
function isNumber(value: unknown): value is number {
  return typeof value === "number";
}

function render(value: number | string) {
  if (isNumber(value)) return value.toFixed(1);
  return value.trim();
}
```

TypeScript trusts an explicit predicate in **both branches**. Here
`true` means `number` and `false` leaves only `string`. If the test
accepted only positive numbers, `0` would reach `trim()`. Check the
type first and the numeric range separately.

TypeScript can **infer a predicate** <sup>TS 5.5</sup> from a single
boolean return that narrows a parameter. Leave the return type
unannotated, avoid mutating the parameter and cover every path.

```ts
const values = [0, undefined, 4];
const present = values.filter(n => n !== undefined);
present; // [0, 4]
```

The inferred predicate gives `present` the type `number[]`. The test
`n => !!n` would remove zero as well, so a false result would no longer
identify `undefined`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Assertion functions

An **assertion signature** <sup>TS 3.7</sup> tells TypeScript what
must hold if a function returns normally. The function must prevent
invalid values from reaching the next statement.

```ts
function assertString(value: unknown): asserts value is string {
  if (typeof value !== "string") throw new TypeError("Expected a string");
}

function upper(input: unknown) {
  assertString(input);
  return input.toUpperCase();
}
```

The signature disappears during compilation. The check and the
`throw` remain in JavaScript.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Discriminated unions

A **discriminated union** <sup>TS 2.0</sup> uses a shared property
with distinct literal values to identify each
[union member](./08-unions-and-intersections.md#unions).

```ts
type Result =
  | { status: "ok"; value: number }
  | { status: "failed"; error: string };

function describe(result: Result) {
  // result.value; // Error: the failure case has no value.
  if (result.status === "ok") return result.value.toFixed(2);
  return result.error;
}
```

The `status` check narrows the whole object. Each branch has the fields
it needs without optional properties or non-null assertions.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Exhaustiveness

After we handle every member of a union, the remaining type is
`never` <sup>TS 2.0</sup>. A helper that takes only `never` lets the
compiler flag a missing case.

```ts
type Shape =
  | { kind: "square"; side: number }
  | { kind: "circle"; radius: number };

function unexpected(value: never): never {
  throw new Error("Unexpected shape");
}

function area(shape: Shape): number {
  switch (shape.kind) {
    case "square":
      return shape.side ** 2;
    case "circle":
      return Math.PI * shape.radius ** 2;
    default:
      return unexpected(shape);
  }
}
```

Adding a triangle to `Shape` makes `unexpected(shape)` a type error
until the switch handles that member. The throw also catches unexpected
values at runtime.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [08. Unions and intersections](./08-unions-and-intersections.md) ·
[Contents](./README.md#contents) ·
[10. Enums](./10-enums.md) →
