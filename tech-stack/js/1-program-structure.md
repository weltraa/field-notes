<a id="readme-top"></a>

## Program structure

> **ES6+** means [ES6 (2015)](https://262.ecma-international.org/6.0/) and
> [later editions](https://262.ecma-international.org/13.0/#sec-intro).
> Superscripts show when a feature entered the standard. For example,
> `const` <sup>ES6</sup> dates to 2015. We mark features where we explain them
> and omit repeated labels in later examples.

### Entry point

The host, such as a browser or Node.js, loads the source. The engine
checks its syntax before executing it. We can run the file directly
without a separate build step or a `main()` function.

| Where do we start? | How do we load the file? |
|---|---|
| Browser, classic script | `<script src="./hello.js"></script>` |
| Browser, module | `<script type="module" src="./hello.js"></script>` |
| Node.js, module | `node hello.mjs` |

A **script** can share global variables with other scripts on the page.
If one script fails, a later independent script can still run.

A **module** <sup>ES6</sup> has its own scope. Its dependencies normally run before
its body. See [Modules](./11-modules.md) for a two-file example.

Modules use **strict mode** automatically. It turns mistakes such as
assigning to an undeclared variable into errors. To enable it in a
classic script, put `"use strict";` before the first statement.

<details>
<summary><strong>Under the hood</strong> · Who compiles our JavaScript?</summary>

When we run `node hello.mjs`, Node's JavaScript engine, V8, handles
compilation for us. It can translate a function into *bytecode*, a
set of instructions its interpreter can execute.

If we call the function often, V8 can use what it has learned about
the inputs to generate faster machine code. Other engines can take
different routes to the same result. See [how V8 runs code](https://v8.dev/blog/maglev).

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Statements and blocks

A **statement** performs an action or controls which code runs next.
An **expression** produces a value. A **declaration** introduces a name
in a scope.

```javascript
const price = 5;
const quantity = 2;

if (quantity > 0) {
  const total = price * quantity;
  console.log(total); // 10
}
```

Here, `price * quantity` is an expression, `const` <sup>ES6</sup> introduces a
declaration and `if` is a statement. The braces group the declaration
and the call into a **block**. We can use `total` only inside it.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading the grammar

```ebnf
Script ::= { Statement | Declaration }
Block  ::= "{" { Statement | Declaration } "}"
```

#### Statements

```ebnf
Statement ::= Block
            | VariableStatement
            | EmptyStatement
            | ExpressionStatement
            | IfStatement
            | BreakableStatement
            | ContinueStatement
            | BreakStatement
            | ReturnStatement
            | WithStatement
            | LabelledStatement
            | ThrowStatement
            | TryStatement
            | DebuggerStatement

BreakableStatement ::= IterationStatement | SwitchStatement
```

A lone `;` is an empty statement. In `if (ready);` the semicolon
is the entire body. The next statement runs regardless of `ready`.
The legacy `with` statement is forbidden in strict mode.

#### Declarations

```ebnf
Declaration ::= HoistableDeclaration
              | ClassDeclaration
              | LexicalDeclaration

HoistableDeclaration ::= FunctionDeclaration
                       | GeneratorDeclaration
                       | AsyncFunctionDeclaration
                       | AsyncGeneratorDeclaration
```

- Classes, generators and lexical declarations <sup>ES6</sup>
- Async functions <sup>ES2017</sup>
- Async generators <sup>ES2018</sup>

We use `let` and `const` in lexical declarations. A `var` declaration
appears under `VariableStatement` in the grammar. All three introduce
[variables](./4-variables.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Comments

```javascript
// A single-line comment ends at the next line break.

/* A multi-line comment
   ends at the first closing delimiter. */
```

Block comments cannot nest. Line breaks still matter when the parser
ignores a comment, including line breaks inside `/* ... */`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Automatic semicolon insertion

A line break can end a statement, but it can also continue one.
In particular, keep the value on the same line as `return`.

```javascript
function label() {
  return
    "ready";
}

label(); // undefined
```

JavaScript reads the first line as `return;`. To return a long
expression, open a parenthesis on the same line as `return` and
close it after the expression.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

[Contents](./README.md#contents) · [2. Data types](./2-data-types.md) →
