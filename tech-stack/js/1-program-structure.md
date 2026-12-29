## Program structure

A JavaScript *program* consists of a 
**sequence of zero or more statements and declarations**. 
Statements and declarations may span multiple lines, and a single line may 
contain multiple statements or declarations. The source text may also contain 
comments, white spaces, and line terminators. 

```ebnf
Script :
  (Statement | Declaration)*
```

- A **statement** represents a unit of execution, such as 
  **performing an action** or **controlling** the **flow** of execution.
- A **declaration** introduces bindings into a scope, such as variables, 
  functions, and classes.
- An **expression** is **evaluates to a value**.

### Statements

```ebnf
Statement :
    BlockStatement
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

BreakableStatement :
    IterationStatement
  | SwitchStatement
```

### Declarations

```ebnf
Declaration :
    HoistableDeclaration
  | ClassDeclaration
  | LexicalDeclaration

HoistableDeclaration :
    FunctionDeclaration
  | GeneratorDeclaration
```

### Comments

A **comment** is a piece of text that is part of a program but 
**are discarded**.

#### Single-line comments

Consists of **all code points** from the `//` marker to the end of the line.

The *LineTerminator* is **not** part of the single-line comment; it is 
recognized separately by the lexical grammar and preserved for syntactic 
analysis. Therefore, single-line comments do not affect 
**automatic semicolon insertion**.

#### Multi-line comments

If a *MultiLineComment* contains a line terminator code point, then the entire 
comment is considered to be a *LineTerminator* for purposes of parsing by the 
syntactic grammar.

**Multi-line comments cannot nest**.
