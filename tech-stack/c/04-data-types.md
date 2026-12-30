<a id='top'></a>

## Data types

A *type* tells us which **values** an object can hold and which **operations**
we can use.

### Integer types

These are the **minimum guaranteed ranges**. The macros in
`<limits.h>` give us the actual limits of our implementation.
Choose an integer type based on the range you need, since the
same `int` type can have **different limits on different machines**.

<table>
  <thead>
    <tr>
      <th>Type</th>
      <th>Must cover at least</th>
      <th>Lower and upper limits</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>signed char</code></td>
      <td>−127 to 127</td>
      <td><code>SCHAR_MIN</code>, <code>SCHAR_MAX</code></td>
    </tr>
    <tr>
      <td><code>unsigned char</code></td>
      <td>0 to 255</td>
      <td><code>0</code>, <code>UCHAR_MAX</code></td>
    </tr>
    <tr>
      <td><code>short</code></td>
      <td>−32,767 to 32,767</td>
      <td><code>SHRT_MIN</code>, <code>SHRT_MAX</code></td>
    </tr>
    <tr>
      <td><code>unsigned short</code></td>
      <td>0 to 65,535</td>
      <td><code>0</code>, <code>USHRT_MAX</code></td>
    </tr>
    <tr>
      <td><code>int</code></td>
      <td>−32,767 to 32,767</td>
      <td><code>INT_MIN</code>, <code>INT_MAX</code></td>
    </tr>
    <tr>
      <td><code>unsigned int</code></td>
      <td>0 to 65,535</td>
      <td><code>0</code>, <code>UINT_MAX</code></td>
    </tr>
    <tr>
      <td><code>long</code></td>
      <td>−2,147,483,647 to 2,147,483,647</td>
      <td><code>LONG_MIN</code>, <code>LONG_MAX</code></td>
    </tr>
    <tr>
      <td><code>unsigned long</code></td>
      <td>0 to 4,294,967,295</td>
      <td><code>0</code>, <code>ULONG_MAX</code></td>
    </tr>
    <tr>
      <td><code>long long</code> <sup>C99</sup></td>
      <td>−9,223,372,036,854,775,807 to 9,223,372,036,854,775,807</td>
      <td><code>LLONG_MIN</code>, <code>LLONG_MAX</code></td>
    </tr>
    <tr>
      <td><code>unsigned long long</code> <sup>C99</sup></td>
      <td>0 to 18,446,744,073,709,551,615</td>
      <td><code>0</code>, <code>ULLONG_MAX</code></td>
    </tr>
  </tbody>
</table>

- `short` means `short int`, `long` means `long int` and `unsigned`
  alone means `unsigned int`.
- Plain `char` is a distinct type. Its range matches either `signed char`
  or `unsigned char`. Check `CHAR_MIN` and `CHAR_MAX`.
- Many systems support −32,768 in a 16-bit `short`. Both editions
  also allow representations whose minimum is −32,767.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Integer widths <sup>C99</sup>

Since standard integer types such as `int` and `long` can have
different widths across implementations, `<stdint.h>` provides
integer types that let us specify how many bits we need, whether
the width must be exact or simply meet a minimum requirement.

Use the limit macros in `<stdint.h>` to check each type's range.

<table>
  <thead>
    <tr>
      <th>Category</th>
      <th>Signed</th>
      <th>Unsigned</th>
      <th>Meaning</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Exact-width</td>
      <td><code>intN_t</code></td>
      <td><code>uintN_t</code></td>
      <td>Exactly <var>N</var> bits, with no padding bits</td>
    </tr>
    <tr>
      <td>Minimum-width</td>
      <td><code>int_leastN_t</code></td>
      <td><code>uint_leastN_t</code></td>
      <td>Smallest available type with at least <var>N</var> bits</td>
    </tr>
    <tr>
      <td>Fastest minimum-width</td>
      <td><code>int_fastN_t</code></td>
      <td><code>uint_fastN_t</code></td>
      <td>Type chosen for speed, with at least <var>N</var> bits</td>
    </tr>
    <tr>
      <td>Greatest-width</td>
      <td><code>intmax_t</code></td>
      <td><code>uintmax_t</code></td>
      <td>
        Type capable of representing every value of the corresponding signed or
        unsigned integer types
      </td>
    </tr>
  </tbody>
</table>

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

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Floating-point types

Use `<float.h>` to look up **precision** and **range** separately.
Precision is measured in significant decimal digits, counted
from the first nonzero digit regardless of the decimal point's
position. For example, `123.456` and `0.00123456` both have six
significant digits. The integer and fractional parts share the
available precision, so a value may be within the type's range
but still require rounding.

<table>
  <thead>
    <tr>
      <th>Type</th>
      <th>Literal</th>
      <th>Guaranteed precision</th>
      <th>Precision macro</th>
      <th>Min. positive normalized</th>
      <th>Max. finite</th>
      <th>Spacing at 1</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>float</code></td>
      <td><code>1.25f</code></td>
      <td>At least 6 digits</td>
      <td><code>FLT_DIG</code></td>
      <td><code>FLT_MIN</code></td>
      <td><code>FLT_MAX</code></td>
      <td><code>FLT_EPSILON</code></td>
    </tr>
    <tr>
      <td><code>double</code></td>
      <td><code>1.25</code></td>
      <td>At least 10 digits</td>
      <td><code>DBL_DIG</code></td>
      <td><code>DBL_MIN</code></td>
      <td><code>DBL_MAX</code></td>
      <td><code>DBL_EPSILON</code></td>
    </tr>
    <tr>
      <td><code>long double</code></td>
      <td><code>1.25L</code></td>
      <td>At least 10 digits</td>
      <td><code>LDBL_DIG</code></td>
      <td><code>LDBL_MIN</code></td>
      <td><code>LDBL_MAX</code></td>
      <td><code>LDBL_EPSILON</code></td>
    </tr>
  </tbody>
</table>

- `DBL_MIN` is the smallest **positive normalized** `double`.
  Systems with subnormal numbers can represent values even closer
  to zero with fewer significant digits. The most negative finite
  `double` is `-DBL_MAX`.
- `DBL_EPSILON` is the gap between `1.0` and the next larger
  representable `double`. The gap changes with magnitude. In a
  decimal system with three significant digits, the step from
  `1.00` to `1.01` is `0.01`, while the step from `10.0` to `10.1`
  is `0.1`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Boolean type <sup>C99</sup>

The header `<stdbool.h>` supplies `bool`, `true` and `false`.
The underlying type is `_Bool`. Converting a scalar value to it gives
`0` if the value compares equal to zero and `1` otherwise.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Complex numbers <sup>C99</sup>

A complex number has a **real part** and an **imaginary part**.
C provides `float _Complex`, `double _Complex` and `long double _Complex`.
In `<complex.h>`, the macro `complex` expands to `_Complex` and `I`
represents the imaginary unit.

With `double complex z = 2.0 + 3.0 * I;`, `creal(z)` returns `2.0`
and `cimag(z)` returns `3.0`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Bytes and `sizeof`

The `sizeof` operator measures the storage occupied by a type
or object in **bytes**. In C, a `char` always occupies exactly
one byte, but a byte is not necessarily eight bits. The `CHAR_BIT`
macro from `<limits.h>` tells us how many bits a byte contains,
with a **guaranteed minimum of eight**.

To obtain the storage size of a type in bits, multiply its
size in bytes by `CHAR_BIT`.

`sizeof` produces a `size_t`, an unsigned integer type declared in
`<stddef.h>` and also available through `<stdio.h>`. To print it, use
`printf("%zu\n", sizeof(int))` <sup>C99</sup>. See the other
[format specifiers](./18-standard-input-and-output.md#printing-values).

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Type conversions and casts

A **conversion** produces a value of another type. C can convert values
implicitly. A **cast** requests a conversion explicitly with `(type)expr`.
Its position determines which operation uses the new type.

| Expression | Result | When the conversion happens |
|---|---|---|
| `5 / 2` | `2` | Both operands are integers. |
| `(double)(5 / 2)` | `2.0` | After integer division. |
| `(double)5 / 2` | `2.5` | Before division. |

For two `int` operands, `(long)(a * b)` cannot prevent overflow in
the multiplication. `(long)a * b` performs it in `long`. The product
must still fit in that type.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Integer promotions

Before many operations, C promotes small integers to `int` if it can
represent the **entire range** of their type. Otherwise, it uses
`unsigned int`.

| Original type | Promoted type |
|---|---|
| `signed char`, `short` | `int` |
| `char`, `unsigned char`, `unsigned short` | `int` or `unsigned int` |
| `_Bool` <sup>C99</sup> | `int` |

With 8-bit bytes, two `unsigned char` values of `200` add up to an
`int` of `400`. Storing the result in an `unsigned char` yields `144`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Usual arithmetic conversions

Operators such as `+`, `*` and `<` convert their operands to a common
type. For real floating-point and standard integer types, apply these
rules in order.

1. If either operand is floating point, use the widest type present
   in the order `long double`, `double`, `float`.
2. Otherwise, apply integer promotions. For the same signedness,
   choose the higher rank. `long` outranks `int`, and
   `long long` <sup>C99</sup> outranks both.
3. For mixed signs, use the unsigned type if its rank is at least
   as high as the signed type's.
4. Otherwise, use the signed type if it covers the unsigned type's
   entire range. If it cannot, use its unsigned counterpart.

`-1 < 1U` is false. The two types have equal rank, so `-1` converts
to `UINT_MAX`. Before converting a signed index to `size_t`, check
that it is nonnegative and fits in `size_t`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Range and precision

Check the original value against the destination's limits before
narrowing. A cast performs no range check.

- **Integer to unsigned integer.** The value wraps modulo one more
  than the destination's maximum.
- **Integer to signed integer.** An out-of-range result is
  implementation-defined. C99 also permits an implementation-defined
  signal.
- **Finite floating point to integer.** The fractional part is
  discarded toward zero. If the whole part is out of range, the
  behavior is undefined. The [Boolean type](#boolean-type-c99)
  <sup>C99</sup> has its own rule.
- **Integer to floating point.** A large value may fit but lose precision.

To turn text into an integer, parse it with
[`strtol`](./19-error-handling-and-assertions.md#reading-errno).

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [03. Preprocessor and macros](./03-preprocessor-and-macros.md) ·
[Contents](./README.md#contents) ·
[05. Variables](./05-variables.md) →
