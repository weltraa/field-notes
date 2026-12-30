<a id='top'></a>

## Control flow

### Choosing a branch

A condition can be a number or a pointer. Zero and a null pointer
count as false. A negative number counts as true.

<table>
  <thead>
    <tr>
      <th>Form</th>
      <th>Purpose</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>if (ready) { run(); }</code></td>
      <td>Run a statement only when a condition holds.</td>
    </tr>
    <tr>
      <td><code>if (ready) { run(); } else { wait(); }</code></td>
      <td>Choose one of two paths.</td>
    </tr>
    <tr>
      <td><code>if (n &lt; 0) ... else if (n == 0) ... else ...</code></td>
      <td>Try conditions in order and take the first match.</td>
    </tr>
    <tr>
      <td><code>label = ready ? &quot;Run&quot; : &quot;Wait&quot;;</code></td>
      <td>Choose a value for an expression.</td>
    </tr>
  </tbody>
</table>

With nested conditions, an `else` belongs to the nearest unmatched
`if` allowed by the syntax. Use braces to make that choice visible.
A stray semicolon after `if (ready);` gives the branch an empty body.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Selecting a case

A `switch` works well for a set of distinct integer values. A
character constant such as `'S'` is an integer too.

```c
char size = 'm';
int code;

switch (size) {
  case 's':
  case 'S':
    code = 1;
    break;
  case 'm':
  case 'M':
    code = 2;
    break;
  default:
    code = 0;
    break;
}
```

- Each `case` needs an **integer constant expression**.
  Two labels cannot have the same value after conversion.
- Execution continues past labels until something stops it. This
  is **fallthrough**.
- `break` leaves the switch. The optional `default` handles values
  with no matching case. Without a match or a default, the body is
  skipped.

Either `enum { CAPACITY = 10 };` or `#define CAPACITY 10` makes
`case CAPACITY:` valid. With `const int price = 250;`, we can write
`case 250:`. The label `case price:` is invalid because reading a
`const` object does not yield an integer constant expression.

A label must precede a statement. To declare a variable immediately
after a label, put the declaration inside a block.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Choosing a loop

| Loop | When does it test the condition? | Fewest iterations |
|---|---|---|
| `while (more) { ... }` | Before each iteration | Zero |
| `do { ... } while (more);` | After each iteration | One |
| `for (i = 0; i < n; ++i) { ... }` | After setup and after each update | Zero |

In a `for` loop, the first expression runs once. The second decides
whether to enter the body. The third runs after the body. Any of the
three can be omitted. An omitted test counts as true, so `for (;;)`
keeps going until something else transfers control.

In a `for` loop, `continue` runs the update before the next test.
In a `while` loop, it jumps straight to the test. When rewriting a
`for` as a `while`, make sure `continue` cannot skip a required update.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Loop-local declarations <sup>C99</sup>

In `for (int i = 0; i < n; ++i)`, the scope of `i` ends with the loop.
In C89, declare `i` at the start of the enclosing block and initialize
it in the loop header with `for (i = 0; i < n; ++i)`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Leaving a block

| Statement | Where execution continues |
|---|---|
| `continue;` | At the next update or test of the innermost loop. |
| `break;` | After the innermost loop or `switch`. |
| `return value;` | Back at the caller of the current function. |
| `goto cleanup;` | At the label `cleanup:` in this function. |

Inside a `switch` nested in a loop, `break` leaves the switch and
`continue` targets the loop. When several resources need releasing,
a shared [cleanup path][cleanup] keeps every error exit consistent.

[cleanup]: ./19-error-handling-and-assertions.md#a-shared-cleanup-path

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [06. Expressions](./06-expressions.md) ·
[Contents](./README.md#contents) ·
[08. Functions](./08-functions.md) →
