<!-- TODO: make Markdown tables to HTML tables -->

<a id='top'></a>

## Standard Library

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

**Integer division.** For two `int` operands, `div` from `<stdlib.h>`
returns a `div_t` with two members. `quot` holds the quotient truncated
toward zero in both C89 and C99, and `rem` holds the remainder.

<p align='right'>(<a href='#top'>back to top</a>)</p>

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

Familiar headers grew too. Look for
[`snprintf`](./x-std-input-and-output.md#formatting-into-a-buffer)
in `<stdio.h>`, [`va_copy`](./x-functions.md#forwarding-and-copying-arguments)
in `<stdarg.h>`, `strtof` and `strtoll` in `<stdlib.h>`, and `round`,
`isfinite` and `isnan` in `<math.h>`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---
