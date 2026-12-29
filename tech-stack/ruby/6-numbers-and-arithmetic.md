<a id="readme-top"></a>

## Numbers and arithmetic

Use an `Integer` to count cups, a `Float` for a temperature reading
and a `Rational` to keep an exact fraction of a recipe.

### Numeric types and literals

| Class | Example | What does it represent? |
|---|---|---|
| `Integer` | `1_000` | A whole number |
| `Float` | `1.25`, `1.25e2` | A floating-point number |
| `Rational` | `1.25r` <sup>Ruby 2.1</sup> | The exact fraction 5/4 |
| `Complex` | `3 + 4i` <sup>Ruby 2.1</sup> | A real part of 3 and an imaginary part of 4 |

Integers grow as needed, subject to available memory. Older code
may mention `Fixnum` and `Bignum`. Ruby unified both into `Integer`
in <sup>Ruby 2.4</sup>.

```ruby
# frozen_string_literal: true

p 2**64           # => 18446744073709551616
p Rational(2, 8)  # => (1/4)
p 1.25r           # => (5/4)
p (3 + 4i).abs    # => 5.0
```

Underscores separate digits for readability. A prefix changes the
base. The following literals all represent the same integer.

| Decimal | Binary | Octal | Hexadecimal |
|---|---|---|---|
| `13` | `0b1101` | `0o15` | `0x0D` |

**Watch the leading zero.** The literal `010` is octal and equals
`8`. Use `0o10` to make the base explicit.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Division and remainders

**How many pairs can we make from seven cups?** With two integers,
`/` rounds the quotient down. Use `divmod` to get the number of
pairs and the leftover cups in one call.

```ruby
cups = 7

p cups / 2       # => 3
p cups.divmod(2) # => [3, 1]
p cups.fdiv(2)   # => 3.5
p cups.quo(2)    # => (7/2)
```

| Expression | Result | Rule |
|---|---|---|
| `7 / 2.0` | `3.5` | A float operand gives floating-point division here |
| `-7 / 2` | `-4` | Round down toward negative infinity |
| `-7 % 2` | `1` | A nonzero modulo has the divisor’s sign |
| `(-7).remainder(2)` | `-1` | A nonzero remainder has the dividend’s sign |
| `(-7).divmod(2)` | `[-4, 1]` | Return the floor quotient and modulo |

The last row balances because `-4 * 2 + 1` gives `-7`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Rounding and useful methods

| Method | Example | Result |
|---|---|---|
| Round down | `(-2.7).floor` | `-3` |
| Round up | `(-2.7).ceil` | `-2` |
| Drop the fraction toward zero | `(-2.7).truncate` | `-2` |
| Round to two decimal places | `1.236.round(2)` | `1.24` |
| Round a tie away from zero | `2.5.round` | `3` |
| Round a tie to the even neighbor <sup>Ruby 2.4</sup> | `2.5.round(half: :even)` | `2` |
| Take a square root | `Math.sqrt(10)` | `3.1622776601683795` |
| Take its integer floor <sup>Ruby 2.5</sup> | `Integer.sqrt(10)` | `3` |
| Write an integer in binary | `13.to_s(2)` | `"1101"` |
| Count the one bits <sup>Ruby 4.1</sup> | `13.bit_count` | `3` |

`bit_count` accepts nonnegative integers. In `1101`, three of the
four bits are ones.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Floating-point precision

A `Float` usually stores about 15 to 17 significant decimal digits.
A tiny rounding difference may be enough to change an equality test.

```ruby
p 0.1 + 0.2     # => 0.30000000000000004
p 0.1r + 0.2r   # => (3/10)
```

For measured values, choose a tolerance in the units of the problem.
For example, `(actual - target).abs <= 0.01` accepts a difference
of at most one hundredth. For an exact fraction, start with a
`Rational`.

<details>
<summary><strong>Under the hood</strong> · Why does the extra 4 appear?</summary>

In decimal, 1/3 needs infinitely many digits. In binary, 1/10 has
the same problem. Ruby stores a nearby representable value for
`0.1`. Adding two approximations can put the result just above
`0.3`.

`0.1.to_r` gives the exact fraction of the float already stored.
`0.1r` starts with the exact fraction 1/10.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Limits and special values

| Constant | Meaning on a typical 64-bit floating-point system |
|---|---|
| `Float::MAX` | Largest finite positive float, about 1.80 × 10<sup>308</sup> |
| `Float::MIN` | Smallest positive **normal** float, about 2.23 × 10<sup>−308</sup> |
| `Float::EPSILON` | Gap between `1.0` and the next larger float, about 2.22 × 10<sup>−16</sup> |
| `Float::INFINITY` | Positive infinity |
| `Float::NAN` | An undefined numeric result, such as `0.0 / 0.0` |

`-Float::MAX` is the most negative finite float. Smaller positive
values than `Float::MIN` can exist with reduced precision. These
are called **subnormal** numbers.

**What happens when we divide by zero?** Integer division such as
`1 / 0` raises `ZeroDivisionError`. Floating-point division can
produce infinity or `NaN`.

```ruby
p 1.0 / 0.0           # => Infinity
p 1.0 / -0.0          # => -Infinity
p (0.0 / 0.0).nan?    # => true
p (1.0 / 0.0).finite? # => false
```

A tiny negative result can round to `-0.0`. Keeping its sign lets
division distinguish the two directions of infinity. Use `nan?` to
detect `NaN` because `NaN` compares unequal even to itself.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [5. Control flow](./5-control-flow.md) · [Contents](./README.md#contents) · [7. Strings, symbols and regular expressions](./7-strings-symbols-and-regexp.md) →
