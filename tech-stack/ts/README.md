# TypeScript quick reference

This guide builds on the [JavaScript quick reference](../js/README.md).
We focus on what TypeScript can check, what it infers and which parts
of our code survive compilation.

The examples use [TypeScript 7.1.2](https://github.com/microsoft/TypeScript/releases/tag/v7.1.2)
with `strict: true` and `target: "ES2022"`. A superscript marks the
release that introduced a feature. For example, [`satisfies`](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-9.html#the-satisfies-operator) <sup>TS 4.9</sup>
works in TypeScript 4.9 and later. We label features where we explain
them and leave basic syntax unmarked. For JavaScript features, the
label dates TypeScript support. For instance, `#private` fields
arrived in the compiler in TS 3.8 and in the
[JavaScript standard](../js/8-classes.md#fields-and-methods) in ES2022.

## Contents

| Chapter | Quick lookup |
|---|---|
| 1. [The type system](./1-type-system.md) | [Structural typing](./1-type-system.md#what-gets-checked) · [Erasure](./1-type-system.md#types-and-values) · [`as` and `satisfies`](./1-type-system.md#annotations-assertions-and-checks) · [Enums](./1-type-system.md#when-typescript-generates-javascript) |
| 2. [Types and inference](./2-types-and-inference.md) | [Inference](./2-types-and-inference.md#annotations-and-inference) · [`as const`](./2-types-and-inference.md#literal-types-and-widening) · [Tuples](./2-types-and-inference.md#arrays-and-tuples) · [`unknown`, `any`, `void`, `never`](./2-types-and-inference.md#special-types) |
| 3. [Type composition](./3-type-composition.md) | [`type` and `interface`](./3-type-composition.md#type-aliases-and-interfaces) · [Optional properties](./3-type-composition.md#optional-and-readonly-properties) · [Unions and intersections](./3-type-composition.md#unions-and-intersections) |
| 4. [Narrowing](./4-narrowing.md) | [Guards](./4-narrowing.md#type-guards) · [Predicates](./4-narrowing.md#type-predicates) · [Discriminated unions](./4-narrowing.md#discriminated-unions) · [Exhaustiveness](./4-narrowing.md#exhaustiveness) |
| 5. [Functions](./5-functions.md) | [Parameters](./5-functions.md#parameters) · [Callbacks](./5-functions.md#callbacks) · [Overloads](./5-functions.md#overloads) · [`this`](./5-functions.md#typing-this) · [Promises](./5-functions.md#async-functions) |
| 6. [Objects and classes](./6-objects-and-classes.md) | [Excess properties](./6-objects-and-classes.md#structural-typing) · [`readonly`](./6-objects-and-classes.md#readonly-properties) · [`private` and `#`](./6-objects-and-classes.md#class-members) · [Inheritance](./6-objects-and-classes.md#inheritance) |
| 7. [Generics](./7-generics.md) | [Type parameters](./7-generics.md#type-parameters-and-inference) · [Constraints](./7-generics.md#constraints) · [Defaults](./7-generics.md#default-type-arguments) · [`const` parameters](./7-generics.md#const-type-parameters) |
| 8. [Type manipulation](./8-type-manipulation.md) | [`typeof`](./8-type-manipulation.md#types-from-values) · [`keyof`](./8-type-manipulation.md#keys-and-indexed-access) · [Mapped types](./8-type-manipulation.md#mapped-types) · [`infer`](./8-type-manipulation.md#conditional-types-and-infer) · [Utility types](./8-type-manipulation.md#utility-types) |
| 9. [Modules and declarations](./9-modules-and-declarations.md) | [Imports](./9-modules-and-declarations.md#type-only-imports-and-exports) · [Declaration files](./9-modules-and-declarations.md#declaration-files) · [Merging](./9-modules-and-declarations.md#declaration-merging) |
| 10. [The compiler](./10-compiler.md) | [Setup](./10-compiler.md#build-a-project) · [`tsconfig.json`](./10-compiler.md#compiler-options) · [Strict checks](./10-compiler.md#strict-checking) · [Troubleshooting](./10-compiler.md#troubleshooting) |

## Trying the examples

For chapters 1–8, paste the TypeScript blocks in order into a fresh
`src/example.mts` for each chapter. Use the [project setup](./10-compiler.md#build-a-project)
to check them with `npx tsc -p . --noEmit`. The JavaScript blocks
show the compiler's output. Chapters 9 and 10 share a two-file program.

- Hover over a name in your editor to see its inferred type.
- Uncomment one line marked `// Error` at a time to see the diagnostic.
- A comment such as `// 750` shows the value of an expression. Use
  `console.log()` if you want the program to print it.
- Open **Under the hood** for a short explanation of a surprising result.

## Further reading

- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html) explains the type system.
- [TypeScript releases](https://github.com/microsoft/TypeScript/releases) track changes by version.
- [TSConfig reference](https://www.typescriptlang.org/tsconfig/) documents the compiler options.
- [TypeScript Playground](https://www.typescriptlang.org/play) lets us compare TypeScript with the emitted JavaScript.
