<a id='top'></a>

## Compiler

The TypeScript compiler (`tsc`) checks a project and can emit
JavaScript, [declaration files](./19-declaration-files.md) and source
maps. Use `--noEmit` to run just the checks.

### Build a project

Start in an empty directory with Node.js and npm installed. Save
[`point.mts` and `main.mts`](./18-modules.md#a-two-file-program)
under `src/`. Install the compiler locally to pin the project version.

```sh
npm init -y
npm install --save-dev --save-exact typescript@7.1.2
npx tsc --version
```

Save `tsconfig.json` <sup>TS 1.5</sup> beside the `src/` directory.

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

Run these commands from the project directory.

```sh
npx tsc -p . --noEmit
npx tsc -p .
node dist/main.mjs  # 4
```

The first command checks the project. The second also writes `.mjs`
and `.d.mts` files to `dist/`. The last runs the emitted JavaScript.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Compiler options

TypeScript 7.1.2 is the compiler version. `ES2022` is the JavaScript
target. The [TSConfig reference][config] lists the available options.

<table>
  <thead>
    <tr>
      <th>Option</th>
      <th>What it controls</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>target</code></td>
      <td>
        Which JavaScript syntax to preserve or rewrite. This project
        uses <code>ES2022</code> <sup>TS 4.6</sup>.
      </td>
    </tr>
    <tr>
      <td><code>lib</code> <sup>TS 2.0</sup></td>
      <td>
        Which built-in API declarations are available, such as
        <code>ES2022</code> or <code>DOM</code>.
      </td>
    </tr>
    <tr>
      <td><code>module</code></td>
      <td>
        How to interpret and emit modules.
        <code>NodeNext</code> <sup>TS 4.7</sup> follows Node.js rules.
      </td>
    </tr>
    <tr>
      <td><code>moduleResolution</code></td>
      <td>
        How to find source and declaration files for imports.
        Setting <code>module</code> to <code>NodeNext</code> selects
        the corresponding resolution strategy.
      </td>
    </tr>
    <tr>
      <td><code>verbatimModuleSyntax</code> <sup>TS 5.0</sup></td>
      <td>
        Preserve value imports and exports and erase those marked
        with <code>type</code>.
      </td>
    </tr>
    <tr>
      <td><code>rootDir</code> and <code>outDir</code></td>
      <td>
        Which directory structure to reproduce and where to write
        the output.
      </td>
    </tr>
    <tr>
      <td><code>declaration</code></td>
      <td>Write declaration files for consumers of the code.</td>
    </tr>
    <tr>
      <td><code>noEmitOnError</code> <sup>TS 1.4</sup></td>
      <td>Skip writing output when the compiler reports errors.</td>
    </tr>
    <tr>
      <td><code>erasableSyntaxOnly</code> <sup>TS 5.8</sup></td>
      <td>
        Reject constructs that require JavaScript generation, such
        as <a href='./10-enums.md'>enums</a> and
        <a href='./12-classes.md#parameter-properties'>parameter properties</a>.
      </td>
    </tr>
  </tbody>
</table>

The top-level `include` selects the initial files. Imports can bring
others into the project. Changing `rootDir` affects the output layout.

Adding `ES2022` to `lib` lets the checker recognize `items.at(-1)`.
The emitted code still calls `at`. A runtime missing that method
needs an implementation, often called a *polyfill*.

[config]: https://www.typescriptlang.org/tsconfig/

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Strict checking

`strict` <sup>TS 2.3</sup> enables a family of checks. We can override
individual options. Here are four common ones.

| Option | What the checker catches |
|---|---|
| `noImplicitAny` | An untyped parameter that would default to `any`. |
| `strictNullChecks` | Using a possibly absent value as a number. |
| `strictPropertyInitialization` | A required field left uninitialized. |
| `useUnknownInCatchVariables` | Reading `error.message` before narrowing. |

Two additional options work independently of `strict`.

- `noUncheckedIndexedAccess` <sup>TS 4.1</sup> accounts for missing
  entries. Reading `nums[i]` from a `number[]` with a numeric index
  gives `number | undefined`.
- `exactOptionalPropertyTypes` <sup>TS 4.4</sup> distinguishes
  [omission from `undefined`](./05-object-types.md#optional-properties).
  Given `name?: string`, `{}` is valid and `{ name: undefined }` fails.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Troubleshooting

| Goal | Command |
|---|---|
| Check the compiler version | `npx tsc --version` |
| Inspect the effective configuration | `npx tsc -p . --showConfig` |
| List project files | `npx tsc -p . --listFilesOnly` |
| Trace import resolution | `npx tsc -p . --traceResolution --noEmit` |
| Check continuously | `npx tsc -p . --watch --noEmit` |

**Checking one file.** Passing a file directly bypasses project settings.
Since TS 6.0, `tsc` reports an error if a `tsconfig.json` is present in
the working directory. Use `-p .` for the project. For a standalone
check, use `--ignoreConfig` <sup>TS 6.0</sup> and supply the options.

**Stale output.** `noEmitOnError` prevents a failed build from writing
new files. An earlier build can still be in `dist/`. Use
`npx tsc -p . && node dist/main.mjs` to run only after a successful build.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [19. Declaration files](./19-declaration-files.md) ·
[Contents](./README.md#contents)
