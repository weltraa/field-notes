<a id="readme-top"></a>

## Type composition

We can give an existing type a name, combine requirements or
describe several alternatives. Suppose we are building a menu.

### Type aliases and interfaces

A **type alias** <sup>TS 1.4</sup> gives any type a name. An **interface**
describes the members we expect on an object.

```typescript
type PriceInCents = number;

interface Product {
  name: string;
  price: PriceInCents;
}

interface Drink extends Product {
  hot: boolean;
}

const tea: Drink = { name: "Tea", price: 250, hot: true };
```

`extends` keeps the requirements of `Product` and adds `hot`.
The alias `PriceInCents` explains the unit. TypeScript still accepts
any `number`, including a fraction or a negative price.

| What do we need? | Syntax |
|---|---|
| Name an object shape | `interface Point { x: number }` or `type Point = { x: number }` |
| Name a primitive, tuple or union | `type` |
| Build on an existing object shape | `interface B extends A` or `type B = A & { ... }` |
| Add members by declaring the same name again | `interface` through [declaration merging](./9-modules-and-declarations.md#declaration-merging) |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Optional and readonly properties

A question mark makes a property *optional*. The `readonly`
modifier <sup>TS 2.0</sup> prevents assignment through that type.

```typescript
interface MenuItem extends Product {
  readonly id: number;
  note?: string;
}

const coffee: MenuItem = { id: 7, name: "Coffee", price: 300 };
coffee.note;            // undefined
coffee.note = "Decaf";
// coffee.id = 9;       // Error: id is read-only
```

| Declaration | Can we omit the key? | Type when read |
|---|---|---|
| `note: string` | No | `string` |
| `note?: string` | Yes | `string \| undefined` |
| `note: string \| undefined` | No | `string \| undefined` |

**Is a missing key the same as a key holding `undefined`?**
[JavaScript can tell them apart](../js/2-data-types.md#the-undefined-and-null-types).
With `exactOptionalPropertyTypes` <sup>TS 4.4</sup> enabled, `note?: string`
accepts omission or a string. To allow an explicit `undefined`
as well, write `note?: string | undefined`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Unions and intersections

A **union** (`A | B`) <sup>TS 1.4</sup> accepts a value that fits either type,
including one that fits both. An **intersection** (`A & B`) <sup>TS 1.6</sup>
requires the value to satisfy both types.

```typescript
type Size = "small" | "large";
type SizedDrink = Drink & { size: Size };

const largeTea: SizedDrink = { ...tea, size: "large" };
// const size: Size = "medium"; // Error: "medium" is outside the union
```

**Which properties can we read from a union?** We can use any member
that is safe for every alternative. Both products below have a name,
but only a drink is guaranteed to have a `hot` property.

```typescript
interface Snack extends Product {
  weight: number;
}

function label(item: Drink | Snack): string {
  // item.hot; // Error: Snack has no declared hot property
  return item.name;
}

label(largeTea); // "Tea"
```

Use a [type guard](./4-narrowing.md#type-guards) to select one of
the alternatives.

<details>
<summary><strong>Under the hood</strong> · What if both sides of an intersection define the same key?</summary>

Suppose one type requires a numeric `id` and the other requires
a string.

```typescript
type Conflict = { id: number } & { id: string };
// const entry: Conflict = { id: 7 }; // Error: id must have type never
```

The property must satisfy `number & string`. No value does, so its
type is `never`. In a JavaScript object spread, a later `id` would
[replace the earlier value](../js/13-built-ins.md#working-with-objects).

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [2. Types and inference](./2-types-and-inference.md) · [Contents](./README.md#contents) · [4. Narrowing](./4-narrowing.md) →
