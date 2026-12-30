<a id='top'></a>

## Control flow

**Control flow** determines the order in which statements run.

### Choosing a branch

An `if` chain runs the first branch whose condition is
[truthy](./06-expressions-and-operators.md#truthiness-and-short-circuiting).
Each `else if` tests another condition. An optional `else` handles the rest.

```ebnf
IfStatement ::= "if" "(" Expression ")" Statement [ "else" Statement ]
```

Use braces to group statements. With nested conditions, an `else`
belongs to the nearest unmatched `if` allowed by the syntax.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Selecting a case

A `switch` evaluates its input once. Execution starts at the first
`case` that matches by strict equality (`===`). If no case matches,
it starts at `default` or skips the body when there is no `default`.

```js
const key = "Enter";
let action;

switch (key) {
  case "Enter":
  case " ":
    action = "select";
    break;
  case "Escape":
    action = "cancel";
    break;
  default:
    action = "ignore";
}

action; // "select"
```

`break` exits the `switch`. Without it, execution can continue into
the next clause without testing its value. This **fallthrough** lets
two cases share the same code.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Iteration statements

One pass through a loop body is an **iteration**.

| Loop | When is the condition tested? | Minimum iterations |
|---|---|---|
| `while (test) { ... }` | Before each iteration. | Zero |
| `do { ... } while (test);` | After each iteration. | One |
| `for (init; test; update) { ... }` | After setup and each update. | Zero |

In a `for` loop, initialization runs once. All three parts are optional,
and the two semicolons are required. Omitting the test allows the loop
to continue until something else transfers control.

```js
const readers = [];
for (let i = 0; i < 3; i++) {
  readers.push(() => i);
}
readers.map(read => read()); // [0, 1, 2]
```

`let` gives each iteration its own binding. With `var`, all three
functions would share the same variable and read its final value,
producing `[3, 3, 3]`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Iterating over keys and values

- `for (const key in obj)` visits **enumerable string keys**, including
  inherited ones. To limit the loop to own properties, check
  `Object.hasOwn(obj, key)` <sup>ES2022</sup>.
- `for (const value of iterable)` <sup>ES6</sup> takes **values** from
  an iterable, such as an array or string.

Both forms can assign to an existing variable or declare a new binding.
With arrays, `for...of` reads the elements and `for...in` can also
visit properties unrelated to the elements.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Leaving a loop or function

| Statement | Effect |
|---|---|
| `break;` | Exit the nearest enclosing loop or `switch`. |
| `continue;` | Skip the rest of this iteration of the nearest loop. |
| `return value;` | Leave the current function with a result. |
| `throw error;` | Transfer control to an exception handler, if any. |

In a classic `for` loop, `continue` runs the update before the next
test. In `while` and `do...while`, it goes straight to the test.
A bare `return;` in an ordinary function returns `undefined`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Nested loops and labels

A **label** names a statement. Use it to leave an outer loop from
inside an inner one.

```js
const grid = [[4, 8], [6, 8]];
let found;

outer: for (const [row, cells] of grid.entries()) {
  for (const [column, value] of cells.entries()) {
    if (value === 8) {
      found = [row, column];
      break outer;
    }
  }
}

found; // [0, 1]
```

`break outer;` exits the enclosing statement labelled `outer`.
`continue outer;` advances to the next iteration of the labelled loop.
Keep the label on the same line as `break` or `continue`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [06. Expressions and operators](./06-expressions-and-operators.md) ·
[Contents](./README.md#contents) ·
[08. Functions](./08-functions.md) →
