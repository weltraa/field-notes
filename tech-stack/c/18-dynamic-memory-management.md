<a id="readme-top"></a>

## Dynamic memory management

A local array usually lasts until we leave its block. With
**dynamic allocation**, we can choose the size at runtime and
keep the storage until we release it. Include `<stdlib.h>`.

### Choosing an allocator <sup>C89</sup>

| Call | What do we get on success? |
|---|---|
| `malloc(bytes)` | Space for that many bytes. Initialize it before reading. |
| `calloc(count, size)` | Space for `count` elements of `size` bytes each, with all bits cleared. |
| `realloc(ptr, bytes)` | A resized allocation that keeps the old contents up to the smaller size. |
| `free(ptr)` | Releases an allocation. Returns no value. |

For a positive size, check for `NULL` before using the result.
Handle an empty collection separately. Both editions allow
implementation-specific behavior for zero-size allocation requests.

**Does `calloc` initialize everything to zero?** All-zero bits
represent integer zero. The same guarantee does not extend to
null pointers or floating-point zero.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Allocating an array <sup>C89</sup>

Suppose the caller chooses how many counters we need. The function
returns the storage and the caller takes responsibility for freeing it.

`counters.c` <sup>C89</sup>

```c
#include <stdio.h>
#include <stdlib.h>

static int *new_counters(size_t count)
{
    int *counts;

    if (count == 0 || count > (size_t)-1 / sizeof *counts) {
        return NULL;
    }
    return calloc(count, sizeof *counts);
}

int main(void)
{
    int *orders = new_counters(3);

    if (orders == NULL) {
        return EXIT_FAILURE;
    }

    orders[1]++;
    printf("%d %d\n", orders[0], orders[1]); /* => 0 1 */
    free(orders);
    return 0;
}
```

- `sizeof *counts` gives the size of one element. `sizeof counts`
  would give the size of the pointer.
- `(size_t)-1` is the largest value of `size_t`. Divide that
  limit by the element size to find how many elements can fit in
  a byte count. `SIZE_MAX` in `<stdint.h>` names the limit <sup>C99</sup>.
- With `malloc(count * sizeof *counts)`, the check must happen
  **before** multiplication. A wrapped size could request a tiny
  block for a large array.

<details>
<summary><strong>Under the hood</strong> · Why can we use <code>*counts</code> before assigning the pointer?</summary>

Here `sizeof` only needs the type of `*counts`, which is `int`.
It never reads through the pointer. A
[variable length array](./10-arrays.md) <sup>C99</sup> is a
special case where the size can require runtime evaluation.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Resizing without losing data <sup>C89</sup>

`realloc` may move the data. Store its result in a temporary pointer
until we know the request worked. Here we use `SIZE_MAX` <sup>C99</sup>
to check the new capacity.

`resize.c` <sup>C99</sup>

```c
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    size_t capacity = 2;
    int *prices = calloc(capacity, sizeof *prices);

    if (prices == NULL) {
        return EXIT_FAILURE;
    }
    prices[0] = 250;
    prices[1] = 150;

    if (capacity > SIZE_MAX / sizeof *prices / 2) {
        free(prices);
        return EXIT_FAILURE;
    }

    size_t next = capacity * 2;
    int *larger = realloc(prices, next * sizeof *prices);
    if (larger == NULL) {
        free(prices);
        return EXIT_FAILURE;
    }

    prices = larger;
    prices[2] = 300;
    printf("%d %d\n", prices[0], prices[2]); /* => 250 300 */
    free(prices);
    return 0;
}
```

- The check leaves room for twice the current number of elements.
  On failure with a positive size, the old block is still ours.
  We can keep using it or free it, as we did here.
- On success, use the returned pointer. Rebuild any pointers into
  the old array, even if the address appears unchanged.
- Initialize new elements before reading them. The fourth slot
  above is still uninitialized.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Ownership and cleanup <sup>C89</sup>

Give each allocation an **owner** responsible for releasing it.
A function that only reads the caller's array usually borrows it.

**Which function releases a result?** A pointer's type alone
can't tell us. Read the contract for the function that returned it.

| Result | What the caller owes |
|---|---|
| `new_counters(3)` above | Call `free` on the returned allocation when finished. |
| [`bin_create(3)`](./22-header-files-and-modular-programming.md#an-opaque-handle-c89) | Call `bin_destroy`. This lets the library change allocators or release other resources later. |
| `strchr(name, 'a')` | The result, if present, borrows storage from `name`. Keep that storage alive. |

| Mistake | Consequence |
|---|---|
| Lose the last pointer to a live allocation | Memory leak. |
| Read or write through a pointer after `free` | Undefined behavior. |
| Free the same allocation twice | Undefined behavior. |
| Free a pointer to the middle of a block or a local variable | Undefined behavior. |

`free(NULL)` is safe. Assigning `NULL` to a pointer after `free`
can help if we will reuse that variable. Other copies of the
old pointer still refer to expired storage.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [17. Bitwise operations and bit-fields](./17-bitwise-operations-and-bit-fields.md) · [Contents](./README.md#contents) · [19. Function pointers and callbacks](./19-function-pointers-and-callbacks.md) →
