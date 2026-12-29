<a id="readme-top"></a>

## Pointer arithmetic

Adding `1` to an `int *` advances by **one integer**. The compiler
uses the pointed-to type to determine the size of a step.

### Moving through an array <sup>C89</sup>

Imagine four tickets in a row. Our pointer starts at the second one.

`tickets.c` <sup>C89</sup>

```c
#include <stdio.h>

int main(void)
{
    int tickets[] = { 10, 20, 30, 40 };
    int *p = &tickets[1];

    printf("%d %d %d\n", p[-1], p[0], p[1]); /* => 10 20 30 */
    p += 2;
    printf("%d\n", *p); /* => 40 */
    return 0;
}
```

| Position | `tickets + 0` | `tickets + 1` | `tickets + 2` | `tickets + 3` | `tickets + 4` |
|---|---|---|---|---|---|
| Value | `10` | `20` | `30` | `40` | No element |
| Use | First | Initial `p` | Third | Final `p` | End marker |

**Is a negative index allowed?** Yes, when the result stays inside
the array. Initially `p[-1]` refers to `tickets[0]`. The expression
`tickets[-1]` would reach before the first element.

<details>
<summary><strong>Under the hood</strong> · How does indexing work?</summary>

C defines `p[i]` as `*(p + i)`. If each `int` takes four bytes,
then `p + 2` points eight bytes farther along. Multiplying the
index by `sizeof *p` ourselves would scale the step twice.

The same rule explains why the type matters. For a pointer to
[a row of three integers](./14-multidimensional-arrays.md), one
step skips all three integers.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Stopping one past the end <sup>C89</sup>

A useful way to describe a range is `[first, end)`. Include the
first element, then stop **before** the end pointer.

`walk.c` <sup>C89</sup>

```c
#include <stdio.h>

int main(void)
{
    int orders[] = { 4, 2, 3 };
    int *p = orders;
    int *end = orders + sizeof orders / sizeof orders[0];
    int total = 0;

    while (p != end) {
        total += *p;
        ++p;
    }
    printf("%d\n", total); /* => 9 */
    return 0;
}
```

- `orders + 3` is a valid end pointer. Reading `*end` is invalid.
- Even forming `orders + 4` goes too far. Moving back afterward
  cannot undo the undefined behavior.
- To walk backward, start at `end`. While `p != orders`, decrement
  `p` **before** reading `*p`. This avoids stepping before the array.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Distances and comparisons <sup>C89</sup>

| Expression | Meaning |
|---|---|
| `end - first` | Signed distance in elements, as a `ptrdiff_t`. |
| `p < end` | Does `p` come earlier in the same array? |
| `p == q` | Do these compatible pointers compare equal? |
| `p + q` | Invalid. We can add an integer to a pointer. |

For subtraction, both pointers must belong to the same array or
point one past it. The difference must fit in `ptrdiff_t`, a
signed integer type declared in `<stddef.h>`. Print it with
`%td` <sup>C99</sup>. C89 has no dedicated format for this type.

For unrelated arrays, avoid ordering their pointers with `<` or
`>`. Treat each array as its own range. Neither C89 nor C99 defines
arithmetic on `void *` or function pointers.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Moving the pointer or changing a value <sup>C89</sup>

Assume each row starts with `p` pointing to the first element of
`{ 4, 2, 3 }`.

| Expression | Result | What changed? |
|---|---|---|
| `*p++` | `4` | The pointer moved to the second element. |
| `*++p` | `2` | The pointer moved before we read the element. |
| `(*p)++` | `4` | The first element became `5`. |
| `++(*p)` | `5` | The first element became `5` before we read the result. |

Postfix `++` binds more tightly than unary `*`, so `*p++` means
`*(p++)`. When in doubt, read the element and advance the pointer
in separate statements as in `walk.c`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [11. Pointers](./11-pointers.md) · [Contents](./README.md#contents) · [13. Characters and strings](./13-characters-and-strings.md) →
