<a id="readme-top"></a>

## Undefined behavior and portability

A program prints the expected answer on one machine and a different
one on another. First ask what the C standard actually promises for
that operation.

### Four kinds of behavior <sup>C89</sup>

| Category | What can we rely on? | Example |
|---|---|---|
| Defined | The language gives a rule for the result. | `7 / 2` with integers gives `3`. |
| Implementation-defined | The implementation chooses and documents its choice. | Whether plain `char` behaves like `signed char` or `unsigned char`. |
| Unspecified | Several outcomes are allowed. The implementation needn't document which it chooses. | Which argument in `report(left(), right())` is evaluated first. |
| Undefined | The standard imposes no requirements on the behavior. | Writing beyond an array or overflowing a signed `int` during addition. |

For the argument example, suppose `left` and `right` each print
their own name and return a number. Either name can appear first.
If the order matters, make the calls in separate statements and
pass the saved results to `report`.

**Does the compiler have to tell us?** A syntax error or constraint
violation requires a diagnostic. Many cases of undefined behavior
depend on the values at runtime and require no diagnostic.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Checking before adding <sup>C89</sup>

Suppose a counter is already at `INT_MAX`. Computing `count + 1`
to see whether it wraps would already overflow. Check how much room
is left **before** evaluating the sum.

`checked_add.c` <sup>C89</sup>

```c
#include <limits.h>
#include <stdio.h>

static int add_int(int a, int b, int *result)
{
    if ((b > 0 && a > INT_MAX - b) ||
        (b < 0 && a < INT_MIN - b)) {
        return 0;
    }

    *result = a + b;
    return 1;
}

int main(void)
{
    int total;

    if (add_int(12, -5, &total)) {
        printf("%d\n", total); /* => 7 */
    }
    if (!add_int(INT_MAX, 1, &total)) {
        puts("Out of range"); /* => Out of range */
    }
    return 0;
}
```

For a positive `b`, the largest safe starting value is `INT_MAX - b`.
For a negative `b`, the smallest is `INT_MIN - b`. Short-circuiting
keeps each subtraction on the side where it is safe. The caller
supplies a valid pointer, and failure leaves its object untouched.

<details>
<summary><strong>Under the hood</strong> · Why can an overflow check disappear?</summary>

Consider `x + 1 > x` for a signed `int x`. Every time that addition
has a representable result, the comparison is true. A compiler can
therefore replace the comparison with true. At `INT_MAX` the
addition has undefined behavior, so the expression gives us no
reliable way to detect that boundary. Test `x == INT_MAX` first.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Common traps <sup>C89</sup>

| Watch for | Safer approach |
|---|---|
| Reading an uninitialized local `int` | Give it a value on every path before reading it. |
| `i = i++` or `f(i++, i++)` | Change `i` once per statement. A comma separating arguments introduces no sequence point. |
| `array[count]` for an array of `count` elements | Stop at `index < count`. Only form a one-past pointer for navigation. |
| A pointer to a local object after the function returns | Return a value or write into storage the caller owns. |
| Reading through a pointer after `free` | Keep track of the owner and stop using **all** pointers into the released object. |
| `printf("%d", value)` when `value` is a `long` | Use `%ld`. A matching size alone doesn't make the types compatible. |
| `memcpy` with overlapping regions | Use [`memmove`](./27-standard-library.md). |
| A shift count below zero or at least the width of the promoted left operand | Check the count and use an unsigned left operand for bit operations. |

A **sequence point** is a boundary by which earlier side effects
must have taken place. The end of a full expression, as in `i++;`,
is one such boundary in both editions.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Portability across editions <sup>C99</sup>

| Question | <sup>C89</sup> | <sup>C99</sup> |
|---|---|---|
| What does `-7 / 2` produce? | Implementation-defined rounding can give `-3` or `-4`. | Truncation toward zero gives `-3`. |
| Can we declare `int row[n];` with a runtime bound? | Use a constant bound or allocate storage. | A [variable length array](./10-arrays.md#variable-length-arrays-c99) at block scope needs a positive bound each time it is evaluated. |
| How can we request exactly 32 unsigned bits? | Check the implementation's limits and representation. | Check for `UINT32_MAX` in `<stdint.h>` before relying on `uint32_t`. |
| Can we print a `size_t` with `%zu`? | Choose a known type and matching format after checking the range. | Yes. |

When moving to another system, check `CHAR_BIT`, type limits, file
formats and byte order. Avoid treating a raw [structure](./15-structures-and-unions.md)
as a portable file format. Padding and the representation of each
field can change. A compiler switch selects language rules. It
doesn't change the machine into the one that wrote the file.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [27. Standard library](./27-standard-library.md) · [Contents](./README.md#contents)
