<a id="readme-top"></a>

## Multidimensional arrays

A two-dimensional array is an **array of rows**. Each row is
itself an array, and every row has the same number of elements.

### Rows and columns <sup>C89</sup>

Suppose a shop tracks sales for two days across three counters.
The declaration `int sales[2][3]` gives us two rows of three
integers each.

| Day | Counter `0` | Counter `1` | Counter `2` |
|---|---|---|---|
| `0` | `4` | `2` | `1` |
| `1` | `3` | `5` | `6` |

`sales[1][0]` is `3`. To read the last counter on the second day,
use `sales[1][2]`. Each index must be within its own dimension.

`day_total.c` <sup>C89</sup>

```c
#include <stdio.h>

int day_total(int sales[][3], size_t day)
{
    size_t column;
    int total = 0;

    for (column = 0; column < 3; ++column) {
        total += sales[day][column];
    }
    return total;
}

int main(void)
{
    int sales[][3] = {
        { 4, 2, 1 },
        { 3, 5, 6 }
    };
    size_t days = sizeof sales / sizeof sales[0];

    printf("%d\n", day_total(sales, days - 1)); /* => 14 */
    return 0;
}
```

The initializer supplies two rows, so we can leave the first
bound empty. In `day_total`, the caller must supply a valid day.
The function receives no automatic row count.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### How rows are stored <sup>C89</sup>

The **last index changes fastest**. Reading across row `0` gives
`4`, `2`, `1`. The next row contains `3`, `5`, `6`. This layout is
called *row-major order*.

| Expression in `main` | What it measures |
|---|---|
| `sizeof sales` | All six integers in bytes |
| `sizeof sales[0]` | One row in bytes |
| `sizeof sales / sizeof sales[0]` | Number of rows, `2` |
| `sizeof sales[0] / sizeof sales[0][0]` | Number of columns, `3` |

<details>
<summary><strong>Under the hood</strong> · Why does the function need the width?</summary>

In the call to `day_total`, `sales` converts to a pointer to its
first **row**. The parameter `int sales[][3]` adjusts to
`int (*sales)[3]`. That `3` tells the compiler how far to move
when we ask for `sales + 1`.

The rows touch in memory, but `sales[0][3]` is still out of bounds
for row `0`. Use `sales[1][0]` to reach the next row.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Pointers to rows and arrays of pointers <sup>C89</sup>

| Declaration | How to read it |
|---|---|
| `int grid[2][3];` | Two rows of three integers. |
| `int (*row)[3];` | One pointer to a row of three integers. |
| `int *rows[2];` | Two pointers, each of which can point to an integer. |
| `int **p;` | A pointer to an `int *` object. |

Parentheses matter because `[]` binds more tightly than `*`.
An array of pointers can refer to rows of **different lengths**.
Each row then needs its own storage and a way to tell its length.

Passing `grid` to a function expecting `int **` is a type error.
That function would look for a row pointer where `grid` stores
the first integer. A cast cannot rearrange the data.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing the width at runtime <sup>C99</sup>

Use a [variable length array](./10-arrays.md) parameter when the
width comes from the caller. Declare the dimensions before the
parameter that uses them.

`corner.c` <sup>C99</sup>

```c
#include <stdio.h>

int last_cell(size_t rows, size_t columns, int grid[rows][columns])
{
    return grid[rows - 1][columns - 1];
}

int main(void)
{
    int grid[2][2] = { { 3, 4 }, { 5, 6 } };

    printf("%d\n", last_cell(2, 2, grid)); /* => 6 */
    return 0;
}
```

The caller may use a fixed-size array. Both dimensions must be
positive here, the width must match the actual row width, and the
array must contain at least `rows` rows.

Writing `int grid[static rows][columns]` makes that minimum row
count part of the caller's promise. This use of `static` applies
to the outermost parameter dimension. It adds no runtime check.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [13. Characters and strings](./13-characters-and-strings.md) · [Contents](./README.md#contents) · [15. Structures and unions](./15-structures-and-unions.md) →
