<a id="readme-top"></a>

## Variadic functions

`printf("%d", 3)` and `printf("%s %d", "tea", 3)` call the same
function with different numbers of arguments. A **variadic function**
uses `...` after its named parameters to accept extra arguments.

### Reading a known number of arguments <sup>C89</sup>

A function needs an agreement with its callers. Here the first
argument tells us how many extra values to read, and each extra
value must be an `int`.

`votes.c` <sup>C89</sup>

```c
#include <stdarg.h>
#include <stdio.h>

static int count_yes(int count, ...)
{
    va_list args;
    int yes = 0;
    int i;

    va_start(args, count);
    for (i = 0; i < count; ++i) {
        if (va_arg(args, int) != 0) {
            ++yes;
        }
    }
    va_end(args);
    return yes;
}

int main(void)
{
    printf("%d\n", count_yes(3, 1, 0, 1)); /* => 2 */
    printf("%d\n", count_yes(0));          /* => 0 */
    return 0;
}
```

| From `<stdarg.h>` | Job |
|---|---|
| `va_list args;` | Keep track of the current position. |
| `va_start(args, count)` | Start after the **last named parameter**. |
| `va_arg(args, int)` | Read one `int` and advance. |
| `va_end(args)` | Finish using this list before leaving the function. |

We could call the first parameter `total` instead. In that case
we'd write `va_start(args, total)`. Our loop uses its value to
decide when to stop. Choose a last named parameter such as `int`
that keeps its type under the default promotions. Avoid `register`,
array and function declarations for that parameter.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing the type for `va_arg` <sup>C89</sup>

Extra arguments undergo **default argument promotions**.
Read the type that arrives after promotion.

| Extra argument | Type to request |
|---|---|
| `42` | `int` |
| `42L` | `long` |
| `1.5f` | `double` |
| A `char` or `short` | Usually `int`, or `unsigned int` if `int` cannot represent all values of the original type. |
| `(const char *)"tea"` | `const char *` |

**What goes wrong with `count_yes(3, 1, 0)`?** The third read
reaches past the supplied arguments. That has undefined behavior.
Requesting the wrong type can cause the same problem, even when
two types happen to take up the same space.

<details>
<summary><strong>Under the hood</strong> · How does <code>printf</code> know what to read?</summary>

The format string supplies the instructions. For `"%s %d"`,
`printf` expects a character pointer followed by an `int`.
A `va_list` provides no portable way to ask for the number of
remaining arguments or their types. If the caller already has a
list of values of one type, an array and a length are often simpler.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Passing a list along <sup>C89</sup>

Once we have a `va_list`, use the corresponding `v` function to
forward it. Calling `printf(format, args)` would pass the list
itself as one argument.

| Starting point | Takes a `va_list` |
|---|---|
| `printf` | `vprintf` |
| `fprintf` | `vfprintf` |
| `sprintf` | `vsprintf` |
| `snprintf` <sup>C99</sup> | `vsnprintf` <sup>C99</sup> |
| `scanf`, `fscanf`, `sscanf` | `vscanf`, `vfscanf`, `vsscanf` <sup>C99</sup> |

Pair each `va_start` with `va_end` in the same function. After
passing the list to `vprintf`, finish that list with `va_end`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Making a second pass <sup>C99</sup>

To print a receipt twice, copy the list **before** the first
call consumes it. `va_copy` gives each call its own position.

`receipts.c` <sup>C99</sup>

```c
#include <stdarg.h>
#include <stdio.h>

static void print_twice(const char *format, ...)
{
    va_list original;
    va_list copy;

    va_start(original, format);
    va_copy(copy, original);
    vprintf(format, original);
    vprintf(format, copy);
    va_end(copy);
    va_end(original);
}

int main(void)
{
    print_twice("%s x %d\n", "tea", 2);
    /* => tea x 2 */
    /* => tea x 2 */
    return 0;
}
```

An assignment such as `copy = original` isn't portable because
`va_list` can be an array type. In a C89 variadic function, we
can call `va_end` and then use `va_start` again to restart from
the first extra argument.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [19. Function pointers and callbacks](./19-function-pointers-and-callbacks.md) · [Contents](./README.md#contents) · [21. Preprocessor and macros](./21-preprocessor-and-macros.md) →
