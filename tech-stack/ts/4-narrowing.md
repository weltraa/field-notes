<a id="readme-top"></a>

## Narrowing

*Narrowing* is how TypeScript rules out possibilities as it follows
the [control flow](../js/5-control-flow.md) of a program. The value
can stay the same while the type we see becomes more specific.

### Type guards

A **type guard** is a check that tells TypeScript more about a value.

| Check | What do we learn when it succeeds? |
|---|---|
| `typeof value === "string"` <sup>TS 1.4</sup> | We can use string methods. |
| `value instanceof Date` <sup>TS 1.4</sup> | We can use the methods of `Date`. |
| `value != null` <sup>TS 2.0</sup> | We have ruled out both `null` and `undefined`. |
| `"price" in item` <sup>TS 2.7</sup> | We can access `price` on the object. |

```typescript
function display(value: string | number | null): string {
  if (value === null) return "No price";
  if (typeof value === "string") return value.trim();

  return value.toFixed(2);
}

display(" Free "); // "Free"
display(0);        // "0.00"
display(null);     // "No price"
```

The two early returns leave only `number` on the last line.
TypeScript tracks which paths can reach that line through
**control flow analysis** <sup>TS 2.0</sup>.

**Why check `value === null` explicitly?** The shorter `if (!value)`
would also treat `0` and `""` as missing.

**Does `value!` perform a check?** The non-null assertion
`!` <sup>TS 2.0</sup> tells the checker to exclude `null` and
`undefined` from that expression. The compiler removes the assertion.
The explicit `if` above also protects us when the program runs.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Type predicates

A *type predicate* <sup>TS 1.6</sup> tells the caller how to interpret a boolean
result. In `value is Product`, `value` is the name of the parameter.

```typescript
interface Product {
  name: string;
}

function isProduct(value: unknown): value is Product {
  return typeof value === "object"
    && value !== null
    && "name" in value
    && typeof value.name === "string";
}

function productName(input: unknown): string {
  if (isProduct(input)) return input.name;
  return "Unknown";
}

productName({ name: "Tea" }); // "Tea"
productName({ name: 7 });     // "Unknown"
```

The object check alone includes `null`, so we exclude it before
using `in`. Checking an unlisted property <sup>TS 4.9</sup> gives us access to
`value.name` as `unknown`. The last check establishes its type.

TypeScript can also **infer a predicate** <sup>TS 5.5</sup> for a simple test.

```typescript
const values = [0, undefined, 4];
const counts = values.filter(n => n !== undefined);
// Inferred type of counts: number[]
```

<details>
<summary><strong>Under the hood</strong> · Can TypeScript trust a test that we wrote incorrectly?</summary>

Yes. For an explicit predicate, TypeScript trusts the relationship
we declare in **both branches**. Imagine a function claiming
`n is number` for a `number | string` input, but returning `true`
only for positive numbers.

After a `false` result, TypeScript would treat `n` as a string.
The number `0` would also reach that branch. Keep the type test
and the positive-value check separate.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Discriminated unions

When every member of a [union](./3-type-composition.md#unions-and-intersections)
has a common property with a distinct literal value, that property
can identify the member. This is a **discriminated union** <sup>TS 2.0</sup>.

```typescript
type Order =
  | { status: "ready"; counter: number }
  | { status: "delayed"; minutes: number };
```

Testing `order.status` tells us which other property we can read.
A ready order has `counter`. A delayed order has `minutes`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Exhaustiveness

**How do we catch a missing case?** Once we handle every member,
the only type left is `never` <sup>TS 2.0</sup>. Passing `order` to a
function that accepts only `never` checks that no possible order
can reach the `default` branch.

```typescript
function unexpected(value: never): never {
  throw new Error("Unexpected order");
}

function message(order: Order): string {
  // order.counter; // Error: a delayed order has no counter
  switch (order.status) {
    case "ready":
      return `Counter ${order.counter}`;
    case "delayed":
      return `Wait ${order.minutes} minutes`;
    default:
      return unexpected(order);
  }
}

message({ status: "ready", counter: 3 });     // "Counter 3"
message({ status: "delayed", minutes: 10 });  // "Wait 10 minutes"
```

Add `{ status: "cancelled" }` to `Order` and the call to
`unexpected(order)` becomes a type error. The new member can reach
`default` until we add a case for it.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [3. Type composition](./3-type-composition.md) · [Contents](./README.md#contents) · [5. Functions](./5-functions.md) →
