<a id='top'></a>

## Expressions and operators

An *expression* can compute a value, have a side effect or do both.
For example, `n + 1` computes a new value and `++n` also modifies `n`.

### Arithmetic and assignment

| Expression | Result | Rule |
|---|---|---|
| `7 + 2 * 3` | `13` | Multiplication binds more tightly than addition. |
| `7 / 2` | `3` | Integer division discards the fraction. |
| `-7 / 2` | `-3` | The quotient truncates toward zero. |
| `-7 % 2` | `-1` | A nonzero remainder has the dividend's sign. |
| `7 / 2.0` | `3.5` | The operands use floating-point division. |

Integer division and remainder require a nonzero divisor and a
representable quotient. Dividing the most negative `int` by `-1`
violates the second requirement, even when we only request `%`.

Each row below starts with `int n{3};`.

| Expression | Value read from the expression | New `n` |
|---|---|---|
| `n == 7` | `false` | `3` |
| `n = 7` | `7` | `7` |
| `n += 2` | `5` | `5` |
| `++n` | `4` | `4` |
| `n++` | `3` | `4` |

A compound assignment such as `a[i] += 2` evaluates the left operand
once. Use prefix `++it` when the previous position is unnecessary.
An [iterator](./37-iterators.md) may need a copy to return that old
position. For integers the optimizer typically removes an unused copy.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Comparisons and short-circuiting

`==`, `!=`, `<`, `<=`, `>` and `>=` compare values. Test a range with
`0 < n && n < 5`. Writing `0 < n < 5` first produces a boolean and
then compares that boolean with `5`.

```cpp
#include <print>

constexpr bool divisible(int value, int divisor)
{
    return divisor > 0 && value % divisor == 0;
}

int main()
{
    std::println("{}", divisible(6, 0)); // => false
    std::println("{}", divisible(6, 3)); // => true
}
```

The function accepts only positive divisors. Built-in `&&` skips the
remainder calculation when the first condition is false.

| Expression | Evaluation |
|---|---|
| `a && b` | Evaluate `b` only if `a` is true. |
| `a \|\| b` | Evaluate `b` only if `a` is false. |
| `!a` | Negate the truth value of `a`. |
| `test ? a : b` | Evaluate only the chosen branch. |

These short-circuit rules apply to the built-in logical operators.
An [overloaded operator](./23-operator-overloading.md) such as a
user-defined `operator&&` receives both evaluated operands.

The **three-way comparison** `a <=> b` <sup>C++20</sup> yields a
comparison category for built-in numeric operands. Compare the result
with zero for less, equal or greater. Floating-point values can also
be unordered, as with NaN. Include `<compare>` for the category types.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Bit operations

Use an unsigned value for flags. A **mask** selects the bits to
inspect or change. For example, `1U << 2` selects the third bit
from the right.

| Task | Expression |
|---|---|
| Test any selected bit | `(flags & mask) != 0` |
| Test every selected bit | `(flags & mask) == mask` |
| Set bits | `flags \|= mask` |
| Clear bits | `flags &= ~mask` |
| Toggle bits | `flags ^= mask` |
| Shift right by two positions | `flags >> 2` |

A shift count must be nonnegative and smaller than the width of the
promoted left operand. For a fixed number of individually numbered
bits, `std::bitset<N>` <sup>C++98</sup> from `<bitset>` provides
`test`, `set`, `reset` and `count`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Grouping and evaluation order

Read these common operators from strongest binding to weakest.
Parentheses make the intended grouping explicit.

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

**Associativity** groups `a - b - c` as `(a - b) - c`. The order in
which operands run is a separate question. In `first() + second()`,
either call can run first.

Two unsequenced modifications of the same scalar, as in `i++ + i++`,
cause [undefined behavior](./53-undefined-behavior-and-portability.md).
Function parameter initializations are indeterminately sequenced
<sup>C++17</sup>. One finishes before the other, but the order can
vary. Use separate statements when the order matters.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [06. Type deduction](./06-type-deduction.md) ·
[Contents](./README.md#contents) ·
[08. Type conversions and casting](./08-type-conversions-and-casting.md) →
