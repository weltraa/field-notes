<a id="readme-top"></a>

## Standard library

Start with a task and find the header that supplies the names you
need. This chapter assumes a hosted implementation, as in the
[first program](./1-program-structure.md).

### Finding a header <sup>C89</sup>

These 15 headers form the original ANSI C library. A header can
supply types, constants and macros as well as function declarations.

| Task | Include | Look for |
|---|---|---|
| Read, print or open a file | `<stdio.h>` | `FILE`, `fgets`, `fprintf`, `fopen` |
| Work with strings and raw bytes | `<string.h>` | `strlen`, `strcmp`, `memcpy`, `memmove` |
| Test or convert characters | `<ctype.h>` | `isdigit`, `isspace`, `toupper` |
| Convert numbers, allocate, search or sort | `<stdlib.h>` | `strtol`, `malloc`, `bsearch`, `qsort` |
| Measure objects and offsets | `<stddef.h>` | `size_t`, `ptrdiff_t`, `offsetof`, `NULL` |
| Check integer limits | `<limits.h>` | `CHAR_BIT`, `INT_MAX`, `ULONG_MAX` |
| Check floating-point precision and range | `<float.h>` | `DBL_DIG`, `DBL_EPSILON`, `DBL_MAX` |
| Calculate roots, powers or angles | `<math.h>` | `sqrt`, `pow`, `sin` |
| Inspect a documented error code | `<errno.h>` | `errno`, `EDOM`, `ERANGE` |
| Check an internal assumption | `<assert.h>` | `assert` |
| Read a variable argument list | `<stdarg.h>` | `va_list`, `va_start`, `va_arg`, `va_end` |
| Measure time or format a date | `<time.h>` | `clock`, `time`, `difftime`, `strftime` |
| Select conventions for numbers and text | `<locale.h>` | `setlocale`, `localeconv` |
| Handle a signal | `<signal.h>` | `signal`, `raise`, `sig_atomic_t` |
| Return to a saved execution point | `<setjmp.h>` | `setjmp`, `longjmp` |

Include the header that declares each name you use. Depending on a
different header to include it indirectly can break a build on a
different system.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Copying bytes safely <sup>C89</sup>

Imagine we need to remove a prefix from a product code. The remaining
text has to move left inside the same array.

`strip.c` <sup>C89</sup>

```c
#include <stdio.h>
#include <string.h>

int main(void)
{
    char code[] = "ID-coffee";
    char *name = code + 3;

    memmove(code, name, strlen(name) + 1);
    puts(code); /* => coffee */
    return 0;
}
```

`strlen(name)` counts six characters. The extra byte carries the
terminating `'\0'`. Without it, old characters could still appear
at the end of the result.

<details>
<summary><strong>Under the hood</strong> · Why does <code>memmove</code> work when the regions overlap?</summary>

The destination starts at index 0 and the source at index 3.
Both regions include some of the same bytes. `memmove` guarantees
the result we'd get by copying through a temporary array.
An implementation can achieve this by choosing which direction to
copy. `memcpy` requires the regions to be disjoint.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### More library facilities <sup>C99</sup>

These headers are available in C99 and absent from the original C89
library. The last three entered the standard between the two editions.

| Header | What can we do with it? |
|---|---|
| `<stdbool.h>` | Write `bool`, `true` and `false`. |
| `<stdint.h>` | Choose integers by width or range, such as `uint_least32_t`. |
| `<inttypes.h>` | Format, scan and convert integers with `PRI` and `SCN` macros or `strtoimax`. |
| `<complex.h>` | Work with complex numbers using `I`, `creal`, `cimag` and `cabs`. |
| `<tgmath.h>` | Select a real or complex math function based on the argument types. |
| `<fenv.h>` | Inspect supported floating-point exceptions and rounding modes. |
| `<iso646.h>` | Use alternative operator spellings such as `and` and `or`. |
| `<wchar.h>` | Work with wide strings and multibyte conversions. |
| `<wctype.h>` | Classify and transform wide characters. |

Familiar headers grew too. Look for [`snprintf`](./23-standard-input-and-output.md)
in `<stdio.h>`, [`va_copy`](./20-variadic-functions.md) in `<stdarg.h>`,
`strtof` and `strtoll` in `<stdlib.h>`, and `round`, `isfinite` and
`isnan` in `<math.h>`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Printing an integer by width <sup>C99</sup>

We need a counter that holds at least 32 bits. The implementation
can choose the underlying unsigned type. How do we print it without
guessing whether to use `%u` or `%lu`?

`counter.c` <sup>C99</sup>

```c
#include <inttypes.h>
#include <stdio.h>

int main(void)
{
    uint_least32_t orders = 70000UL;

    printf("%" PRIuLEAST32 "\n", orders); /* => 70000 */
    return 0;
}
```

`<inttypes.h>` includes `<stdint.h>`. The macro expands to the
appropriate format text. C joins the adjacent string literals into
one format string. The percent sign comes from the first literal.

Use `uint32_t` and `PRIu32` when exactly 32 bits are required and
the implementation provides that type. Exact-width types are optional.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [26. Error handling and assertions](./26-error-handling-and-assertions.md) · [Contents](./README.md#contents) · [28. Undefined behavior and portability](./28-undefined-behavior-and-portability.md) →
