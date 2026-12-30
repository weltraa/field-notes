<a id='top'></a>

## Numbers and arithmetic

Ruby's numeric classes share the superclass `Numeric`. The choice
of class affects precision, division and how Ruby handles zero.

### Numeric types and literals

| Class | Example | Meaning |
|---|---|---|
| `Integer` | `1_000` | A whole number |
| `Float` | `1.25`, `1.25e2` | A floating-point number |
| `Rational` | `1.25r` <sup>Ruby 2.1</sup> | The exact fraction 5/4 |
| `Complex` | `3 + 4i` <sup>Ruby 2.1</sup> | Real part 3, imaginary part 4 |

Integers grow as needed, subject to available memory and interpreter
limits. Ruby unified the former `Fixnum` and `Bignum` classes into
`Integer` <sup>Ruby 2.4</sup>.

```ruby
p 2**64          # => 18446744073709551616
p Rational(2, 8) # => (1/4)
p 1.25r          # => (5/4)
p (3 + 4i).abs   # => 5.0
```

Underscores separate digits for readability. These integer literals
represent the same value in different bases.

| Decimal | Binary | Octal | Hexadecimal |
|---|---|---|---|
| `13` | `0b1101` | `0o15` | `0x0D` |

A leading zero also selects octal. The literal `010` equals `8`.
Write `0o10` to make the base explicit.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Division and remainders

With two integers, `/` rounds the quotient down toward negative
infinity. Use `fdiv` for a floating-point result or `quo` for an
exact rational result from integers.

```ruby
p 7 / 2       # => 3
p 7 / 2.0     # => 3.5
p 7.fdiv(2)   # => 3.5
p 7.quo(2)    # => (7/2)
p 7.divmod(2) # => [3, 1]
```

| Expression | Result | Rule |
|---|---|---|
| `-7 / 2` | `-4` | Round down |
| `-7 % 2` | `1` | Nonzero modulo has the divisor's sign |
| `(-7).remainder(2)` | `-1` | Nonzero remainder has the dividend's sign |
| `(-7).divmod(2)` | `[-4, 1]` | Return quotient and modulo |

The last row satisfies `-7 == -4 * 2 + 1`. For integers `a` and
nonzero `b`, the identity is `a == (a / b) * b + a % b`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Rounding and useful methods

| Goal | Expression | Result |
|---|---|---|
| Round down | `(-2.7).floor` | `-3` |
| Round up | `(-2.7).ceil` | `-2` |
| Drop the fraction toward zero | `(-2.7).truncate` | `-2` |
| Round to two decimal places | `1.236.round(2)` | `1.24` |
| Round a tie away from zero | `2.5.round` | `3` |
| Round a tie to the even neighbor | `2.5.round(half: :even)` | `2` |
| Take a square root | `Math.sqrt(10)` | `3.1622776601683795` |
| Take its integer floor | `Integer.sqrt(10)` | `3` |
| Write in binary | `13.to_s(2)` | `"1101"` |
| Count set bits | `13.bit_count` | `3` |

- The `half:` option <sup>Ruby 2.4</sup> controls how `round` handles ties.
- `Integer.sqrt` <sup>Ruby 2.5</sup> computes the integer square root
  directly, even for integers too large to represent exactly as floats.
- `Integer#bit_count` <sup>Ruby 4.1</sup> counts ones in the binary
  representation of a nonnegative integer. The digits `1101` contain
  three ones.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Floating-point precision

**CRuby** uses the platform's C `double` for `Float`. On a typical
IEEE 754 binary64 system, normal values have 53 bits of precision.
Many decimal fractions, including one tenth, need infinitely many
binary digits. Adding rounded approximations can change the result
of an equality test.

```ruby
p 0.1 + 0.2   # => 0.30000000000000004
p 0.1r + 0.2r # => (3/10)
p 0.1.to_r    # => (3602879701896397/36028797018963968)
p 0.1r        # => (1/10)
```

`to_r` preserves the exact value of the float already stored.
To start with an exact decimal fraction, use a rational literal.
For measured quantities, choose a tolerance that fits the scale
and units, as in `(actual - target).abs <= 0.01`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Limits and special values

| Constant | Meaning | Typical binary64 value |
|---|---|---|
| `Float::MAX` | Largest finite value | ≈ 1.80 × 10³⁰⁸ |
| `Float::MIN` | Smallest positive normal value | ≈ 2.23 × 10⁻³⁰⁸ |
| `Float::EPSILON` | Gap from 1.0 to the next larger value | ≈ 2.22 × 10⁻¹⁶ |
| `Float::INFINITY` | Positive infinity | `Infinity` |
| `Float::NAN` | Invalid numeric result | `NaN` |

`-Float::MAX` is the most negative finite float. Positive values
below `Float::MIN` are **subnormal** and have reduced precision.
The smallest positive binary64 value is 2⁻¹⁰⁷⁴.

Integer division by zero raises `ZeroDivisionError`. Floating-point
division can produce infinity or `NaN`.

```ruby
p 1.0 / 0.0           # => Infinity
p 1.0 / -0.0          # => -Infinity
p (0.0 / 0.0).nan?    # => true
p (1.0 / 0.0).finite? # => false
```

A tiny negative result can round to `-0.0`. Its sign determines the
sign of the infinity in the second expression. Use `nan?` to detect
`NaN` because `Float::NAN == Float::NAN` is `false`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [05. Expressions and operators](./05-expressions-and-operators.md) ·
[Contents](./README.md#contents) ·
[07. Strings and encoding](./07-strings-and-encoding.md) →
