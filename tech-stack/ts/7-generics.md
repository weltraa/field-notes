<a id="readme-top"></a>

## Generics

A *generic* <sup>TS 0.9</sup> lets us express a relationship between
types. If we pick the first item in a list, its type depends on what
the list contains.

### Type parameters and inference

```typescript
function first<T>(items: readonly T[]): T | undefined {
  return items[0];
}

const drink = first(["tea", "coffee"]); // string | undefined
const price = first([5, 8]);            // number | undefined
const empty = first<number>([]);        // number | undefined
```

- `T` is a **type parameter**. We choose its name when we define the
  function. `Item` would work just as well.
- `readonly T[]` <sup>TS 3.4</sup> lets the function read elements of
  type `T`. The array may be empty, so we include `undefined` in the
  return type.
- TypeScript **infers** `T` from the first two calls. For the empty
  list, we supply `number` as the **type argument** ourselves.

<details>
<summary><strong>Under the hood</strong> · How does <code>map()</code> know the result is an array of numbers?</summary>

Here is a simplified signature for [`map()`](../js/7-collections.md#operations).
We can use two type parameters because the callback may change the
element type.

```typescript
interface List<Input> {
  map<Output>(callback: (item: Input) => Output): Output[];
}

const lengths = ["tea", "coffee"].map(item => item.length);
lengths; // [3, 6]
```

In this call, the array supplies `string` for `Input`. That tells
TypeScript that `item.length` is a `number`, so it infers `number`
for `Output`. The result has type `Output[]`, here `number[]`.

**Does each type get its own function?** The compiler
[erases](./1-type-system.md#types-and-values) type parameters.
Both `first(["tea"])` and `first<number>([5])` call the same
JavaScript function.

```javascript
function first(items) {
    return items[0];
}
```

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Constraints

**What if we need a particular property?** A *constraint* limits the
types we can pass. Read `T extends { id: number }` as “each item must
have a numeric `id`”.

```typescript
function findById<T extends { id: number }>(
  rows: readonly T[],
  id: number
): T | undefined {
  return rows.find(row => row.id === id);
}

const drinks = [{ id: 1, name: "tea" }];
const match = findById(drinks, 1);

match?.name; // "tea"
// findById(["tea"], 1); // Error: a string has no numeric id.
```

The constraint lets us read `row.id` inside the function. Returning
`T` keeps the caller's other properties, including `name`.

**Could we return `{ id: 0 }` for a missing row?** A caller might
also require `name`. The constraint only describes the minimum
requirements. Returning `undefined` lets the caller handle the missing row.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Default type arguments

A *generic type alias* <sup>TS 1.6</sup> can describe many objects
with the same structure. A default type argument <sup>TS 2.3</sup>
lets us omit the most common choice.

```typescript
type Page<T = string> = {
  items: T[];
  total: number;
};

const names: Page = { items: ["tea"], total: 1 };
const prices: Page<number> = { items: [5], total: 1 };
```

Here `Page` means `Page<string>`. The default chooses the type of
each item. We still supply the values ourselves.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Const type parameters

A `const` type parameter <sup>TS 5.0</sup> lets us preserve the exact
values and positions of an array literal passed directly to a function.

```typescript
function menu<const T extends readonly string[]>(items: T): T {
  return items;
}

const daily = menu(["tea", "coffee"]); // readonly ["tea", "coffee"]
const options = ["tea", "coffee"];     // string[]
const saved = menu(options);           // string[]
```

**Why did we lose the names in `saved`?** TypeScript had already
inferred `string[]` for `options`. To keep the literal types in a
separate variable, use `as const` <sup>TS 3.4</sup> when creating it.
Both forms affect type checking. The array stays mutable at runtime.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [6. Objects and classes](./6-objects-and-classes.md) · [Contents](./README.md#contents) · [8. Type manipulation](./8-type-manipulation.md) →
