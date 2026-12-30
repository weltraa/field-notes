<a id='top'></a>

## Pointers

A **pointer** <sup>C++98</sup> can hold an object's address or a null
pointer value. Use `T*` for optional borrowed access and an
[owning type](./28-smart-pointers-and-ownership.md) to transfer ownership.

### Taking an address and following it

`&object` takes an address. For a pointer to a live object, `*p` refers
to that object and `p->member` means `(*p).member`. Use
`nullptr` <sup>C++11</sup> to express absence.

```cpp
#include <print>

struct Config {
    int limit{10};
};

int read_limit(const Config* config)
{
    return config ? config->limit : 0;
}

int main()
{
    Config settings{};
    Config* p = &settings;
    (*p).limit = 8;
    std::println("{}", read_limit(p)); // => 8

    p = nullptr;
    std::println("{}", read_limit(p)); // => 0
}
```

`if (p)` checks whether the pointer is non-null. A pointer to a destroyed
object can still be non-null. Keep the object alive throughout the borrow.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Reading `const`

Read outward from `p`. A `const` after the `*` fixes the pointer itself.
A `const` on the element type restricts access through the pointer.

| Declaration with `int x{};` | Can `p` point elsewhere? | Write via `*p`? |
|---|---|---|
| `int* p = &x;` | Yes | Yes |
| `const int* p = &x;` | Yes | No |
| `int* const p = &x;` | No | Yes |
| `const int* const p = &x;` | No | No |

`int const*` and `const int*` mean the same thing. Either lets the
caller pass the address of a constant or a mutable integer.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Pointer arithmetic

For an array of `n` elements, adding `i` to a pointer to the first
element advances by `i` elements. `p[i]` means `*(p + i)`. Stay inside
the array or at its one-past-the-end position even when forming a pointer.

The one-past pointer can mark the end of a range. Never dereference it.
Subtracting two positions in the same array gives their distance in
elements if it fits in `std::ptrdiff_t` from `<cstddef>`. A
[span](./15-arrays-and-spans.md) carries the element count with the
starting address.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [13. References](./13-references.md) ·
[Contents](./README.md#contents) ·
[15. Arrays and spans](./15-arrays-and-spans.md) →
