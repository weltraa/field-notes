<a id="readme-top"></a>

## Operators and expressions

An **expression** can compute a value, change an object or do both.
For example, `cups + 1` computes a value and `++cups` also changes
the number of cups.

### Arithmetic and assignment

| Expression | Result | Rule |
|---|---|---|
| `7 + 2 * 3` | `13` | Multiplication binds more tightly than addition. |
| `7 / 2` | `3` | Integer division discards the fractional part. |
| `-7 / 2` | `-3` | Truncation goes toward zero. |
| `-7 % 2` | `-1` | A nonzero remainder has the sign of the dividend. |
| `7 / 2.0` | `3.5` | One floating-point operand changes the division. |

Before integer division or remainder, the divisor must be nonzero
and the quotient must fit. Dividing the most negative `int` by `-1`
fails the second test.

Start each row below with `int cups{3};`.

| Expression | Value read from the expression | New `cups` |
|---|---|---|
| `cups == 7` | `false` | `3` |
| `cups = 7` | `7` | `7` |
| `cups += 2` | `5` | `5` |
| `++cups` | `4` | `4` |
| `cups++` | `3` | `4` |

Use prefix `++it` when the previous value is unnecessary. An
[iterator](./32-iterators.md) may need a copy to return the old
position. For ordinary integers, an unused old value is typically
optimized away.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Comparisons and short-circuiting

`==`, `!=`, `<`, `<=`, `>` and `>=` compare two values. To test
a range, combine two comparisons with `&&`. Writing `0 < n < 5`
first produces a boolean, then compares that boolean with `5`.

`servings.cpp`

```cpp
#include <print>

[[nodiscard]] constexpr bool divides_evenly(int cups, int guests)
{
    return guests > 0 && cups % guests == 0;
}

int main()
{
    std::println("{}", divides_evenly(6, 0)); // => false
    std::println("{}", divides_evenly(6, 3)); // => true
}
```

- Built-in `a && b` skips `b` when `a` is false. The example skips
  the remainder calculation when there are no guests.
- Built-in `a || b` skips `b` when `a` is true.
- `!a` negates the truth value of `a`.
- `test ? a : b` evaluates just the selected branch.
- `a <=> b` gives a comparison category. We can test it against
  zero for less, equal or greater. Floating-point operands can
  also be unordered, as with a NaN.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Bit operations

For a collection of flags, use an unsigned value. The expression
`1u << 2` selects the third bit from the right.

| Task | Expression |
|---|---|
| Test any selected bit | `(flags & mask) != 0` |
| Test every selected bit | `(flags & mask) == mask` |
| Set bits | `flags \|= mask` |
| Clear bits | `flags &= ~mask` |
| Toggle bits | `flags ^= mask` |
| Shift right by two places | `flags >> 2` |

A shift count must be nonnegative and smaller than the width of
the promoted left operand. For a fixed set of individually numbered
bits, `std::bitset<N>` offers `test`, `set`, `reset` and `count`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Grouping and evaluation order

Read these common operators from strongest binding to weakest.
Parentheses let us choose a different grouping.

| Group | Operators |
|---|---|
| Postfix | `()` `[]` `.` `->` `++` `--` |
| Unary | `++` `--` `+` `-` `!` `~` `*` `&` `sizeof` |
| Arithmetic | `* / %` then `+ -` |
| Shifts | `<< >>` |
| Comparisons | `<=>` then `< <= > >=` then `== !=` |
| Bitwise | `&` then `^` then `\|` |
| Logical | `&&` then `\|\|` |
| Conditional and assignment | `?:` `=` `+=` and other assignments |
| Comma | `,` |

<details>
<summary><strong>Under the hood</strong> · Does the left side run first?</summary>

`a - b - c` groups as `(a - b) - c`. That says how to combine the
values. In `first() + second()`, either call can run first.
Writing `i++ + i++` even gives two unsequenced changes to `i`,
which causes [undefined behavior](./46-undefined-behavior-and-portability.md).
Use separate statements when the order matters.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [6. Type deduction](./6-type-deduction.md) · [Contents](./README.md#contents) · [8. Type conversions and casting](./8-type-conversions-and-casting.md) →
