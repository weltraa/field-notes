<a id="readme-top"></a>

## Arrays

An **array** holds a fixed number of elements of the same type,
side by side in memory. We can pick an element by its **index**.
The first index is always `0`.

### Declaring an array <sup>C89</sup>

| Declaration | Elements, in order |
|---|---|
| `int cups[] = { 3, 5, 2 };` | `3`, `5`, `2`. The compiler counts the initializers. |
| `int cups[4] = { 3, 5 };` | `3`, `5`, `0`, `0`. The remaining elements start at zero. |
| `int cups[4] = { 0 };` | Four zeros. |
| `int cups[4];` | Inside a function, with automatic storage, the initial values are indeterminate. |

In an array of four elements, `cups[3]` is the last one.
Reading or writing `cups[4]` has
[undefined behavior](./28-undefined-behavior-and-portability.md).
C supplies no automatic bounds check.

We can assign a new value to `cups[1]`. To copy the whole array,
copy its elements or use `memcpy` for nonoverlapping arrays of the
same type and size. An assignment such as `backup = cups` won't
copy an array.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Counting and passing elements <sup>C89</sup>

Suppose a shop records how many cups it sells each morning.
Pass the number of mornings along with the array.

`morning_totals.c` <sup>C89</sup>

```c
#include <stdio.h>

int total(const int cups[], size_t count)
{
    size_t i;
    int sum = 0;

    for (i = 0; i < count; ++i) {
        sum += cups[i];
    }
    return sum;
}

int main(void)
{
    int cups[] = { 3, 5, 2 };
    size_t count = sizeof cups / sizeof cups[0];

    printf("%d\n", total(cups, count)); /* => 10 */
    return 0;
}
```

`sizeof cups` gives the number of bytes in the entire array in
`main`. Dividing by the size of one element gives the count, `3`.
`size_t` is the unsigned integer type used for sizes.

**Can we pass an empty list?** For this function, yes.
`total(NULL, 0)` returns zero because the loop never touches
`cups`. Document that choice. For a positive `count`, the caller
must supply at least that many readable **elements** and each
running sum must fit in an `int`. Other APIs may require a valid
pointer even when the count is zero.

**Can the declaration express a minimum?** <sup>C99</sup>
`int week_total(const int cups[static 7]);` requires access to
at least seven elements on every call. An array of ten is fine.
A null pointer or an array of six violates the contract. The
compiler can rely on that promise without checking it at runtime.
In C89, document the minimum beside the prototype. Writing
`cups[7]` alone still gives a pointer parameter.

<details>
<summary><strong>Under the hood</strong> · Why calculate the count in <code>main</code>?</summary>

In the call, `cups` converts to a [pointer](./11-pointers.md) to its
first element. In the parameter list, `const int cups[]` adjusts to
`const int *cups`. Inside `total`, `sizeof cups` would measure that
pointer. Even writing `cups[3]` in the parameter list would leave
us with a pointer.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Designated initializers <sup>C99</sup>

When only a few entries need a value, specify their indices in
the initializer. The rest start at zero.

| Declaration | Elements, in order |
|---|---|
| `int bins[5] = { [1] = 8, [4] = 3 };` | `0`, `8`, `0`, `0`, `3` |
| `int bins[] = { [2] = 4, 9 };` | `0`, `0`, `4`, `9` |

An ordinary initializer after `[2] = 4` continues at index `3`.
The index in a designator must be an integer constant expression.
We can also [name structure members](./15-structures-and-unions.md)
when initializing a record.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Variable length arrays <sup>C99</sup>

A **variable length array** (VLA) lets us choose the element count
when execution reaches the declaration. Check the size first.

`ticket_batch.c` <sup>C99</sup>

```c
#include <stdio.h>

void print_last(size_t count)
{
    if (count == 0 || count > 100) {
        return;
    }

    int tickets[count];
    for (size_t i = 0; i < count; ++i) {
        tickets[i] = (int)i + 1;
    }
    printf("%d\n", tickets[count - 1]); /* => 4 */
}

int main(void)
{
    print_last(4);
    return 0;
}
```

- The bound must be positive. Here `100` is our own size limit.
- The length stays fixed for the lifetime of this array. Changing
  `count` later would leave `sizeof tickets` unchanged.
- A VLA cannot have an initializer. Fill it after declaration.
- The array goes away when execution leaves its scope. For large
  inputs or data that must outlive the call, consider
  [dynamic allocation](./18-dynamic-memory-management.md).

In C89, use a constant bound such as `enum { CAPACITY = 100 };`
and keep track of how many slots are in use.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [9. Scope, linkage and storage duration](./9-scope-linkage-and-storage-duration.md) · [Contents](./README.md#contents) · [11. Pointers](./11-pointers.md) →
