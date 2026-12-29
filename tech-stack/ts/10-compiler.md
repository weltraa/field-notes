<a id="readme-top"></a>

## The compiler

The TypeScript compiler (`tsc`) checks our code and can write
JavaScript, declaration files and source maps. We can also ask it
to check a project without writing any files.

### Build a project

Start in an empty directory with Node.js and npm installed.
Save [`shop.mts` and `main.mts`](./9-modules-and-declarations.md#a-two-file-program)
in a folder named `src`.

```shell
npm init -y
npm install --save-dev --save-exact typescript@7.1.2
npx tsc --version
```

Save this `tsconfig.json` <sup>TS 1.5</sup> beside `src`. It tells
`tsc` which files belong to the project and how to compile them.

```json
{
  "compilerOptions": {
    "strict": true,
    "target": "ES2022",
    "module": "NodeNext",
    "verbatimModuleSyntax": true,
    "rootDir": "src",
    "outDir": "dist",
    "declaration": true,
    "noEmitOnError": true
  },
  "include": ["src"]
}
```

```shell
npx tsc -p . --noEmit
npx tsc -p .
node dist/main.mjs  # 750
```

The first command checks the project. The second also writes
`.mjs` and `.d.mts` files under `dist`. The last command runs
the JavaScript.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Compiler options

**Which version are we choosing?** TypeScript 7.1 is the compiler
we use here. ES2022 is the JavaScript version we want it to emit.

| Option | What does it control? |
|---|---|
| `target` | Which JavaScript syntax to preserve or rewrite. Here we use `ES2022` <sup>TS 4.6</sup>. |
| `lib` <sup>TS 2.0</sup> | Which built-in API declarations are visible, such as `ES2022` or `DOM`. |
| `module` | How to interpret and emit modules. `NodeNext` <sup>TS 4.7</sup> follows Node.js module rules. |
| `moduleResolution` | How to find the file or declarations behind an import. Here `module` selects `NodeNext` resolution automatically. |
| `verbatimModuleSyntax` <sup>TS 5.0</sup> | Keep value imports and exports as written and erase type-only declarations. |
| `rootDir` and `outDir` | Which directory structure to reproduce and where to write the output. |
| `declaration` | Generate [declaration files](./9-modules-and-declarations.md#declaration-files) for consumers of the code. |
| `noEmitOnError` <sup>TS 1.4</sup> | Skip writing output if the compiler reports errors. |
| `erasableSyntaxOnly` <sup>TS 5.8</sup> | Flag constructs that need JavaScript generation, such as [enums](./1-type-system.md#when-typescript-generates-javascript) and [parameter properties](./6-objects-and-classes.md#inheritance). |

<details>
<summary><strong>Under the hood</strong> · Can a newer <code>lib</code> make an old runtime support a new method?</summary>

Suppose our code calls `items.at(-1)`. With `lib` set to
`["ES2022"]`, the checker knows that arrays have an `at()` method.
The generated code still calls `items.at(-1)`.

An older runtime that lacks this method needs an implementation,
often called a *polyfill*. Changing `lib` only changes what the
checker knows. Changing `target` can rewrite syntax, but it cannot
install an API.

</details>

**Which files get compiled?** `include` selects the initial files.
Imports can bring in others. Changing `rootDir` affects output paths
and leaves file selection to the project settings.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Strict checking

`strict` <sup>TS 2.3</sup> enables a family of checks. We can override
individual options. These examples show what each one catches.

| With this option enabled | What changes? |
|---|---|
| `noImplicitAny` | An untyped parameter with no type to infer needs an annotation. |
| `strictNullChecks` <sup>TS 2.0</sup> | A possible `undefined` result needs handling before we use it as a number. |
| `strictPropertyInitialization` <sup>TS 2.7</sup> | A required class field needs an initializer or a definite assignment. |
| `useUnknownInCatchVariables` <sup>TS 4.4</sup> | A caught value starts as `unknown`. We narrow it before reading `.message`. |

Two useful checks are **separate from `strict`**.

- `noUncheckedIndexedAccess` <sup>TS 4.1</sup> accounts for missing
  entries. For `const names: string[] = []`, the type of `names[0]`
  becomes `string | undefined`.
- `exactOptionalPropertyTypes` <sup>TS 4.4</sup> distinguishes a
  missing property from one set to `undefined`. Given `name?: string`,
  `{}` is valid and `{ name: undefined }` is an error.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Troubleshooting

| What do we need to check? | Command |
|---|---|
| Which compiler is running? | `npx tsc --version` |
| Which settings apply after inheritance? | `npx tsc -p . --showConfig` |
| Which files are in the project? | `npx tsc -p . --listFilesOnly` |
| Why did an import resolve to this path? | `npx tsc -p . --traceResolution --noEmit` |
| Can we check continuously while editing? | `npx tsc -p . --watch --noEmit` |

**Why does checking one file give different results?** Passing a
file directly bypasses the project settings. Since TS 6.0, `tsc`
reports an error if we do this beside a `tsconfig.json`. Use
`npx tsc -p .` for the project. For an intentional standalone check,
use `--ignoreConfig` <sup>TS 6.0</sup> and pass the options explicitly.

**Why does an old program still run after a failed build?**
`noEmitOnError` prevents new output. Files from an earlier build
can still be in `dist`. Check that the build succeeded before
running them.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [9. Modules and declarations](./9-modules-and-declarations.md) · [Contents](./README.md#contents)
