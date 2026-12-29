<!-- TODO:
  - For matching input and output formats, see
    [the standard library](./x-standard-library.md).

  - To print the size itself, use `printf("%zu\n", sizeof(int))`
    <sup>C99</sup>.
-->

<a id='top'></a>

## Data types

A *type* tells us which **values** an object can hold and which **operations**
we can use.

### Integer types <sup>C89</sup>

These are the **minimum guaranteed ranges**; the macros in
`<limits.h>` give us the actual limits of our implementation.
Choose an integer type based on the range you need, since the
same `int` type can have **different limits on different machines**.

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

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Integer widths <sup>C99</sup>

Since standard integer types such as `int` and `long` can have
different widths across implementations, `<stdint.h>` provides
integer types that let us specify how many bits we need, whether
the width must be exact or simply meet a minimum requirement.

Use the limit macros in `<stdint.h>` to look up the actual limits of these 
types.

| Category | Signed | Unsigned | Meaning |
|---|---|---|---|
| Exact-width | `intN_t` | `uintN_t` | Exactly $N$ bits, with no padding bits |
| Minimum-width | `int_leastN_t` | `uint_leastN_t` | Smallest available type with at least $N$ bits |
| Fastest minimum-width | `int_fastN_t` | `uint_fastN_t` | Type chosen for speed, with at least $N$ bits |
| Greatest-width | `intmax_t` | `uintmax_t` | Type capable of representing every value of the corresponding signed or unsigned integer types |

Here, $N$ specifies the requested width in bits, commonly
8, 16, 32 or 64.

- **Exact-width types** are optional. For example, `uint32_t`
  is provided when a suitable unsigned 32-bit integer type
  exists. Signed exact-width types use two's complement.
- **Minimum-width types** may be wider than requested.
  For example, `uint_least32_t` may have 32 or more bits.
- **Fastest minimum-width types** prioritize execution speed
  rather than storage size. For example, `int_fast16_t`
  may be 32 bits wide if that type is generally faster.
- **Greatest-width types** provide the widest available
  integer value ranges without specifying a fixed width.

<!-- 
  TODO: 

  - Many systems support −32,768 in a 16-bit `short`. Both editions
    allow signed representations without that extra negative value.
-->

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Floating-point types <sup>C89</sup>

Use `<float.h>` to look up **precision** and **range** separately.
Precision is measured in significant decimal digits, counted
from the first nonzero digit regardless of the decimal point's
position. For example, `123.456` and `0.00123456` both have six
significant digits. The integer and fractional parts share the
available precision, so a value may be within the type's range
but still require rounding.

| Type | Literal | Guaranteed precision | Precision macro | Min. positive normalized | Max. finite | Spacing at 1 |
|---|---|---|---|---|---|---|
| `float` | `1.25f` | At least 6 digits | `FLT_DIG` | `FLT_MIN` | `FLT_MAX` | `FLT_EPSILON` |
| `double` | `1.25` | At least 10 digits | `DBL_DIG` | `DBL_MIN` | `DBL_MAX` | `DBL_EPSILON` |
| `long double` | `1.25L` | At least 10 digits | `LDBL_DIG` | `LDBL_MIN` | `LDBL_MAX` | `LDBL_EPSILON` |

<!-- TODO: may require further explanation -->
- `DBL_MIN` is the smallest **positive normalized** `double`,
  not the most negative value, which is `-DBL_MAX`. Some
  implementations also support subnormal values, allowing
  numbers closer to zero at the cost of precision.
- `DBL_EPSILON` is the distance between `1.0` and the next
  larger representable `double`. This distance is not constant
  throughout the range. For example, in a hypothetical decimal
  floating-point system with three significant digits, the
  distance between `1.00` and `1.01` is `0.01`, while the
  distance between `10.0` and `10.1` is `0.1`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Boolean type <sup>C99</sup>

When a true-or-false answer matters, `<stdbool.h>` supplies `bool`:
`true`, `false`. The underlying type is `_Bool`. Converting a
scalar value to it gives `0` if the value compares equal to zero
and `1` otherwise.

<p align='right'>(<a href='#top'>back to top</a>)</p>

<!-- TODO: Complex numbers (C99) -->

### Bytes and `sizeof` <sup>C89</sup>

The `sizeof` operator measures the storage occupied by a type
or object in **bytes**. In C, a `char` always occupies exactly
one byte, but a byte is not necessarily eight bits. The `CHAR_BIT`
macro from `<limits.h>` tells us how many bits a byte contains,
with a **guaranteed minimum of eight**.

To obtain the storage size of a type in bits, multiply its
size in bytes by `CHAR_BIT`.

`sizeof` produces a `size_t`, an unsigned integer type declared in
`<stddef.h>` and also available through `<stdio.h>`.

<!-- TODO:
  - Move to operators and expressions:

<details>
  <summary>
    <strong>Under the hood</strong> · Does <code>sizeof</code> run the expression?
  </summary>

  For an ordinary `int i`, `sizeof(i++)` gives the size of an `int`
  and leaves `i` alone. C can work it out from the type. A
  [variable length array](./x-arrays.md) <sup>C99</sup> can have a
  size that depends on a value supplied while the program runs.
</details>

-->

<p align='right'>(<a href='#top'>back to top</a>)</p>

---
