<a id="readme-top"></a>

## The type system

TypeScript lets us describe the values our JavaScript code expects.
The *type checker* uses those descriptions to catch mistakes before
we run the program.

### What gets checked?

Suppose a shop stores prices in cents. We need two numbers to work
out the cost of an order.

```typescript
interface Order {
  price: number;
  quantity: number;
}

function subtotal(order: Order): number {
  return order.price * order.quantity;
}

const tea = { item: "tea", price: 250, quantity: 3 };
subtotal(tea); // 750

// subtotal({ price: "250", quantity: 3 }); // Error: price must be a number
```

- `Order` describes the **shape** of a value.
- `order: Order` tells the checker what the function can read.
- The final `: number` tells it what the function must return.

**Why does `tea` fit if it also has an `item`?** TypeScript checks
whether the value provides the required members. We never had to
declare that `tea` was an `Order`. This is *structural typing*.
A [fresh object literal](./6-objects-and-classes.md#structural-typing)
can receive an additional check for misspelled or unexpected properties.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Types and values

When we write `order: Order`, the two names have different jobs.
`order` is a value we can read while the program runs. `Order` is
a type we use while checking the program.

| Name | Can we use it as a type? | Does it exist at runtime? |
|---|---|---|
| Interface `Order` | Yes | No |
| Variable `tea` | Use [`typeof tea`](./8-type-manipulation.md#types-from-values) in a type | Yes |
| Class `Timer` | Yes, for its instances | Yes, as a constructor |

<details>
<summary><strong>Under the hood</strong> · Where did the interface go?</summary>

This is the JavaScript for the function above.

```javascript
function subtotal(order) {
    return order.price * order.quantity;
}
```

The compiler removes the interface and annotations. This is called
**type erasure**. The JavaScript function still multiplies its inputs.
It performs no automatic check that an incoming value has the shape
of an `Order`.

That also explains why `tea instanceof Order` would fail. The
[`instanceof` operator](../js/3-expressions.md#other-operators)
needs a value on its right, and the interface has disappeared.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Annotations, assertions and checks

| Syntax | What are we telling the checker? |
|---|---|
| `const x: T = value` | Check the assignment and give the variable the declared type `T`. |
| `value as T` <sup>TS 1.6</sup> | Treat the expression as `T` if the assertion is allowed. |
| `value satisfies T` <sup>TS 4.9</sup> | Check compatibility while retaining the expression's more specific type. |

For example, a price can be a number or a message. We still want
to use number methods when we know the price.

```typescript
interface Menu {
  tea: number | string;
  coffee: number | string;
}

const menu = { tea: 250, coffee: "Sold out" } satisfies Menu;

menu.tea.toFixed(2);       // "250.00"
menu.coffee.toUpperCase(); // "SOLD OUT"
```

With `const menu: Menu = ...`, both properties would have the declared
type `number | string`. We would first need to
[narrow the type](./4-narrowing.md) to call either method.

**Does `as` convert a value?** An assertion changes what the checker
believes. Use a JavaScript conversion when the value itself must change.

```typescript
const input: unknown = "250";
const claimed = input as number;
const converted = Number(input);

typeof claimed;   // "string"
typeof converted; // "number"
```

Calling `claimed.toFixed(2)` passes the type check and throws a
`TypeError` at runtime. Use a [type guard](./4-narrowing.md#type-guards)
to check data from outside the program.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### When TypeScript generates JavaScript

An ordinary numeric `enum` <sup>TS 0.9</sup> gives us a type and a
runtime object. Unless we set the numbers ourselves, the first member
starts at `0` and each following member adds one.

```typescript
enum Status {
  Queued,
  Ready
}

const current: Status = Status.Ready;
current;   // 1
Status[1]; // "Ready"
```

The generated object lets us look up the name from the number.
Although we declared `current` as `Status`, TypeScript knows its
specific value here is `Status.Ready`. This is an example of
[narrowing](./4-narrowing.md).

If all we need is a type for a few allowed strings, a
[literal union](./3-type-composition.md#unions-and-intersections)
such as `"queued" | "ready"` disappears during compilation.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

[Contents](./README.md#contents) · [2. Types and inference](./2-types-and-inference.md) →
