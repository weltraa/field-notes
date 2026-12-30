<a id='top'></a>

## Program structure

### Entry point

A **host** such as a browser or Node.js loads the source. The JavaScript
engine checks its syntax and executes the top-level code. JavaScript
requires no `main()` function.

| Source | How to run it |
|---|---|
| Browser script | `<script src="./hello.js"></script>` |
| Browser module | `<script type="module" src="./hello.js"></script>` |
| Node.js module | `node hello.mjs` |

Classic scripts on a page can share global bindings. A later independent
script can run even if an earlier one fails. Each [module](./16-modules.md)
<sup>ES6</sup> has its own scope. Its dependencies normally run first.

Modules use **strict mode** automatically. In a classic script, put
`"use strict";` first to enable it. Assigning to an undeclared name
then throws a `ReferenceError` instead of creating a global property.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Statements and blocks

A **declaration** introduces a name. An **expression** produces a value.
A **statement** performs an action or controls what runs next.

```js
const n = 3;

if (n > 0) {
  const square = n * n;
  console.log(square); // 9
}
```

The `if` statement tests the expression `n > 0`. Braces group a sequence
of statements and declarations into a **block**. The name `square` is
visible only inside that block.

ECMAScript defines the language. Browsers and Node.js provide
`console.log()` to display values. A standalone expression in a file
can produce a value silently.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Reading the grammar

In this simplified grammar, `|` separates alternatives, braces indicate
repetition and quoted symbols stand for literal tokens.

```ebnf
Script      ::= { Item }
Module      ::= { Item | ImportDeclaration | ExportDeclaration }
Block       ::= "{" { Item } "}"
Item        ::= Statement | Declaration
Declaration ::= LexicalDeclaration | ClassDeclaration | HoistableDeclaration
Statement   ::= Block | VariableStatement | EmptyStatement
              | ExpressionStatement | IfStatement | BreakableStatement
              | ContinueStatement | BreakStatement | ReturnStatement
              | LabelledStatement | ThrowStatement | TryStatement
              | DebuggerStatement | WithStatement
BreakableStatement ::= IterationStatement | SwitchStatement
```

- [`let` and `const`](./05-variables.md#declaration-and-initialization)
  introduce lexical declarations. The grammar classifies `var` as a
  variable statement.
- Hoistable declarations include ordinary functions, generators
  <sup>ES6</sup>, async functions <sup>ES2017</sup> and async generators
  <sup>ES2018</sup>.
- A lone `;` is an empty statement. In `if (ready);` it forms the entire
  body, so the next statement runs regardless of the condition.
- Context limits the grammar. A `return` needs a function body, and
  strict mode forbids the legacy `with` statement.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Automatic semicolon insertion

JavaScript can insert a semicolon at a line break, before `}` or at the
end of the source when the grammar requires it. A new line starting
with `(` or `[` can continue the previous expression.

```js
function label() {
  return
    "ready";
}

label(); // undefined
```

The line break makes this a bare `return;`. To split the expression
across lines, write `return (` on one line and close the parentheses
after the expression. A line break immediately after `throw` is a
`SyntaxError`.

A `//` comment runs to the end of the line. A `/* ... */` comment can
span several lines and cannot nest. Line breaks inside a block comment
still count for semicolon insertion.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

[Contents](./README.md#contents) ·
[02. Data types](./02-data-types.md) →
