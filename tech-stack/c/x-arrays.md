<a id='top'></a>

## Arrays

An *array* holds a **fixed number** of elements of the **same type**, side by
side in memory. We can pick an element by its **index**. The first index is
always `0`.

### Declaring an array

| Declaration | Elements, in order |
|---|---|
| `int nums[] = { 3, 5, 2 };` | `3`, `5`, `2`. The compiler counts the initializers. |
| `int nums[4] = { 3, 5 };` | `3`, `5`, `0`, `0`. The remaining elements start at zero. |
| `int nums[4] = { 0 };` | Four zeros. |
| `int nums[4];` | Inside a function, with automatic storage, the initial values are indeterminate. |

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
[pointer](./.private/c/11-pointers.md) to its first element. In the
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
We can also [name structure members](./.private/c/15-structures-and-unions.md)
when initializing a record.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Variable length arrays <sup>C99</sup>

A **variable length array** (VLA) lets us choose the element count
when execution reaches the declaration. Check the size first.

```c
#include <stdio.h>

void print_last(size_t count) {
  if (count == 0 || count > 100) {
    return;
  }

  int tickets[count];
  for (size_t i = 0; i < count; ++i) {
    tickets[i] = (int)i + 1;
  }
  printf("%d\n", tickets[count - 1]); /* => 4 */
}

int main(void){
  print_last(4);
  return 0;
}
```

- The bound must be positive.
- The length stays fixed for the lifetime of this array.
- A VLA cannot have an initializer. Fill it after declaration.
- The array goes away when execution leaves its scope. For large
  inputs or data that must outlive the call, consider
  [dynamic allocation](./x-dynamic-memory-management.md).

In C89, use a constant bound such as `enum { CAPACITY = 100 };`
and keep track of how many slots are in use.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

<!-- TODO:

  1. Relocate to 28:
    In an array of four elements, `nums[3]` is the last one.
    Reading or writing `nums[4]` has
    [undefined behavior](./28-undefined-behavior-and-portability.md).
    C supplies no automatic bounds check.
-->
