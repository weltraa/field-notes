<a id="readme-top"></a>

## Modules and declarations

A [JavaScript module](../js/11-modules.md) can export values that
other files use at runtime. A TypeScript module can also export
types that other files use while checking their code.

### A two-file program

Save both files under `src/`. We use `.mts` <sup>TS 4.7</sup> to
make each file an ES module. The [compiler setup](./10-compiler.md)
in the next chapter builds this example.

```typescript
// src/shop.mts
export interface Order {
  price: number;
  quantity: number;
}

export function subtotal(order: Order): number {
  return order.price * order.quantity;
}
```

```typescript
// src/main.mts
import type { Order } from "./shop.mjs";
import { subtotal } from "./shop.mjs";

const tea: Order = { price: 250, quantity: 3 };
console.log(subtotal(tea)); // 750
```

**Why write `.mjs` when the file on disk is `.mts`?** The path
names the file Node.js will load after compilation. With `NodeNext`
<sup>TS 4.7</sup>, TypeScript can follow that path to `shop.mts`
while checking the source. The generated `main.mjs` will find
`shop.mjs` beside it.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Type-only imports and exports

Use `import type` and `export type` <sup>TS 3.8</sup> when a name
is needed only for type checking. These declarations disappear
from the JavaScript output.

| What do we need? | Syntax |
|---|---|
| A type | `import type { Order } from "./shop.mjs";` |
| A function we can call | `import { subtotal } from "./shop.mjs";` |
| Both in one statement <sup>TS 4.5</sup> | `import { type Order, subtotal } from "./shop.mjs";` |
| Re-export a type | `export type { Order } from "./shop.mjs";` |
| Run a module for its side effects | `import "./shop.mjs";` |

A class can serve both roles. If we import `Timer` with `import type`,
we can write `let clock: Timer`. To call `new Timer()` we need its
constructor, so we use a value import.

<details>
<summary><strong>Under the hood</strong> · Which import actually loads the shop?</summary>

Here is the JavaScript generated for `main.mts`.

```javascript
import { subtotal } from "./shop.mjs";
const tea = { price: 250, quantity: 3 };
console.log(subtotal(tea)); // 750
```

Only the import of `subtotal` remains. If the shop also ran startup
code, a file with just `import type { Order }` would never trigger
it. An explicit side-effect import makes that dependency visible.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Declaration files

A *declaration file* describes the names and types that another
file provides. It contains no implementation. With `declaration`
enabled, the compiler can generate this companion to `shop.mjs`.

```typescript
// dist/shop.d.mts
export interface Order {
    price: number;
    quantity: number;
}
export declare function subtotal(order: Order): number;
```

| Source | JavaScript | Declarations |
|---|---|---|
| `shop.ts` | `shop.js` | `shop.d.ts` |
| `shop.mts` <sup>TS 4.7</sup> | `shop.mjs` | `shop.d.mts` |
| `shop.cts` <sup>TS 4.7</sup> | `shop.cjs` | `shop.d.cts` |

**What does `declare` do?** An *ambient declaration* tells the
checker that a value exists elsewhere. For example, a page might
define a global setting before loading our script.

```typescript
// src/globals.d.ts
declare const SHOP_NAME: string;
```

Include the file in the project. Without a top-level import or export,
this declaration file describes a global name. The page must still
supply the value. Otherwise, reading `SHOP_NAME` throws a `ReferenceError`.

Many packages include their own declarations. For a package that
ships only JavaScript, look for a matching `@types` package before
writing declarations by hand.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Declaration merging

Two interfaces with the same name in the same scope contribute to
one type. We can try this in a separate file.

```typescript
// src/settings.mts
interface Settings {
  currency: string;
}

interface Settings {
  decimals: number;
}

const settings: Settings = { currency: "MXN", decimals: 2 };
// const partial: Settings = { currency: "MXN" }; // Error: decimals is missing
```

Both properties are required. Repeating a data property with a
different type causes an error. A [type alias](./3-type-composition.md#type-aliases-and-interfaces)
also rejects a second definition with the same name.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [8. Type manipulation](./8-type-manipulation.md) · [Contents](./README.md#contents) · [10. The compiler](./10-compiler.md) →
