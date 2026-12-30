<a id='top'></a>

## Modules

An ECMAScript **module** <sup>ES6</sup> has its own top-level scope
and runs in strict mode. Use `export` to expose names and `import`
to access them from another module.

### Exports and live bindings

A module can have several named exports and at most one default
export. Save these files together and run `node main.mjs`.

**`counter.mjs`**

```js
export let count = 0;

export default function increment() {
  count++;
}
```

**`main.mjs`**

```js
import next, { count } from "./counter.mjs";

console.log(count); // 0
next();
console.log(count); // 1
```

The importer chooses a local name for the default export. A named
import uses the exported name unless we give it an alias.

An import is a **live binding**. The importer sees changes made by
the exporting module and cannot reassign the imported name.
[Destructuring](./05-variables.md#destructuring) a module namespace
reads each selected value once.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Import and export forms

Each row uses `counter.mjs` independently.

| Purpose | Syntax |
|---|---|
| Default import | `import next from "./counter.mjs";` |
| Named import | `import { count } from "./counter.mjs";` |
| Local alias | `import { count as n } from "./counter.mjs";` |
| Namespace | `import * as counter from "./counter.mjs";` |
| Side effects only | `import "./counter.mjs";` |
| Re-export | `export { default as next, count } from "./counter.mjs";` |

The namespace exposes `counter.count` and `counter.default`.
Imports that resolve to the same module in one environment normally
share its instance and state.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Loading on demand

Static imports belong at the top level. The host resolves and links
them before the importing module runs. A missing module or missing
named export can prevent the program from starting.

Dynamic `import()` <sup>ES2020</sup> can run inside a function or
condition. It returns a [promise](./15-asynchronous-code.md#promises)
for the module namespace. A load failure rejects that promise.

```js
const counter = await import("./counter.mjs");
counter.default();
console.log(counter.count); // 1 in a fresh process
```

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Resolving module names

- **Relative paths** such as `"./counter.mjs"` start at the importing
  module's location. Include the file extension in browsers and Node.js.
- **Node.js** recognizes `.mjs` as an ES module. The `node:` prefix
  selects a built-in module, such as `node:readline`. Bare names often
  refer to installed packages.
- **Browsers** can resolve bare names using an import map. Serve the
  files over HTTP and load the entry point with
  `<script type="module" src="./main.mjs"></script>`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [15. Asynchronous code](./15-asynchronous-code.md) ·
[Contents](./README.md#contents) ·
[17. Standard built-ins](./17-standard-built-ins.md) →
