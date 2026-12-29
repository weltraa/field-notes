<a id="readme-top"></a>

## Type conversions and casting

A **conversion** changes the type of a value. C performs many
conversions automatically. A **cast** requests one explicitly
by putting the destination type in parentheses before the expression.

### Choosing where to cast <sup>C89</sup>

If five liters fill two containers equally, how much goes into
each one? The answer depends on when we switch to floating point.

`share.c` <sup>C89</sup>

```c
#include <stdio.h>

int main(void)
{
    int liters = 5;
    int containers = 2;
    double share = liters / containers;

    printf("%.1f\n", share);                         /* => 2.0 */
    printf("%.1f\n", (double)(liters / containers)); /* => 2.0 */
    printf("%.1f\n", (double)liters / containers);   /* => 2.5 */
    return 0;
}
```

1. Both operands are integers. Integer division gives `2`, then
   initializing `share` converts that result to `double`.
2. Casting the quotient happens after the division. The fraction
   is already gone.
3. Casting one operand first makes C convert the other to `double`
   before dividing. The variables themselves remain integers.

This also matters for multiplication. With two `int` values,
`(long)(a * b)` comes too late if the product overflows `int`.
`(long)a * b` does the multiplication in `long`. Check that the
product fits there too.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Integer promotions <sup>C89</sup>

Small integer types often take part in arithmetic as `int`.
The **integer promotions** consider the entire range of the
source type.

| Original type | Type used for the promoted value |
|---|---|
| `signed char`, `short` | `int` |
| `unsigned char`, `unsigned short`, plain `char` | `int` if all values fit, otherwise `unsigned int` |
| `_Bool` <sup>C99</sup> | `int` |

For example, with 8-bit bytes and a 16-bit `int`, adding two
`unsigned char` values of `200` gives an `int` of `400`.
Storing it back into an `unsigned char` converts it to `144`.

<details>
<summary><strong>Under the hood</strong> · Why can we subtract <code>'0'</code> from a digit?</summary>

The characters `'0'` through `'9'` have consecutive values in C's
execution character set. After checking `ch >= '0' && ch <= '9'`,
`ch - '0'` gives the digit's numeric value. This works even on
machines that use a different character encoding from ASCII.
The letters of the alphabet have no such guarantee.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Finding a common type <sup>C89</sup>

For operations such as `+`, `*` and `<`, the **usual arithmetic
conversions** bring both operands to a common type. For real numbers
and the standard integer types, work through these rules in order.

1. If either operand is floating point, choose the first type present
   in this list — `long double`, `double`, `float`.
2. Otherwise, apply the integer promotions. If both have the same
   signedness, use the higher-ranked type. `long` outranks `int`.
   `long long` <sup>C99</sup> outranks both.
3. For mixed signs, use the unsigned type if its rank is at least
   as high as the signed type's.
4. Otherwise, use the signed type if it covers every value of the
   unsigned type. If it can't, use the unsigned counterpart of that
   higher-ranked signed type.

**Why is `-1 < 1U` false?** `int` and `unsigned int` have equal
rank. Converting `-1` to `unsigned int` gives `UINT_MAX`. For a
signed index and an unsigned length, check `index >= 0` before
comparing `(size_t)index` with the length, and make sure the
nonnegative index fits in `size_t`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Conversions that can lose information <sup>C89</sup>

| Conversion | What to watch for |
|---|---|
| Integer to unsigned integer | The value wraps modulo one more than the destination maximum. `(unsigned int)-1` gives `UINT_MAX`. |
| Integer to signed integer | An out-of-range result is implementation-defined. An implementation-defined signal is also permitted <sup>C99</sup>. |
| Finite floating value to an integer other than `_Bool` | Discard the fractional part toward zero. If the remaining value doesn't fit, behavior is undefined. |
| Integer to floating point | A large integer may be in range yet lose precision. |
| Scalar to `_Bool` <sup>C99</sup> | A value equal to zero becomes `0`. Any other value becomes `1`. For example, `(_Bool)0.5` is `1`, while `(int)0.5` is `0`. |

**Can we check before narrowing?** Test the original value against
the destination's [limits](./3-data-types-and-limits.md) before
converting it. A cast alone gives us no portable range check.

`quantity.c` <sup>C89</sup>

```c
#include <limits.h>
#include <stdio.h>

int main(void)
{
    long requested = 250L;

    if (requested >= 0 && requested <= INT_MAX) {
        int quantity = (int)requested;
        printf("%d\n", quantity);  /* => 250 */
    }
    return 0;
}
```

To read a number from text, use a parsing function such as
[`strtol`](./25-command-line-arguments.md). A cast cannot parse
the characters in `"250"`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [5. Operators and expressions](./5-operators-and-expressions.md) · [Contents](./README.md#contents) · [7. Control flow](./7-control-flow.md) →
