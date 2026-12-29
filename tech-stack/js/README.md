# JavaScript quick reference

Start with [a one-line program](./1-program-structure.md) or jump
straight to a topic. The examples use modern JavaScript. The
command-line examples use Node.js.

## Contents

| Chapter | Quick lookup |
|---|---|
| 1. [Program structure](./1-program-structure.md) | [Entry point](./1-program-structure.md#entry-point) · [Blocks](./1-program-structure.md#statements-and-blocks) · [Grammar](./1-program-structure.md#reading-the-grammar) · [Semicolons](./1-program-structure.md#automatic-semicolon-insertion) |
| 2. [Data types](./2-data-types.md) | [Numbers](./2-data-types.md#the-number-type) · [BigInt](./2-data-types.md#the-bigint-type) · [Strings](./2-data-types.md#the-string-type) · [Symbols](./2-data-types.md#the-symbol-type) · [Objects](./2-data-types.md#the-object-type) |
| 3. [Expressions and operators](./3-expressions.md) | [Arithmetic](./3-expressions.md#arithmetic) · [Equality](./3-expressions.md#comparison-and-equality) · [Short-circuiting](./3-expressions.md#truthiness-and-short-circuiting) · [Precedence](./3-expressions.md#precedence-and-associativity) |
| 4. [Variables](./4-variables.md) | [`const`, `let`, `var`](./4-variables.md#declaration-and-initialization) · [Scope](./4-variables.md#scope-and-lifetime) · [Destructuring](./4-variables.md#destructuring) |
| 5. [Control flow](./5-control-flow.md) | [Conditions](./5-control-flow.md#if-else-keywords) · [Loops](./5-control-flow.md#iteration-statements) · [Labels](./5-control-flow.md#nested-loops-and-labels) · [`return`](./5-control-flow.md#return-keyword) |
| 6. [Functions](./6-functions.md) | [Arrows](./6-functions.md#function-expressions-and-arrows) · [Arguments](./6-functions.md#passing-arguments-by-value) · [Closures](./6-functions.md#closures) · [`this`](./6-functions.md#methods-and-this) |
| 7. [Collections](./7-collections.md) | [Array methods](./7-collections.md#operations) · [Maps and sets](./7-collections.md#maps-and-sets) · [Generators](./7-collections.md#iterators-and-generators) |
| 8. [Classes](./8-classes.md) | [Constructors](./8-classes.md#constructors-and-instances) · [Fields and methods](./8-classes.md#fields-and-methods) · [Inheritance](./8-classes.md#inheritance) |
| 9. [Errors](./9-errors.md) | [Error types](./9-errors.md#recognizing-an-error) · [`throw`](./9-errors.md#throwing-an-error) · [`try`, `catch`, `finally`](./9-errors.md#handling-an-error) |
| 10. [Asynchronous code](./10-asynchronous-code.md) | [Execution order](./10-asynchronous-code.md#which-runs-first) · [Promises](./10-asynchronous-code.md#promises) · [`async` and `await`](./10-asynchronous-code.md#async-and-await) · [Concurrency](./10-asynchronous-code.md#one-at-a-time-or-together) |
| 11. [Modules](./11-modules.md) | [Two-file program](./11-modules.md#a-two-file-program) · [Imports and exports](./11-modules.md#import-and-export-forms) · [Dynamic imports](./11-modules.md#loading-on-demand) |
| 12. [Input and output](./12-input-and-output.md) | [Chunks and EOF](./12-input-and-output.md#reading-chunks) · [Lines](./12-input-and-output.md#reading-lines) · [Writing output](./12-input-and-output.md#writing-output) |
| 13. [Common built-ins](./13-built-ins.md) | [Object methods](./13-built-ins.md#working-with-objects) · [JSON](./13-built-ins.md#json) · [Regular expressions](./13-built-ins.md#text-and-regular-expressions) · [Rounding](./13-built-ins.md#rounding-and-bounds) · [Dates](./13-built-ins.md#dates-and-times) |

## Running the examples

A comment such as `// 12` shows the expected value. An expression by
itself produces a value silently in a file. Use `console.log()` to
print it.

Start each chapter with a fresh file or console. Examples that reuse
a name depend on the earlier definition in that chapter. For `import`
or top-level `await`, save the code in a module such as `main.mjs`
and run `node main.mjs`.

## Further reading

- [MDN JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide) explains the language with examples.
- [MDN JavaScript Reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference) lists syntax, methods and parameters.
- [ECMAScript specification](https://tc39.es/ecma262/) defines the language rules.
- Node.js documents [modules](https://nodejs.org/api/esm.html), [streams](https://nodejs.org/api/stream.html) and [line-by-line input](https://nodejs.org/api/readline.html).
