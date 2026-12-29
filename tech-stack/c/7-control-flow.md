<a id="readme-top"></a>

## Control flow

Normally statements run from top to bottom. A **branch** chooses
a path. A **loop** repeats a statement or a group of statements
enclosed in braces.

### Choosing a branch <sup>C89</sup>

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

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Selecting a case <sup>C89</sup>

A `switch` works well for a set of distinct integer values. A
character constant such as `'S'` is an integer too.

`size.c` <sup>C89</sup>

```c
#include <stdio.h>

int main(void)
{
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

- Each `case` needs an [integer constant expression](./4-variables-and-constants.md).
  Two labels cannot have the same value after conversion.
- Matching `'m'` takes us to the same assignment as `'M'`.
  Execution continues past labels until something stops it. This
  is **fallthrough**.
- `break` leaves the switch. The optional `default` handles values
  with no matching case. Without a match or a default, the body is
  skipped.

To declare a local variable immediately after a label, put a block
there, as in `case 'S': { int cups = 1; serve(cups); break; }`.
In both editions a label must precede a statement.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing a loop <sup>C89</sup>

| Loop | When does it test the condition? | Fewest iterations |
|---|---|---|
| `while (more) { ... }` | Before each iteration | Zero |
| `do { ... } while (more);` | After each iteration | One |
| `for (i = 0; i < n; ++i) { ... }` | After setup and after each update | Zero |

In a `for` loop, the first expression runs once. The second decides
whether to enter the body. The third runs after the body. Any of the
three can be omitted. An omitted test counts as true, so `for (;;)`
keeps going until something else transfers control.

<details>
<summary><strong>Under the hood</strong> · Can we rewrite a <code>for</code> as a <code>while</code>?</summary>

Start with `i = 0;`, test `i < n` in a `while` and put `++i` at
the bottom of its body. This works until we add `continue`. In
`for`, `continue` still takes us through the update. In `while`,
it goes straight to the test. If we skip the only update, we may
keep checking the same element forever.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Loop-local declarations <sup>C99</sup>

Suppose a till receives positive sales, negative refunds and a zero
to mark the end of the shift. We want the sales total alone.

`sales.c` <sup>C99</sup>

```c
#include <stdio.h>

int main(void)
{
    int amounts[] = { 5, -2, 3, 0, 4 };
    int total = 0;

    for (size_t i = 0; i < sizeof amounts / sizeof amounts[0]; ++i) {
        if (amounts[i] == 0) {
            break;
        }
        if (amounts[i] < 0) {
            continue;
        }
        total += amounts[i];
    }

    printf("%d\n", total);  /* => 8 */
    return 0;
}
```

The declaration in `for` keeps `i` local to this loop. For C89,
move `size_t i;` beside the other declarations and use `i = 0`
as the first expression in `for`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Leaving a block <sup>C89</sup>

| Statement | Where execution continues |
|---|---|
| `continue;` | At the next update or test of the innermost loop. |
| `break;` | After the innermost loop or `switch`. |
| `return value;` | Back at the caller of the current function. |
| `goto cleanup;` | At the label `cleanup:` in this function. |

Inside a `switch` nested in a loop, `break` leaves the switch and
`continue` targets the loop. For several resources that need releasing,
a shared [cleanup path](./26-error-handling-and-assertions.md) can
keep every error exit consistent.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [6. Type conversions and casting](./6-type-conversions-and-casting.md) · [Contents](./README.md#contents) · [8. Functions and prototypes](./8-functions-and-prototypes.md) →
