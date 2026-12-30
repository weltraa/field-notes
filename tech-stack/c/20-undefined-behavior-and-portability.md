<a id='top'></a>

## Undefined behavior and portability

### Four kinds of behavior

| Category | What can we rely on? |
|---|---|
| Defined | C specifies the behavior. |
| Implementation-defined | The implementation documents its choice. |
| Unspecified | C allows several choices without requiring documentation. |
| Undefined | C imposes no requirements on the behavior. |

Integer division `7 / 2` gives `3`. The signedness of plain `char` is
implementation-defined. The order of the calls in `f(left(), right())`
is unspecified. If order matters, call each function in a separate
statement and pass the saved results to `f`.

A syntax error or constraint violation requires a diagnostic. Many
cases of **undefined behavior**, such as signed integer overflow,
require no diagnostic.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Checking before adding

For a signed `int x`, the test `x + 1 > x` is true whenever the addition
is defined. A compiler can therefore replace it with true. At `INT_MAX`
the addition itself would overflow. Check `x < INT_MAX` first.

For two signed integers, use the limits from `<limits.h>` to check
the sum **before** computing it.

```c
#include <limits.h>

int add_int(int a, int b, int *out) {
  if ((b > 0 && a > INT_MAX - b) ||
      (b < 0 && a < INT_MIN - b)) {
    return 0;
  }
  *out = a + b;
  return 1;
}
```

Short-circuit evaluation ensures that each subtraction is safe.
The caller supplies a pointer to a writable `int`. On overflow, the
function returns `0` and leaves the output unchanged.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Common traps

**Evaluation and arithmetic**

A **sequence point** marks a boundary by which earlier side effects
must be complete. The end of a full expression is one such boundary.
Between sequence points, modify an object at most once. If modified,
read its previous value only to determine the new value to store.

- `i = i++`, `i++ + i++` and `f(i++, i++)` have undefined behavior.
  A comma between arguments introduces no sequence point.
- For integer `/` and `%`, check that the divisor is nonzero and that
  the quotient fits in the result type.
- For shifts, use an unsigned left operand. The shift count must be
  nonnegative and less than the width of the promoted left operand.

**Arrays and lifetimes**

- C provides no automatic bounds check. In a four-element array,
  `nums[3]` is the last element. We can form
  [the end pointer](./10-pointers.md#traversing-an-array) `nums + 4`,
  but reading or writing `nums[4]` has undefined behavior.
- Initialize automatic variables before reading them. A pointer to an
  automatic local object becomes indeterminate when the object's
  lifetime ends. Return a value or write to storage the caller owns.
- After `free`, stop using all pointers into the released block.
  See [ownership](./12-dynamic-memory-management.md#ownership-and-cleanup).

**Pointer casts**

- A `const int *` can point to a writable `int`. We can still modify
  that object by its own name. If the object was defined as `const`,
  writing to it through a cast has undefined behavior.
- Casting an `int *p` to `float *` can violate alignment requirements.
  Even with correct alignment, reading an `int` as a `float` through
  that pointer has undefined behavior. Use `(float)*p` to convert the
  value or an `unsigned char *` to inspect its bytes.

**Library calls**

- Match each
  [`printf` conversion](./18-standard-input-and-output.md#printing-values)
  to the argument type. Use `%ld` for a `long` even if it has the same
  size as an `int`.
- Use `memmove` when source and destination overlap. Overlapping copies
  with `memcpy` have undefined behavior.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Portability across editions

For inexact integer division with a negative operand, C89 leaves the
rounding direction implementation-defined. C99 truncates toward zero,
so a nonzero remainder has the sign of the dividend.

| Expression | C89 | C99 |
|---|---|---|
| `-7 / 2` | `-3` or `-4` | `-3` |
| `-7 % 2` | `-1` or `1` | `-1` |

- **Array bounds.** In C89, use a constant bound or allocate dynamically.
  A [variable length array](./09-arrays.md#variable-length-arrays-c99)
  <sup>C99</sup> needs a positive bound each time it is evaluated.
- **Integer widths.** Check [type limits](./04-data-types.md) and the
  representation. In C99, `UINT32_MAX` in `<stdint.h>` indicates that
  the optional exact-width type `uint32_t` is available.
- **Printing sizes.** Use `%zu` <sup>C99</sup> for `size_t`. In C89,
  check that the value fits in `unsigned long` before converting it
  and printing it with `%lu`.

For portable files, specify the field widths and byte order explicitly.
Raw structures can differ in padding, field representation and layout.
Check `CHAR_BIT` in `<limits.h>` for the number of bits in a byte.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [19. Error handling and assertions](./19-error-handling-and-assertions.md) ·
[Contents](./README.md#contents)
