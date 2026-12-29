## Control Flow

**Control flow** is the order in which
[statements](./1-program-structure.md#statements) run.

| What do we want to do? | Statement | JavaScript |
|---|---|---|
| Test a condition | [`IfStatement`](#if-else-keywords) | `if`, `else` |
| Match a value against several cases | [`SwitchStatement`](#switch-keyword) | `switch` |
| Repeat a statement | [`IterationStatement`](#iteration-statements) | `while`, `do...while`, `for` |
| Leave a loop or a `switch` | [`BreakStatement`](#break-keyword) | `break` |
| Skip the rest of an iteration | [`ContinueStatement`](#continue-keyword) | `continue` |
| Leave a function | [`ReturnStatement`](#return-keyword) | `return` |

Loops and `switch` share a grammar rule because an unlabelled `break`
can end either one.

```ebnf
BreakableStatement ::= IterationStatement | SwitchStatement
```

### `if`, `else` keywords

Conditional execution is implemented through the `if` statement, which allows 
different statements to be executed **depending on the truthiness** of an 
expression.

- `if`
  - Its associated statement is **executed if** the **condition evaluates to** a
    **truthy** value.
- `else if`
  - Allows an **additional condition to be evaluated** when the **preceding**
    **condition evaluates to** a **falsy** value.
  - `else if` is not a distinct grammatical construct; it is simply an `if` 
    statement used as the body of an `else` clause.
- `else`
  - Introduces an **optional alternative branch** that runs when the
    condition of its associated `if` evaluates to a **falsy** value.

#### Syntax

```ebnf
IfStatement ::= "if" "(" Expression ")" Statement [ "else" Statement ]
```

```javascript
const number = 0;

if (number < 0) {
  console.log("Negative");
} else if (number === 0) {
  console.log("Zero");
} else {
  console.log("Positive");
}
```

### `switch` keyword

A `switch` evaluates its expression **once**. We start at the first
`case` whose value matches the result using **strict equality** (`===`).

- If no case matches, execution starts at `default`. Without a `default`
  clause, execution continues after the `switch`.
- A `break` exits the `switch`. Without it, execution can continue into
  the next clause without testing its value. This is called *fall-through*.

#### Syntax

```ebnf
SwitchStatement ::= "switch" "(" Expression ")" CaseBlock
CaseBlock       ::= "{" { CaseClause } [ DefaultClause { CaseClause } ] "}"
CaseClause      ::= "case" Expression ":" { Statement | Declaration }
DefaultClause   ::= "default" ":" { Statement | Declaration }
```

```javascript
const key = "Enter";

switch (key) {
  case "Enter":
  case " ":
    console.log("Select");
    break;
  case "Escape":
    console.log("Cancel");
    break;
  default:
    console.log("Ignore");
}
```

### Iteration statements

One pass through the body of a loop is called an *iteration*.

```ebnf
IterationStatement ::= WhileStatement | DoWhileStatement
                     | ForStatement | ForInStatement | ForOfStatement
```

#### `while` keyword

The `while` statement tests the condition **before each iteration**.
As long as the condition is **truthy**, the loop executes its body.
If the first test is **falsy**, the body never runs.

##### Syntax

```ebnf
WhileStatement ::= "while" "(" Expression ")" Statement
```

```javascript
let i = 0;

while (i < 3) {
  console.log(i); // 0, 1, 2
  i++;
}
```

#### `do` keyword

The `do...while` statement tests the condition **after each iteration**.
The body runs **at least once** and repeats as long as the condition
is **truthy**.

##### Syntax

```ebnf
DoWhileStatement ::= "do" Statement "while" "(" Expression ")" ";"
```

```javascript
let j = 3;

do {
  console.log(j); // 3
  j++;
} while (j < 3);
```

#### `for` keyword

A `for` loop puts the **initialization**, **condition** and **update**
in one place.

##### Syntax

```ebnf
ForStatement ::= "for" "(" [ Init ] ";" [ Test ] ";" [ Update ] ")" Statement
```

All three parts are optional. The two semicolons separate them even
when a part is empty. Omitting the test lets the loop keep running
until something else stops it.

```javascript
for (let i = 0; i < 3; i++) {
  console.log(i); // 0, 1, 2
}
```

##### `for...in` and `for...of`

Use `for...in` to visit **property names** and `for...of` to visit
**values**. In the rules below, `Target` receives the next name or
value. It can be a declaration such as `const key` or an existing
variable.

```ebnf
ForInStatement ::= "for" "(" Target "in" Expression ")" Statement
ForOfStatement ::= "for" "(" Target "of" Expression ")" Statement
```

```javascript
const point = { x: 3, y: 4 };

for (const name in point) {
  console.log(name); // "x" and "y"
}

for (const value of [3, 4]) {
  console.log(value); // 3, 4
}
```

- `for...in` visits enumerable string keys, including inherited ones.
- `for...of` takes values from an *iterable*, such as an array or a string.

### `break` keyword

An unlabelled `break` **exits the nearest enclosing loop or `switch`**.
Execution resumes at the statement that follows it.

#### Syntax

```ebnf
BreakStatement ::= "break" [ LabelIdentifier ] ";"
```

```javascript
for (const n of [1, 2, 3]) {
  if (n === 2) break;
  console.log(n); // 1
}
```

### `continue` keyword

An unlabelled `continue` **skips the rest of the current iteration**
of the nearest enclosing loop. In a classic `for` loop, the update
still runs before the next test. In `while` and `do...while`, we go
straight to the test.

#### Syntax

```ebnf
ContinueStatement ::= "continue" [ LabelIdentifier ] ";"
```

```javascript
for (const n of [1, 2, 3]) {
  if (n === 2) continue;
  console.log(n); // 1, 3
}
```

### Labels

A `LabelledStatement` gives a statement a name. In `outer: for (...)`,
the label is `outer`.

- `break outer;` exits the enclosing statement labelled `outer`.
- `continue outer;` skips to the next iteration of the loop labelled
  `outer`. The label must refer to an enclosing loop.

Keep the label on the same line as `break` or `continue`.

### `return` keyword

A `return` statement **ends the current function** and sends a value
back to its caller. Inside a loop, it exits the whole function.
A bare `return;` gives the caller `undefined`.

#### Syntax

```ebnf
ReturnStatement ::= "return" [ Expression ] ";"
```

```javascript
function firstEven(numbers) {
  for (const n of numbers) {
    if (n % 2 === 0) return n;
  }
  return;
}

console.log(firstEven([1, 2, 4])); // 2
console.log(firstEven([1, 3, 5])); // undefined
```
