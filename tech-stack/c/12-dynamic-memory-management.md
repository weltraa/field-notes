<a id='top'></a>

## Dynamic memory management

**Dynamic allocation** lets us choose how much storage to request at
runtime and keep it after the function that requested it returns.
Include `<stdlib.h>` for the allocation functions and `free`.

### Choosing an allocator

| Call | Effect on success |
|---|---|
| `malloc(bytes)` | Allocates uninitialized storage. |
| `calloc(count, size)` | Allocates an array and sets every bit to zero. |
| `realloc(ptr, bytes)` | Resizes an allocation, possibly moving it. |
| `free(ptr)` | Releases an allocation. |

For a positive size, a null result signals allocation failure. Handle
empty arrays separately because zero-size requests have
implementation-defined behavior.

All-zero bits represent integer zero. For pointers and floating-point
values, initialize each element explicitly to get `NULL` or `0.0`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Allocating an array

Given `int *nums`, `malloc(count * sizeof *nums)` requests space for
`count` integers. Here `sizeof *nums` uses the type of the element
without reading through the pointer. `sizeof nums` measures the pointer.
A [variable length array](./09-arrays.md#variable-length-arrays-c99)
<sup>C99</sup> can require runtime evaluation of `sizeof`.

Check the size **before multiplying**. A wrapped byte count could
allocate a buffer too small for the array.

- For `count` elements, require `count <= (size_t)-1 / sizeof *nums`.
- To double the capacity, check `count <= (size_t)-1 / sizeof *nums / 2`
  before computing `count * 2`.

`(size_t)-1` is the largest value of `size_t`. In C99, `<stdint.h>`
provides the same limit as `SIZE_MAX`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Resizing without losing data

Keep the result of `realloc` in a temporary pointer. If a request for a
positive size fails, the original allocation remains valid.

```c
#include <stdlib.h>

int resize(int **nums, size_t count) {
  int *next;

  if (count == 0 || count > (size_t)-1 / sizeof *next) {
    return 0;
  }
  next = realloc(*nums, count * sizeof *next);
  if (next == NULL) {
    return 0;
  }
  *nums = next;
  return 1;
}
```

Call `resize(&p, count)` with `p` set to `NULL` or the start of a live
allocation. A null pointer makes `realloc` act like `malloc`. This
helper rejects a zero count and leaves `p` unchanged on failure.

On success, `realloc` preserves the contents up to the smaller of the
two sizes. Initialize new elements before reading them. Rebuild pointers
into the array from the new base, even if the address stays the same.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Ownership and cleanup

An **owner** must release the allocation exactly once. Losing the last
pointer to a live allocation leaks memory. Check the function's contract
to learn who owns its result and how to release it.

- Pass the current allocation's base pointer to `free`. Freeing the same
  block twice has undefined behavior. So does passing a pointer into the
  middle of the block or the address of a local variable. `free(NULL)`
  does nothing.
- A **borrowed pointer**, such as a match returned by `strchr`, depends
  on the original storage. After `free`, stop using every pointer into
  the block. Setting one pointer to `NULL` cannot reset other copies.
- An [opaque handle](./02-compilation-and-linking.md#opaque-handles) may
  require a library function that releases other resources as well.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [11. Characters and strings](./11-characters-and-strings.md) ·
[Contents](./README.md#contents) ·
[13. Structures](./13-structures.md) →
