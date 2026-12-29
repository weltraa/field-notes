<a id="readme-top"></a>

## Variables and constants

A **variable** names a place to store a value. A declaration tells
the compiler about the name and its type. A definition of a variable
also provides storage for it.

### Declaring and initializing variables <sup>C89</sup>

Consider a shop with ten cups on the shelf. How many are left after
the first sale?

`inventory.c` <sup>C89</sup>

```c
#include <stdio.h>

int main(void)
{
    int cups = 10;
    int sold;

    sold = 3;
    cups -= sold;
    printf("%d\n", cups);  /* => 7 */
    return 0;
}
```

| Line | What happens? |
|---|---|
| `int cups = 10;` | Define `cups` and give it an initial value. |
| `int sold;` | Define a local variable with an indeterminate value. |
| `sold = 3;` | Assign a value to the existing variable. |
| `cups -= sold;` | Subtract `sold` from `cups` and store the result in `cups`. |

**Does a variable start at zero?** An ordinary local variable like
`sold` needs a value before we read it. An `int` with
[static storage duration](./9-scope-linkage-and-storage-duration.md)
starts at zero if we omit its initializer.

Names are case-sensitive. Use letters, digits and underscores,
start with a letter and avoid keywords such as `int` and `return`.
Leading underscores have special reservation rules.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Writing values directly <sup>C89</sup>

The spelling of a constant helps determine its type. Use a capital
`L` so we can tell it apart from the digit `1`.

| Spelling | Meaning |
|---|---|
| `26`, `032`, `0x1A` | The same integer in decimal, octal and hexadecimal |
| `26U`, `26L`, `26UL` | `unsigned int`, `long` and `unsigned long` for this value |
| `26LL`, `26ULL` <sup>C99</sup> | `long long` and `unsigned long long` |
| `1.5`, `15e-1` | Two spellings of the same `double` |
| `0x1.8p+1` <sup>C99</sup> | Hexadecimal floating constant, 1.5 × 2<sup>1</sup> = 3.0 |
| `'A'` | Character constant of type `int` |
| `"A"` | A [string literal](./13-characters-and-strings.md) containing `'A'` and a terminating zero |

**Watch the leading zero.** `010` means eight. Both `8` and `9`
are invalid digits in an octal integer constant.

**What if a decimal integer has no suffix?** C tries `int` and
then `long`, taking the first type that can hold the value. If
neither fits, the next candidate changes from `unsigned long`
<sup>C89</sup> to `long long` <sup>C99</sup>. On a system with
32-bit `int` and `long`, that can change the type of `3000000000`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Naming a constant <sup>C89</sup>

| Form | When to use it |
|---|---|
| `const int price = 250;` | Give an object a type and prevent assignments through this name. |
| `enum { CAPACITY = 10 };` | Name an integer constant usable in a `case` label or fixed array bound. |
| `#define CAPACITY 10` | Supply tokens for the [preprocessor](./21-preprocessor-and-macros.md), including `#if` tests. |

For an object defined with `const`, attempting to modify it through
a cast has undefined behavior. A pointer to `const` can also provide
a read-only view of an object that other code may change.

**What about `volatile`?** A value can change outside the normal
flow of the program, as with a hardware status register. With
`const volatile unsigned int status`, the program can read the
value but can't assign to it through `status`. The implementation
must respect volatile accesses even if the same read appears twice.
`volatile` alone doesn't make an update atomic.

<details>
<summary><strong>Under the hood</strong> · Why can't we use <code>price</code> in a <code>case</code> label?</summary>

A case label needs an **integer constant expression**. An `enum`
constant qualifies. Reading an object like `price` does not, even
if the compiler knows its value. The same distinction applies to
`int cups[price];` inside a function. C89 needs a constant bound
here. A [variable length array](./10-arrays.md) <sup>C99</sup>
can use the local `price` as its bound when the value is positive.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Declarations after statements <sup>C99</sup>

In C89, put declarations at the beginning of each block. We can
open a nested block with braces if we need a new local variable
after a statement. In C99, we can declare it where we first need it.

`sale.c` <sup>C99</sup>

```c
#include <stdio.h>

int main(void)
{
    int cups = 10;
    cups -= 3;

    const int pairs = cups / 2;
    printf("%d\n", pairs);  /* => 3 */
    return 0;
}
```

Here `pairs` records the result when its initializer runs. A later
change to `cups` leaves `pairs` at three.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [3. Data types and limits](./3-data-types-and-limits.md) · [Contents](./README.md#contents) · [5. Operators and expressions](./5-operators-and-expressions.md) →
