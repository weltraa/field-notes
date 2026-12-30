<a id='top'></a>

## References

A **reference** <sup>C++98</sup> gives an existing object another name.
Use one to borrow an object that must be present.

### Binding a reference

An lvalue reference `T&` binds to an object when initialized. Assignment
through the reference changes that object. The binding stays fixed.

```cpp
#include <print>

void reset(int& value)
{
    value = 0;
}

int main()
{
    int x{3};
    int y{7};
    int& alias = x;

    alias = y;
    std::println("{} {}", x, y);     // => 7 7
    std::println("{}", &alias == &x); // => true

    reset(alias);
    std::println("{} {}", x, y);     // => 0 7
}
```

`&alias` gives the address of `x`. A `const int&` would allow reading
`x` while preventing assignment through that reference. The original
`x` could still change through another name.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Choosing a parameter

| Parameter | Intent |
|---|---|
| `int n` | Work with an independent copy of a small value. |
| `const T& x` | Read an object without copying it. |
| `T& x` | Modify the caller's object. |
| `const T* p` | Read an object if present. |
| `std::span<const T> xs` | Read a contiguous sequence. |

A `const T&` can also bind to a temporary. An **rvalue reference**
`T&&` <sup>C++11</sup> can bind to a temporary or an object offered for
reuse. The [value category](./24-value-categories.md) of the argument
helps determine which overload a call selects.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Keeping a borrow valid

A reference can dangle if its object dies. Return a value when the caller
needs to keep a local result. Return a reference only when the caller can
rely on the [object's lifetime](./26-object-lifetime.md).

A container can stay alive while its elements move. When a vector
reallocates, obtain fresh references to its elements before using them.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [12. Namespaces](./12-namespaces.md) ·
[Contents](./README.md#contents) ·
[14. Pointers](./14-pointers.md) →
