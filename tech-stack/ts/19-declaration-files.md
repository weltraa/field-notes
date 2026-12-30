<a id='top'></a>

## Declaration files

A **declaration file** describes the types and values that existing
code provides. TypeScript reads the file while checking a program.
The runtime loads the implementation separately.

### Generating declarations

Set `declaration` to `true` in [`tsconfig.json`](./20-compiler.md).
The compiler writes the public API of each module beside its JavaScript
output. For the [two-file program](./18-modules.md#a-two-file-program),
the resulting declaration for `point.mts` is short.

**`dist/point.d.mts`**

```ts
export interface Point {
    x: number;
    y: number;
}
export declare function shift(p: Point, dx: number): Point;
```

A consumer can check a call to `shift` using its signature. The body
stays in `point.mjs`. Use `--declaration --emitDeclarationOnly` if
another tool already produces the JavaScript.

| Source | JavaScript | Declaration |
|---|---|---|
| `point.ts` | `point.js` | `point.d.ts` |
| `point.mts` <sup>TS 4.7</sup> | `point.mjs` | `point.d.mts` |
| `point.cts` <sup>TS 4.7</sup> | `point.cjs` | `point.d.cts` |

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Ambient declarations

An **ambient declaration** uses `declare` to tell the checker about
a value supplied elsewhere. Suppose a web page sets a global name
before loading a script.

**`src/globals.d.ts`**

```ts
declare const BUILD_ID: string;
```

Include the file in the project. A script declaration file with no
top-level imports or exports contributes names to the global scope.
The declaration creates no value. If the page never defines `BUILD_ID`,
reading it throws a `ReferenceError`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Extending existing types

A declaration file with a top-level import or export has its own
module scope. Use `declare global` inside it to extend a global type.
For example, in a browser project with the DOM library enabled, we can
describe an optional property on `window`.

**`src/window.d.ts`**

```ts
export {};

declare global {
  interface Window {
    buildId?: string;
  }
}
```

[Declaration merging](./07-interfaces.md#declaration-merging) adds
`buildId` to the existing `Window` interface. Reading `window.buildId`
has type `string | undefined`. The page still supplies the property.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Finding package types

Many packages ship their own declaration files. For a package that
ships only JavaScript, check for a matching `@types` package before
writing declarations by hand. Use `tsc --traceResolution` to see
which file an import resolves to.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [18. Modules](./18-modules.md) ·
[Contents](./README.md#contents) ·
[20. Compiler](./20-compiler.md) →
