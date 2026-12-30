<a id='top'></a>

## Modules

A [JavaScript module](../js/16-modules.md) exposes runtime values.
TypeScript also lets a module export types for the checker.

### A two-file program

Save both files in `src/` and use the
[compiler setup](./20-compiler.md#build-a-project). The `.mts` extension
<sup>TS 4.7</sup> explicitly marks a TypeScript file as an ES module.

**`src/point.mts`**

```ts
export interface Point {
  x: number;
  y: number;
}

export function shift(p: Point, dx: number): Point {
  return { x: p.x + dx, y: p.y };
}
```

**`src/main.mts`**

```ts
import type { Point } from "./point.mjs";
import { shift } from "./point.mjs";

const p: Point = { x: 1, y: 2 };
console.log(shift(p, 3).x); // 4
```

The import path names the file Node.js will load. With `NodeNext`
<sup>TS 4.7</sup>, TypeScript resolves `"./point.mjs"` to `point.mts`
while checking the source. After compilation, `dist/main.mjs` finds
`point.mjs` in the same directory.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Type-only imports and exports

Use `import type` and `export type` <sup>TS 3.8</sup> for names used
only during checking. An inline `type` modifier <sup>TS 4.5</sup>
lets one declaration mix types and values.

| Purpose | Syntax |
|---|---|
| Type | `import type { Point } from "./point.mjs";` |
| Value | `import { shift } from "./point.mjs";` |
| Both | `import { type Point, shift } from "./point.mjs";` |
| Re-export a type | `export type { Point } from "./point.mjs";` |
| Side effects only | `import "./point.mjs";` |

A class has both roles. With `import type { Box }` we can annotate
a variable as `Box`. To call `new Box()` or write `extends Box`, we
need the constructor, so we import it as a value.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### What runs at startup

With `verbatimModuleSyntax` <sup>TS 5.0</sup>, the compiler erases
type-only declarations and keeps value imports. Here is the JavaScript
emitted for `main.mts`.

```js
import { shift } from "./point.mjs";
const p = { x: 1, y: 2 };
console.log(shift(p, 3).x); // 4
```

An `import type` alone never loads the module at runtime. If all
the names in a regular import use inline `type` modifiers, the
compiler can leave `import {} from "./point.mjs";`. That empty
import still loads the module. Use a side-effect import when running
the module is the goal.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [17. Utility types](./17-utility-types.md) ·
[Contents](./README.md#contents) ·
[19. Declaration files](./19-declaration-files.md) →
