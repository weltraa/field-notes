<a id="readme-top"></a>

## Type manipulation

We can derive new types from a value or an existing type. When the
original changes, the derived types follow.

### Types from values

In a type position, `typeof` <sup>TS 0.9.1</sup> asks TypeScript for
the type it knows about a variable or property.

```typescript
const product = { name: "tea", price: 5, available: true };

type Product = typeof product;
type Price = typeof product.price; // number

typeof product; // "object"
```

`Product` includes the names and types of all three properties. At
runtime, [JavaScript's `typeof`](../js/3-expressions.md#other-operators)
gives us a string.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Keys and indexed access

`keyof T` <sup>TS 2.1</sup> gives us the keys of a type. An *indexed
access type* `T[K]` <sup>TS 2.1</sup> gives us the type at a key.

| Expression | Result |
|---|---|
| `keyof Product` | `"name" \| "price" \| "available"` |
| `Product["price"]` | `number` |
| `Product["name" \| "price"]` | `string \| number` |
| `Product[keyof Product]` | `string \| number \| boolean` |
| `Array<Product>[number]` | `Product` |

We can combine both operators with a [constraint](./7-generics.md#constraints)
to check a key and preserve the type of its value.

```typescript
function get<T, K extends keyof T>(item: T, key: K): T[K] {
  return item[key];
}

get(product, "name");  // "tea"
get(product, "price"); // 5
// get(product, "cost"); // Error: "cost" is not a key of Product.
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Mapped types

Suppose we want to update just the price. A *mapped type*
<sup>TS 2.1</sup> visits each key of `Product` and can make each
property optional.

```typescript
type Changes<T> = {
  [K in keyof T]?: T[K];
};

const update: Changes<Product> = { price: 6 };
// const invalid: Changes<Product> = { price: "6" }; // Error: price must be a number.
```

`K` stands for one key at a time. When `K` is `"price"`, `T[K]` is
`number`. The `?` lets us omit the property. The built-in
`Partial<T>` <sup>TS 2.1</sup> does this for us.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Template literal types

A *template literal type* <sup>TS 4.1</sup> builds string types.
With *key remapping* via `as` <sup>TS 4.1</sup>, we can turn each
property name into the name of a callback.

```typescript
type Handlers<T> = {
  [K in keyof T & string as `${K}Changed`]: (value: T[K]) => void;
};

type ProductHandlers = Handlers<Product>;
type OnPrice = ProductHandlers["priceChanged"]; // (value: number) => void
```

`keyof T & string` selects the string keys. For `"price"`, we form
`"priceChanged"` and use the original `number` type for the argument.
The type describes the callbacks. We still write their bodies.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Conditional types and `infer`

A *conditional type* <sup>TS 2.8</sup> chooses a type with a test.
Read `T extends U ? A : B` as “if `T` is assignable to `U`, use `A`.
Otherwise, use `B`”.

```typescript
type Unpack<T> = T extends readonly (infer Item)[] ? Item : T;

type Drink = Unpack<Product[]>; // Product
type Count = Unpack<number>;    // number
```

`infer` <sup>TS 2.8</sup> gives a name to the part that matches.
If `T` is an array, we extract its element type as `Item`. Otherwise,
we keep `T`.

<details>
<summary><strong>Under the hood</strong> · Why can one test give us two answers?</summary>

When the type being tested is a type parameter on its own, the
conditional runs once for **each member** of a union. This is called
*distribution*.

```typescript
type IsText<T> = T extends string ? true : false;
type AllText<T> = [T] extends [string] ? true : false;

type Each = IsText<string | number>;   // true | false, or boolean
type Whole = AllText<string | number>; // false
```

`string` passes the first test and `number` fails it. Wrapping each
side in a one-element tuple makes the second test check the entire
union at once.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Utility types

TypeScript supplies [utility types](https://www.typescriptlang.org/docs/handbook/utility-types.html)
for common transformations. They work during type checking.

| What do we need? | Example | Result |
|---|---|---|
| Optional properties | `Partial<Product>` <sup>TS 2.1</sup> | Any subset of the properties |
| Required properties | `Required<Changes<Product>>` <sup>TS 2.8</sup> | All three properties required |
| Read-only properties | `Readonly<Product>` <sup>TS 2.1</sup> | No reassignment through this type |
| Selected properties | `Pick<Product, "price">` <sup>TS 2.1</sup> | `{ price: number }` |
| All except one | `Omit<Product, "available">` <sup>TS 3.5</sup> | The name and price |
| Values for a set of keys | `Record<"tea" \| "coffee", number>` <sup>TS 2.1</sup> | Both keys required, both values numeric |
| Remove union members | `Exclude<keyof Product, "name">` <sup>TS 2.8</sup> | `"price" \| "available"` |
| Keep matching members | `Extract<string \| number, string>` <sup>TS 2.8</sup> | `string` |
| Remove `null` and `undefined` | `NonNullable<Price \| null>` <sup>TS 2.8</sup> | `number` |
| Parameter tuple | `Parameters<OnPrice>` <sup>TS 3.1</sup> | `[value: number]` |
| Return type | `ReturnType<OnPrice>` <sup>TS 2.8</sup> | `void` |
| Unwrap a promise | `Awaited<Promise<Product>>` <sup>TS 4.5</sup> | `Product` |

**Does `Omit` remove a property at runtime?** Assigning `product` to a
variable of type `Omit<Product, "available">` leaves the original
object intact. To create a copy without that property, use
[destructuring](../js/4-variables.md#destructuring) with object rest.

```typescript
const { available, ...summary } = product;
"available" in summary; // false
"available" in product; // true
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [7. Generics](./7-generics.md) · [Contents](./README.md#contents) · [9. Modules and declarations](./9-modules-and-declarations.md) →
