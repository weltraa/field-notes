<a id="readme-top"></a>

## Preprocessor and macros

The **preprocessor** handles directives such as `#include` and
`#define` before the compiler checks the resulting C code. A
**macro** gives a name to a sequence of tokens.

### Defining a macro <sup>C89</sup>

An *object-like* macro stands for a replacement such as a tax
rate. A *function-like* macro has parameters.

`box_macro.c` <sup>C89</sup>

```c
#include <stdio.h>

#define BOX_SIZE 6
#define CUPS(boxes) ((boxes) * BOX_SIZE)

int main(void)
{
    int packed = 2;

    printf("%d\n", CUPS(packed + 1)); /* => 18 */
    return 0;
}
```

With `CUPS(packed + 1)` the compiler sees the equivalent of
`((packed + 1) * 6)`. Without parentheses around the parameter,
`packed + 1 * 6` would give 8.

- Keep the opening `(` next to the macro name in its definition.
  A space there would define an object-like macro.
- Parenthesize each parameter used as an expression and the
  entire result. Leave the final semicolon to the caller.
- A backslash immediately before a newline continues a directive
  on the next line. `#undef CUPS` removes the definition.

<details>
<summary><strong>Under the hood</strong> · Can a macro evaluate one argument twice?</summary>

Yes. Suppose we define `#define SQUARE(x) ((x) * (x))`. With
`SQUARE(i++)` the expansion tries to change `i` twice without
a sequence point in between. That has undefined behavior.
Parentheses preserve grouping but cannot prevent repetition.
Pass a value without side effects, or write a
[function](./8-functions-and-prototypes.md) that takes the value once.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Conditional compilation <sup>C89</sup>

Use `if` to choose what a program does while running. Use `#if`
to choose which lines reach the compiler.

| Directive | Purpose |
|---|---|
| `#include <stdio.h>` | Bring in a standard header. |
| `#include "orders.h"` | Request a [project header](./22-header-files-and-modular-programming.md). |
| `#ifdef TRACE` | Keep the next section if `TRACE` is defined, even as `0`. |
| `#ifndef TRACE` | Keep it if `TRACE` is undefined. |
| `#if TRACE` | Test the expanded integer value. An unknown identifier counts as zero. |
| `#elif`, `#else`, `#endif` | Try another condition, select a fallback or close the group. |
| `#error Missing configuration` | Require a diagnostic during translation. |
| `#pragma` | Request special handling from the implementation. `_Pragma` <sup>C99</sup> also works inside a macro expansion. |

**Which edition are we compiling for?** `__STDC__` alone cannot
distinguish C89 from C99. C89 does not require `__STDC_VERSION__`.
For C99 its value is `199901L` <sup>C99</sup>. Use
`#if defined(__STDC_VERSION__) && __STDC_VERSION__ >= 199901L`
to select the C99 implementation, then `#else` for a C89 fallback.

A `#if` expression cannot inspect a variable, an enumeration value
or `sizeof(int)`. The preprocessor has no C type information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Turning tokens into text or names <sup>C89</sup>

In a function-like macro, `#` turns a parameter's spelling into
a string. `##` joins two tokens to form one token.

| Definition | Use | Expansion |
|---|---|---|
| `#define TEXT(x) #x` | `TEXT(tea)` | `"tea"` |
| `#define JOIN(a, b) a ## b` | `JOIN(order, _id)` | `order_id` |

**Why does `TEXT(BOX_SIZE)` produce `"BOX_SIZE"`?** A parameter
next to `#` or `##` uses its original tokens. Add a second macro,
`#define EXPAND_TEXT(x) TEXT(x)`, to expand the argument first.
Now `EXPAND_TEXT(BOX_SIZE)` gives `"6"`.

For diagnostics, `__FILE__` supplies the current source filename
and `__LINE__` supplies its line number.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Variadic macros <sup>C99</sup>

Use `...` to receive a variable number of macro arguments and
`__VA_ARGS__` to insert them into the replacement.

`log.c` <sup>C99</sup>

```c
#include <stdio.h>

#define NOTE(...) printf("Order: " __VA_ARGS__)

int main(void)
{
    NOTE("ready\n");             /* => Order: ready */
    NOTE("%d cups\n", 3);        /* => Order: 3 cups */
    return 0;
}
```

The first argument here must be a string literal so C can join it
to `"Order: "`. We include the format in `...` so even a message
with no extra values supplies one argument. For runtime text,
use `NOTE("%s\n", message)`.

The macro forwards tokens. The
[variadic function](./20-variadic-functions.md) `printf` reads the
actual values at runtime.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [20. Variadic functions](./20-variadic-functions.md) · [Contents](./README.md#contents) · [22. Header files and modular programming](./22-header-files-and-modular-programming.md) →
