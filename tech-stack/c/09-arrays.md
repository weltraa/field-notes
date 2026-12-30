<a id='top'></a>

## Arrays

An *array* holds a **fixed number** of elements of the **same type**, side by
side in memory. We can pick an element by its **index**. The first index is
always `0`.

### Declaring an array

<table>
  <thead>
    <tr>
      <th>Declaration</th>
      <th>Elements, in order</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>int nums[] = { 3, 5, 2 };</code></td>
      <td>
        <code>3</code>, <code>5</code>, <code>2</code>. The compiler counts the
        initializers.
      </td>
    </tr>
    <tr>
      <td><code>int nums[4] = { 3, 5 };</code></td>
      <td>
        <code>3</code>, <code>5</code>, <code>0</code>, <code>0</code>. The
        remaining elements start at zero.
      </td>
    </tr>
    <tr>
      <td><code>int nums[4] = { 0 };</code></td>
      <td>Four zeros.</td>
    </tr>
    <tr>
      <td><code>int nums[4];</code></td>
      <td>
        Inside a function, with automatic storage, the initial values are
        indeterminate.
      </td>
    </tr>
  </tbody>
</table>

We can assign a new value to `nums[1]`. To copy the whole array,
copy its elements or use `memcpy` for nonoverlapping arrays of the
same type and size. An assignment such as `backup = nums` won't
copy an array.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Counting and passing elements

In `main`, we can count the elements by dividing the size of the
whole array in bytes by the size of one element.

```c
int nums[] = { 3, 5, 2 };
size_t count = sizeof nums / sizeof nums[0];  /* => 3 */
```

`sizeof` returns a value of type `size_t`, an unsigned integer type
used for sizes.

When we call `total(nums, count)`, `nums` converts to a
[pointer](./10-pointers.md) to its first element. In the
parameter list, `const int nums[]` means `const int *nums`. Inside
`total`, `sizeof nums` measures the pointer, so we pass the count
separately.

**Specifying a minimum length** <sup>C99</sup>

```c
int week_total(const int nums[static 7]);
```

Here, `[static 7]` requires **at least seven elements** on every call.
The array's lifetime stays the same. The function can read `nums[0]`
through `nums[6]`, and `const` prevents writes through `nums`.

- With `int days[10] = { 0 };`, `week_total(days)` meets the minimum.
- The `nums` array above has only three elements. Both `week_total(nums)`
  and `week_total(NULL)` would cause **undefined behavior**.

The compiler can assume the minimum is met. C requires no runtime check.

In a parameter list, `const int nums[7]` still means `const int *nums`
and imposes no minimum. In C89, document the minimum beside the prototype.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Designated initializers <sup>C99</sup>

When only a few entries need a value, specify their indices in
the initializer. The rest start at zero.

| Declaration | Elements, in order |
|---|---|
| `int bins[5] = { [1] = 8, [4] = 3 };` | `0`, `8`, `0`, `0`, `3` |
| `int bins[] = { [2] = 4, 9 };` | `0`, `0`, `4`, `9` |

An ordinary initializer after `[2] = 4` continues at index `3`.
The index in a designator must be an integer constant expression.
We can also name members when initializing a [structure][members].

[members]: ./13-structures.md#designated-initializers-and-compound-literals-c99

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Variable length arrays <sup>C99</sup>

A **variable length array** (VLA) lets us choose the element count
when execution reaches the declaration. Check the size first.

```c
#include <stdio.h>

void print_last(int count) {
  if (count <= 0 || count > 100) {
    return;
  }
  int nums[count];
  for (int i = 0; i < count; ++i) {
    nums[i] = i + 1;
  }
  printf("%d\n", nums[count - 1]);
}
```

- The bound must be positive.
- The length stays fixed for the lifetime of this array.
- A VLA cannot have an initializer. Fill it after declaration.
- The array goes away when execution leaves its scope. For large
  inputs or data that must outlive the call, consider
  [dynamic allocation](./12-dynamic-memory-management.md).

In C89, use a constant bound such as `enum { CAPACITY = 100 };`
and keep track of how many slots are in use.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Multidimensional arrays

A two-dimensional array is an array of rows. In **row-major order**,
the last index changes fastest. All the elements of one row come
before the first element of the next.

```c
int grid[][3] = {
  { 1, 2, 3 },
  { 4, 5, 6 }
};
```

The initializer supplies the row count. Each index must stay within
its own dimension. `grid[1][0]` is `4`. Reading `grid[0][3]` goes
out of bounds even though the next row follows immediately.

| Expression | What it measures |
|---|---|
| `sizeof grid` | Bytes in the entire array |
| `sizeof grid[0]` | Bytes in one row |
| `sizeof grid / sizeof grid[0]` | Number of rows |
| `sizeof grid[0] / sizeof grid[0][0]` | Number of columns |

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Passing a two-dimensional array

In a call, `grid` converts to a pointer to its first **row**.
The row width tells the compiler how far to advance for `grid + 1`.
In a parameter list, `int grid[][3]` means `int (*grid)[3]`.

| Declaration | Read as |
|---|---|
| `int (*row)[3];` | Pointer to a row of three integers |
| `int *rows[2];` | Array of two pointers to integers |
| `int **p;` | Pointer to a pointer to an integer |

An array of pointers can refer to rows of different lengths. An
`int **` parameter expects pointers where a rectangular array stores
integers. Casting the array cannot change its layout.

**Runtime dimensions** <sup>C99</sup>

Declare the dimensions before the parameter that uses them.

```c
#include <stddef.h>

int last(size_t rows, size_t cols, int grid[rows][cols]) {
  return grid[rows - 1][cols - 1];
}
```

Both dimensions must be positive. The caller must supply at least
`rows` rows of exactly `cols` integers each. Writing
`int grid[static rows][cols]` makes the minimum row count explicit.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [08. Functions](./08-functions.md) ·
[Contents](./README.md#contents) ·
[10. Pointers](./10-pointers.md) →
