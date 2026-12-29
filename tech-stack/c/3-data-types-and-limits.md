<a id="readme-top"></a>

## Data types and limits

A **type** tells us which values an object can hold and which
operations we can use. Start with the range you need. The same
`int` can have different limits on two machines.

### Integer types <sup>C89</sup>

These are the **minimum guaranteed ranges**. The macros in
`<limits.h>` give us the actual endpoints on our implementation.

| Type | Must cover at least | Lower and upper limits |
|---|---|---|
| `signed char` | −127 to 127 | `SCHAR_MIN`, `SCHAR_MAX` |
| `unsigned char` | 0 to 255 | `0`, `UCHAR_MAX` |
| `short` | −32,767 to 32,767 | `SHRT_MIN`, `SHRT_MAX` |
| `unsigned short` | 0 to 65,535 | `0`, `USHRT_MAX` |
| `int` | −32,767 to 32,767 | `INT_MIN`, `INT_MAX` |
| `unsigned int` | 0 to 65,535 | `0`, `UINT_MAX` |
| `long` | −2,147,483,647 to 2,147,483,647 | `LONG_MIN`, `LONG_MAX` |
| `unsigned long` | 0 to 4,294,967,295 | `0`, `ULONG_MAX` |
| `long long` <sup>C99</sup> | −9,223,372,036,854,775,807 to 9,223,372,036,854,775,807 | `LLONG_MIN`, `LLONG_MAX` |
| `unsigned long long` <sup>C99</sup> | 0 to 18,446,744,073,709,551,615 | `0`, `ULLONG_MAX` |

- `short` means `short int`, `long` means `long int` and `unsigned`
  alone means `unsigned int`.
- Plain `char` is a distinct type. Its range matches either `signed char`
  or `unsigned char`. Check `CHAR_MIN` and `CHAR_MAX`.
- Many systems support −32,768 in a 16-bit `short`. Both editions
  allow signed representations without that extra negative value.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Bytes and `sizeof` <sup>C89</sup>

`sizeof` measures storage in **bytes**. A C byte holds one `char`.
`CHAR_BIT` tells us how many bits that is, at least eight.

`bytes.c` <sup>C89</sup>

```c
#include <limits.h>
#include <stdio.h>

int main(void)
{
    printf("%d\n", CHAR_BIT >= 8);                  /* => 1 */
    printf("%d\n", sizeof(char) == 1);              /* => 1 */
    printf("%d\n", sizeof(short) <= sizeof(int));   /* => 1 */
    return 0;
}
```

`sizeof` produces a `size_t`, an unsigned integer type declared in
`<stddef.h>` and also available through `<stdio.h>`. To print the
size itself, use `printf("%zu\n", sizeof(int))` <sup>C99</sup>.

<details>
<summary><strong>Under the hood</strong> · Does <code>sizeof</code> run the expression?</summary>

For an ordinary `int i`, `sizeof(i++)` gives the size of an `int`
and leaves `i` alone. C can work it out from the type. A
[variable length array](./10-arrays.md) <sup>C99</sup> can have a
size that depends on a value supplied while the program runs.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Floating-point types <sup>C89</sup>

Use `<float.h>` to look up **precision** and **range** separately.
A number can fit in the range even if its last digits need rounding.

| Type | Literal | Guaranteed decimal precision | Where to look |
|---|---|---|---|
| `float` | `1.25f` | At least 6 digits | `FLT_DIG`, `FLT_MIN`, `FLT_MAX` |
| `double` | `1.25` | At least 10 digits | `DBL_DIG`, `DBL_MIN`, `DBL_MAX` |
| `long double` | `1.25L` | At least 10 digits | `LDBL_DIG`, `LDBL_MIN`, `LDBL_MAX` |

- `DBL_MIN` is the smallest **positive normalized** `double`.
  The most negative finite value is `-DBL_MAX`.
- `DBL_EPSILON` is the gap between `1.0` and the next larger
  `double`. The gap between nearby values can change with magnitude.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Booleans, integer widths and complex numbers <sup>C99</sup>

When a true-or-false answer matters, `<stdbool.h>` supplies `bool`,
`true` and `false`. The underlying type is `_Bool`. Converting a
scalar value to it gives `0` if the value compares equal to zero
and `1` otherwise.

`stock.c` <sup>C99</sup>

```c
#include <stdbool.h>
#include <stdint.h>
#include <stdio.h>

int main(void)
{
    uint_least32_t units = 70000;
    bool available = units > 0;

    puts(available ? "In stock" : "Sold out");  /* => In stock */
    return 0;
}
```

| Need | Type |
|---|---|
| Exactly 32 unsigned bits with no padding | `uint32_t` from `<stdint.h>`, when provided |
| At least 32 unsigned bits | `uint_least32_t` from `<stdint.h>` |
| A fast signed integer with at least 16 bits | `int_fast16_t` from `<stdint.h>` |
| A signed type that can hold every signed integer value | `intmax_t` from `<stdint.h>` |
| A real part and an imaginary part | `double complex` from `<complex.h>`, as in `3.0 + 4.0 * I` |

For matching input and output formats, see
[the standard library](./27-standard-library.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [2. Compilation and linking](./2-compilation-and-linking.md) · [Contents](./README.md#contents) · [4. Variables and constants](./4-variables-and-constants.md) →
