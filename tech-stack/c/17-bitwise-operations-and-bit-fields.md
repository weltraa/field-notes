<a id="readme-top"></a>

## Bitwise operations and bit-fields

A **bit** holds either 0 or 1. If an order can be paid, packed
and shipped independently, we can give each state its own bit
in an unsigned integer.

### Reading a bit pattern <sup>C89</sup>

Look at the last four bits of `5U` (0101) and `3U` (0011).
The `U` suffix makes these constants unsigned.

| Operation | Expression | Low four bits | How to read it |
|---|---|---|---|
| AND | `5U & 3U` | 0001 | Keep a 1 where both have a 1. |
| OR | `5U \| 3U` | 0111 | Keep a 1 where either has a 1. |
| Exclusive OR | `5U ^ 3U` | 0110 | Set a 1 where the bits differ. |
| Complement | `~5U` | 1010 | Flip every bit, including the higher bits. |
| Left shift | `5U << 1` | 1010 | Move the bits one place to the left. |
| Right shift | `5U >> 1` | 0010 | Move the bits one place to the right. |

**Why does `4U & 2U` give 0?** The two numbers have no set bit
in common. The logical test `4U && 2U` gives 1 because both
numbers are nonzero.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Flags and masks <sup>C89</sup>

A **mask** selects the bits we care about. Starting from the
right, `1U << 0` selects bit 0, `1U << 1` selects bit 1 and so on.

`flags.c` <sup>C89</sup>

```c
#include <stdio.h>

#define PAID    (1U << 0)
#define PACKED  (1U << 1)
#define SHIPPED (1U << 2)

int main(void)
{
    unsigned int flags = PAID;
    unsigned int ready = PAID | PACKED;

    flags |= PACKED;
    printf("%d\n", (flags & ready) == ready); /* => 1 */
    printf("%d\n", (flags & SHIPPED) != 0);   /* => 0 */
    return 0;
}
```

| Goal | Expression |
|---|---|
| Set selected bits | `flags \|= mask` |
| Clear selected bits | `flags &= ~mask` |
| Toggle selected bits | `flags ^= mask` |
| Is **any** selected bit set? | `(flags & mask) != 0` |
| Are **all** selected bits set? | `(flags & mask) == mask` |

Keep the parentheses around `flags & mask`. Equality binds more
tightly than bitwise AND.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Shifting safely <sup>C89</sup>

Use unsigned operands for bit patterns. A right shift of a negative
signed value depends on the implementation. Left-shifting a negative
signed value or shifting a signed value beyond its representable
range has undefined behavior <sup>C99</sup>.

The shift count must be nonnegative and smaller than the width
of the **promoted** left operand. For instance, `1U << 16` is
invalid on a system with a 16-bit `unsigned int`.

<details>
<summary><strong>Under the hood</strong> · Why can flipping a small value produce a negative number?</summary>

C applies the [integer promotions](./6-type-conversions-and-casting.md)
before `~`. If `int` can represent every `unsigned char` value,
an `unsigned char` first becomes an `int`. The operation now
flips all the bits of that wider type. To flip just the low four
bits, use `value ^ 0x0FU`.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Bit-fields in a structure <sup>C89</sup>

A **bit-field** gives a small integer field a name and a width.
Inside a structure, `unsigned int priority : 2;` lets `priority`
hold values from 0 to 3. Use an explicit `unsigned int` or
`signed int` because the signedness of a plain `int` bit-field
depends on the implementation.

We can also use `_Bool` for a one-bit flag <sup>C99</sup>.

`priority.c` <sup>C99</sup>

```c
#include <stdio.h>

struct ticket {
    unsigned int priority : 2;
    _Bool paid : 1;
};

int main(void)
{
    struct ticket order = { .priority = 3, .paid = 1 };

    printf("%u %d\n", (unsigned int)order.priority, order.paid); /* => 3 1 */
    return 0;
}
```

- We can read and write `order.paid`. We cannot take its address
  or apply `sizeof` to the field itself.
- The compiler chooses how to pack fields and where to put padding.
  For a file format that assigns specific bits to each flag,
  construct the bytes explicitly with masks and shifts.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [16. Enumerations and typedef](./16-enumerations-and-typedef.md) · [Contents](./README.md#contents) · [18. Dynamic memory management](./18-dynamic-memory-management.md) →
