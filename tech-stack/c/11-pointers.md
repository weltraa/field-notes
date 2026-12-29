<a id="readme-top"></a>

## Pointers

A **pointer** can hold the address of another object. When we follow
the pointer to read or change that object, we **dereference** it.

### Addresses and values <sup>C89</sup>

Think of a shop with six cups on the shelf. We can update the count
directly or give a function the address of the count.

`sell_one.c` <sup>C89</sup>

```c
#include <stdio.h>

void sell_one(int *stock)
{
    if (*stock > 0) {
        --(*stock);
    }
}

int main(void)
{
    int cups = 6;
    int *p = &cups;

    sell_one(p);
    printf("%d %d\n", cups, *p); /* => 5 5 */
    return 0;
}
```

| Expression | Meaning |
|---|---|
| `int *p` in a declaration | Declare `p` as a pointer to an `int`. |
| `&cups` | Take the address of `cups`. |
| `p` | Read the address stored in the pointer. |
| `*p` | Access the integer at that address. |
| `&p` | Take the address of the pointer itself. Its type here is `int **`. |

**Where does the star go?** In `int *p, n;` only `p` is a pointer.
Write `int *p, *q;` for two pointers, or declare them separately.

<details>
<summary><strong>Under the hood</strong> · How can a function change a caller's variable?</summary>

C passes arguments by value. `sell_one` receives a copy of the
address in `p`. Both pointers lead to the same integer, so changing
`*stock` changes `cups`. Assigning a new address to `stock` would
only change the local copy.

To change `p` itself, a function could take an `int **slot`,
receive `&p` and assign a new address to `*slot`.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### When can we follow a pointer? <sup>C89</sup>

| Pointer | What to check |
|---|---|
| `int *p = NULL;` | It points to no object. Check `p != NULL` before use. |
| `int *p;` as an automatic local | It starts with an indeterminate value. Assign it before even testing it. |
| `int *p = &cups;` | `cups` must still be alive when we use `p`. |
| A pointer just past the last element | Use it as a [stopping point](./12-pointer-arithmetic.md). Never dereference it. |

**A non-null pointer can still be invalid.** Returning the address
of an ordinary local variable leaves the caller with a pointer to
an object whose lifetime has ended. The same problem arises after
`free`. Setting one pointer to `NULL` leaves any other copies unsafe
to use.

`NULL` is a null pointer constant provided by headers including
`<stddef.h>` and `<stdio.h>`. To print an object pointer, use
`printf("%p\n", (void *)p)`. The output format varies by system.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading pointer types <sup>C89</sup>

The position of `const` tells us what we can change through a name.

| Declaration | Can we assign to `p`? | Can we assign to `*p`? |
|---|---|---|
| `int *p = &cups;` | Yes | Yes |
| `const int *p = &cups;` | Yes | No |
| `int *const p = &cups;` | No | Yes |
| `const int *const p = &cups;` | No | No |

`const int *` and `int const *` mean the same thing. We can still
change `cups` by its own name if it was declared as a plain `int`.

A `void *` can hold the address of an object. For example, after
`void *address = &cups;`, `int *p = address;` works without a cast.
Keep any qualifiers, using `const void *` for a `const int *`.
[Function pointers](./19-function-pointers-and-callbacks.md) have
their own rules.

**Does a cast change the object?** Casting an `int *` to `float *`
can violate alignment requirements. Even with suitable alignment,
reading the `int` through that `float *` has undefined behavior.
Convert the value with `(float)cups`. To inspect its raw bytes,
use a pointer to `unsigned char`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### The restrict qualifier <sup>C99</sup>

`restrict` lets a function promise how it will access the objects
behind its pointers. Consider a function that copies numbers while
doubling each one.

`double_prices.c` <sup>C99</sup>

```c
#include <stdio.h>

void double_prices(int *restrict out, const int *restrict in, size_t n)
{
    for (size_t i = 0; i < n; ++i) {
        out[i] = in[i] * 2;
    }
}

int main(void)
{
    int prices[] = { 3, 5 };
    int result[2];

    double_prices(result, prices, 2);
    printf("%d %d\n", result[0], result[1]); /* => 6 10 */
    return 0;
}
```

Here every element written through `out` must be separate from
those read through `in`. The compiler may use that promise to
reorder work. Calling `double_prices(prices, prices, 2)` would
break the promise and cause undefined behavior.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [10. Arrays](./10-arrays.md) · [Contents](./README.md#contents) · [12. Pointer arithmetic](./12-pointer-arithmetic.md) →
