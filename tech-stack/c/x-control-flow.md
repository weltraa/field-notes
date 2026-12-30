<a id='top'></a>

## Control flow

### Choosing a branch

A condition can be a number or a pointer. Zero and a null pointer
count as false. A negative number counts as true.

| Form | Use it to… |
|---|---|
| `if (ready) { serve(); }` | Run a statement only when a condition holds. |
| `if (ready) { serve(); } else { wait(); }` | Choose one of two paths. |
| `if (n < 0) ... else if (n == 0) ... else ...` | Try conditions in order and take the first match. |
| `label = ready ? "Serve" : "Wait";` | Choose a value for an expression. |

With nested conditions, an `else` belongs to the nearest unmatched
`if` allowed by the syntax. Use braces to make that choice visible.
A stray semicolon after `if (ready);` gives the branch an empty body.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Selecting a case

A `switch` works well for a set of distinct integer values. A
character constant such as `'S'` is an integer too.

```c
#include <stdio.h>

int main(void) {
  char size = 'm';
  int cups;

  switch (size) {
  case 's':
  case 'S':
    cups = 1;
    break;
  case 'm':
  case 'M':
    cups = 2;
    break;
  default:
    cups = 0;
    break;
  }

  printf("%d\n", cups);  /* => 2 */
  return 0;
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

To declare a local variable immediately after a label, put a block
there, as in `case 'S': { int cups = 1; serve(cups); break; }`.
In both editions a label must precede a statement.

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

### Loop-local declarations <sup>C99</sup>
Since C99, variables can be declared directly in the initialization clause of a 
for loop, limiting their scope to that loop. In C89, they must be declared at 
the beginning of the enclosing block and can be initialized in the for header.

### Leaving a block

| Statement | Where execution continues |
|---|---|
| `continue;` | At the next update or test of the innermost loop. |
| `break;` | After the innermost loop or `switch`. |
| `return value;` | Back at the caller of the current function. |
| `goto cleanup;` | At the label `cleanup:` in this function. |

Inside a `switch` nested in a loop, `break` leaves the switch and
`continue` targets the loop. For several resources that need releasing,
a shared [cleanup path](./x-error-handling-and-assertions.md) can
keep every error exit consistent.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---
