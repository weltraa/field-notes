<a id="readme-top"></a>

## Control flow

**Control flow** is the order in which
[statements](./1-program-structure.md#statements) run.

The examples use block-scoped `let` and `const` <sup>ES6</sup> for counters
and values that belong to a particular block or iteration.

| What do we want to do? | Statement | JavaScript |
|---|---|---|
| Test a condition | [`IfStatement`](#if-else-keywords) | `if`, `else` |
| Match a value against several cases | [`SwitchStatement`](#switch-keyword) | `switch` |
| Repeat a statement | [`IterationStatement`](#iteration-statements) | `while`, `do...while`, `for` |
| Leave a loop or a `switch` | [`BreakStatement`](#break-keyword) | `break` |
| Skip the rest of an iteration | [`ContinueStatement`](#continue-keyword) | `continue` |
| Leave a function | [`ReturnStatement`](#return-keyword) | `return` |
| Signal or handle an error | [`ThrowStatement`, `TryStatement`](./9-errors.md) | `throw`, `try`, `catch`, `finally` |

### `if`, `else` keywords

An `if` chain runs the **first branch** whose condition is
[truthy](./3-expressions.md#truthiness-and-short-circuiting).
Each `else if` tests another condition only if the previous ones
failed. An optional `else` handles everything left over.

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

<p align="right">(<a href="#readme-top">back to top</a>)</p>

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

<p align="right">(<a href="#readme-top">back to top</a>)</p>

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

<details>
<summary><strong>Under the hood</strong> · What does a function remember after the loop ends?</summary>

A `for` loop with `let` gives each iteration its own binding for `index`.
We can see the difference by saving functions and calling them later.

```javascript
const readers = [];

for (let index = 0; index < 3; index++) {
  readers.push(() => index);
}

readers.map(read => read()); // [0, 1, 2]
```

Change `let` to `var` and we get `[3, 3, 3]`. All three
[closures](./6-functions.md#closures) now read the same variable
after the loop has finished.

</details>

##### `for...in` and `for...of`

Use `for...in` to visit **property names** and `for...of` <sup>ES6</sup> to visit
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

<p align="right">(<a href="#readme-top">back to top</a>)</p>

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

<p align="right">(<a href="#readme-top">back to top</a>)</p>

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

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Nested loops and labels

In nested loops, a plain `break` exits only the inner loop. Suppose
we want to stop searching an entire grid as soon as we find a match.
A *label* lets us name the outer loop.

The inner and outer loops use `entries()` and destructuring <sup>ES6</sup>
to read each position together with its value.

```javascript
const grid = [[4, 8], [6, 8]];

outer: for (const [row, cells] of grid.entries()) {
  for (const [column, value] of cells.entries()) {
    if (value === 8) {
      console.log(row, column); // 0 1
      break outer;
    }
  }
}
```

- `break outer;` exits the enclosing statement labelled `outer`.
- `continue outer;` skips to the next iteration of the loop labelled
  `outer`. The label must refer to an enclosing loop.

Keep the label on the same line as `break` or `continue`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### `return` keyword

A `return` statement **ends the current function** and sends a value
back to its caller. Inside a loop, it exits the whole function.
In an ordinary function, a bare `return;` gives the caller `undefined`.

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

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [4. Variables](./4-variables.md) · [Contents](./README.md#contents) · [6. Functions](./6-functions.md) →
