<a id="readme-top"></a>

## Numbers and arithmetic

A price in whole cents, a measured weight and a third of a recipe
have different precision requirements. Choose the number type
before choosing how to display it.

### Numeric types and literals

| Type | Example | Use it for |
|---|---|---|
| `int` | `1_000`, `0b1010`, `0o12`, `0xA` | Counts, bit masks, whole cents |
| `float` | `2.5`, `1e-3` | Measurements with a tolerance |
| `complex` | `2 + 3j` | A real and an imaginary part |
| `decimal.Decimal` | `Decimal("2.50")` | Decimal arithmetic with an explicit rounding policy |
| `fractions.Fraction` | `Fraction(1, 3)` | Exact ratios of integers |

```python
print(int("ff", 16), bin(10), hex(10))  # => 255 0b1010 0xa
print((2**100).bit_length())  # => 101
print(abs(3 + 4j))  # => 5.0
```

`int` has arbitrary precision subject to available memory. Mixing
an integer and a float in addition produces a float and can lose
precision. Complex numbers support equality but have no natural
`<` ordering in Python.

<details>
<summary><strong>Under the hood</strong> · How much space does a number take?</summary>

**CPython** stores an integer's magnitude in a variable number of
digits, typically 30 bits each. `sys.int_info.bits_per_digit`
reports the size. Doubling the bit length eventually doubles the
space for those digits. Adding large integers can touch every
digit. A float stores a C `double`, usually IEEE 754 binary64,
with 53 bits of precision. Both objects also need bookkeeping.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Division and remainders

```python
print(7 / 2, 7 // 2)  # => 3.5 3
print(int(-3.5), -7 // 2)  # => -3 -4
print(divmod(-7, 2))  # => (-4, 1)
print(-(-13 // 6))  # => 3
```

For integers, `//` rounds down. `int` discards a fractional part
toward zero. `divmod(a, b)` returns the quotient `q` and remainder
`r` with `a == b * q + r`. A nonzero remainder has the sign of
`b`. For positive box sizes, `-(-items // size)` rounds up without
converting large counts to floats. Division by zero raises
`ZeroDivisionError` for these built-in types.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Comparing measurements

```python
import math

total = 0.1 + 0.2
print(total)  # => 0.30000000000000004
print(math.isclose(total, 0.3, rel_tol=1e-9))  # => True
print(math.isclose(1e-12, 0, abs_tol=1e-10))  # => True
print(math.isnan(float("nan")))  # => True
print(math.isfinite(float("inf")))  # => False
```

Most decimal fractions have no exact finite binary representation.
Choose a tolerance from the measurement. Relative tolerance alone
is rarely helpful near zero. Use `math.fsum` to reduce accumulated
rounding error in a sum. A NaN compares unequal even to itself.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Rounding a price

```python
from decimal import ROUND_HALF_UP, Decimal
from fractions import Fraction

print(round(2.5), round(3.5))  # => 2 4
price = Decimal("2.675")
print(price.quantize(Decimal("0.01"), rounding=ROUND_HALF_UP))  # => 2.68
print(Fraction(1, 3) * 3)  # => 1
```

`round` on floats chooses the even neighbor for an exact tie.
`Decimal(2.675)` would preserve the approximation already in the
float. Start from text. Decimal operations use a precision context.
Fractions keep numerator and denominator as integers, which can
grow large even when the ratio stays small.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [6. Control flow and pattern matching](./6-control-flow-and-pattern-matching.md) · [Contents](./README.md#contents) · [8. Strings and Unicode](./8-strings-and-unicode.md) →
