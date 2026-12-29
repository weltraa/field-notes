<a id="readme-top"></a>

## Modules

A *module* <sup>ES6</sup> keeps its own variables and exposes selected names with
`export`. Another module uses `import` to access them.

### A two-file program

Save both files in the same directory. In Node.js, the `.mjs`
extension selects the JavaScript module format.

**`shop.mjs`** keeps prices in cents. The function is the *default
export*. The counter is a *named export*.

```javascript
export let orders = 0;

export default function subtotal(price, quantity) {
  orders++;
  return price * quantity;
}
```

**`main.mjs`** starts the program. We choose the local name `total`
for the default export and import `orders` by its exported name.

```javascript
import total, { orders } from "./shop.mjs";

console.log(orders);        // 0
console.log(total(250, 3)); // 750
console.log(orders);        // 1
```

Run `node main.mjs`. JavaScript loads and links the modules before
running their bodies. Here `shop.mjs` runs first, so the counter is
ready when `main.mjs` reads it.

**Why did `orders` change?** An import is a *live binding* <sup>ES6</sup>. When
`shop.mjs` updates the counter, `main.mjs` sees the new value. An
importer cannot reassign the imported name.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Import and export forms

A module can have many named exports and at most one default export.
Each row shows a static import or export <sup>ES6</sup> using `shop.mjs`.

| What do we need? | Syntax |
|---|---|
| Default export | `import total from "./shop.mjs";` |
| Named export | `import { orders } from "./shop.mjs";` |
| Local alias | `import { orders as count } from "./shop.mjs";` |
| All exports under one name | `import * as shop from "./shop.mjs";` |
| Run the module for its side effects | `import "./shop.mjs";` |
| Re-export from another module | `export { default as total, orders } from "./shop.mjs";` |

With the namespace form, use `shop.orders` and `shop.default(250, 3)`.
Importing the same module again in the same environment normally
reuses the existing instance and its state.

<details>
<summary><strong>Under the hood</strong> · Is a named import a form of destructuring?</summary>

Try adding this to the end of `main.mjs`, where the named import
`orders` already reads `1`.

```javascript
import * as shop from "./shop.mjs";

const { orders: before } = shop;
total(250, 1);

before;      // 1
orders;      // 2
shop.orders; // 2
```

[Destructuring](./4-variables.md#destructuring) reads the current
number once. The named import `orders` and the property `shop.orders`
both read the counter that `shop.mjs` keeps updating.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Loading on demand

A static `import` declaration belongs at the top level of a module.
Dynamic `import()` <sup>ES2020</sup> can run inside a function or condition.
It returns a [promise](./10-asynchronous-code.md#promises) for the
module's exports.

Inside `quote`, `async` and `await` <sup>ES2017</sup> let us wait for the
module. The final call uses top-level `await` <sup>ES2022</sup>.

```javascript
async function quote(price, quantity) {
  const { default: total } = await import("./shop.mjs");
  return total(price, quantity);
}

console.log(await quote(250, 2)); // 500
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Finding a module

- A relative path such as `"./shop.mjs"` starts at the importing
  file's directory. Include the file extension in browsers and Node.js.
- Node.js provides built-in modules such as [`node:readline`](./12-input-and-output.md#reading-lines).
  A package name such as `"some-package"` usually refers to an installed
  dependency. Browsers need a mapping to resolve a bare package name.
- In a browser, serve the files over HTTP and load the entry point with
  `<script type="module" src="./main.mjs"></script>`.

If a static import points to a missing file or names a missing export,
the importing module cannot start. Check the path, spelling and braces
around named imports.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [10. Asynchronous code](./10-asynchronous-code.md) · [Contents](./README.md#contents) · [12. Input and output](./12-input-and-output.md) →
