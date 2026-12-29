<a id="readme-top"></a>

## Operators and expressions

An **expression** computes a value, changes something or does both.
In `cups += 2`, the operator `+=` updates `cups`. The expression
also gives us the new value.

### Arithmetic and remainders <sup>C89</sup>

Five cups fit into two complete pairs with one cup left over.
The types of the operands decide what division does.

| Expression | Value | Meaning |
|---|---|---|
| `5 + 2`, `5 - 2`, `5 * 2` | `7`, `3`, `10` | Add, subtract and multiply |
| `5 / 2` | `2` | Integer quotient |
| `5 % 2` | `1` | Integer remainder |
| `5 / 2.0` | `2.5` | Floating-point quotient |

Use `%` with integer operands. For integer division, check for a
zero divisor and make sure the quotient fits in the result type.

**What changes with negative numbers?**

| Expression | <sup>C89</sup> | <sup>C99</sup> |
|---|---|---|
| `-7 / 2` | `-3` or `-4`, implementation-defined | `-3`, truncating toward zero |
| `-7 % 2` | `-1` or `1`, respectively | `-1`, with the dividend's sign |

The results must fit together. For a representable quotient and a
nonzero divisor, `(a / b) * b + a % b` gives `a`. To get truncation
toward zero in both editions, use `div(-7, 2)` from `<stdlib.h>`.
Its result has `quot` and `rem` fields.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Comparisons and short-circuiting <sup>C89</sup>

Zero is false and any nonzero number is true. Comparison and logical
operators produce an `int` with value `0` or `1`.

| Operator | Question | Example |
|---|---|---|
| `==`, `!=` | Equal or different? | `cups != 0` |
| `<`, `<=`, `>`, `>=` | Which value is larger? | `cups >= 2` |
| `!` | Is this value false? | `!sold_out` |
| `&&` | Are both conditions true? | `0 < cups && cups <= 10` |
| `\|\|` | Is at least one true? | `cups < 0 \|\| cups > 10` |
| `? :` | Which value should we use? | `cups == 1 ? "cup" : "cups"` |

The conditional operator `?:` evaluates only the selected branch.
Its result can have a type other than `int`. In the last row we
get a pointer to the first character of the chosen string.

`groups.c` <sup>C89</sup>

```c
#include <stdio.h>

int main(void)
{
    int cups = 5;
    int guests = 0;

    if (guests > 0 && cups / guests >= 1) {
        puts("Serve");
    } else {
        puts("Wait");  /* => Wait */
    }
    return 0;
}
```

`&&` skips the right side when the left side is false. This keeps
us from dividing by zero. `||` skips the right side when the left
side is true.

**Why write the range test twice?** `0 < cups <= 10` compares
the result of `0 < cups` with `10`. Both `0` and `1` pass that
second test. Use `0 < cups && cups <= 10`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Assignment and increments <sup>C89</sup>

Start each row with `int i = 3;`. A **side effect** is a change,
such as the update to `i`, that happens while evaluating the expression.

| Expression | Value produced | Final `i` |
|---|---|---|
| `i = 7` | `7` | `7` |
| `i == 7` | `0` | `3` |
| `i += 2` | `5` | `5` |
| `++i` | `4` | `4` |
| `i++` | `3` | `4` |

The same prefix and postfix rules apply to `--`. A compound
assignment such as `items[i++] += 2` evaluates its left side
once. Expanding it by hand could accidentally increment `i` twice.

<details>
<summary><strong>Under the hood</strong> · Does the left operand run first?</summary>

In `first() + second()`, either call can run first. Parentheses
group operations without specifying which call happens first.

C89 and C99 use **sequence points** to describe when earlier side
effects must be complete. The end of a full expression is one.
`i++ + i++` modifies `i` twice without one in between and has
[undefined behavior](./28-undefined-behavior-and-portability.md).
Use separate statements when the order matters.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Precedence and associativity <sup>C89</sup>

Read from strongest to weakest. A row groups left to right unless
the last column says otherwise.

| Group | Operators | Grouping |
|---|---|---|
| Postfix | `()` `[]` `.` `->` `++` `--` | Left |
| Prefix, unary and cast | `++` `--` `+` `-` `!` `~` `*` `&` `sizeof` `(type)` | Right |
| Multiplicative | `*` `/` `%` | Left |
| Additive | `+` `-` | Left |
| Shift | `<<` `>>` | Left |
| Relational | `<` `<=` `>` `>=` | Left |
| Equality | `==` `!=` | Left |
| Bitwise AND | `&` | Left |
| Bitwise XOR | `^` | Left |
| Bitwise OR | `\|` | Left |
| Logical AND | `&&` | Left |
| Logical OR | `\|\|` | Left |
| Conditional | `? :` | Right |
| Assignment | `=` `+=` `-=` `*=` `/=` `%=` `<<=` `>>=` `&=` `^=` `\|=` | Right |
| Comma | `,` | Left |

`a - b - c` groups as `(a - b) - c`. `a = b = 0` groups as
`a = (b = 0)`. For a [bit test](./17-bitwise-operations-and-bit-fields.md),
write `(flags & mask) != 0` because `!=` binds more tightly than `&`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [4. Variables and constants](./4-variables-and-constants.md) · [Contents](./README.md#contents) · [6. Type conversions and casting](./6-type-conversions-and-casting.md) →
