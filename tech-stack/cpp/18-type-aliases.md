<a id='top'></a>

## Type aliases

A **type alias** gives an existing type another name. It changes how a
declaration reads while preserving the type's operations and conversions.

### Declaring an alias

Both declarations below give `unsigned` the name `Count`.

| Syntax | Declaration |
|---|---|
| Alias declaration <sup>C++11</sup> | `using Count = unsigned;` |
| Typedef <sup>C++98</sup> | `typedef unsigned Count;` |

`Count` and `unsigned` denote the same type. A function taking `Count`
and one with the same name taking `unsigned` have the same parameter
type, so these declarations cannot create separate overloads.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Alias templates

An **alias template** <sup>C++11</sup> names a family of types. Here
`std::integral` <sup>C++20</sup> limits the element type to integral types.

```cpp
#include <concepts>
#include <print>
#include <vector>

template<std::integral T>
using Counts = std::vector<T>;

int main()
{
    Counts<int> nums{2, 4, 6};
    static_assert(std::same_as<Counts<int>, std::vector<int>>);
    std::println("{}", nums.size()); // => 3
}
```

The alias adds no wrapper or allocation. Each vector manages its elements
as usual.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Choosing a distinct type

Two aliases of `unsigned` called `Row` and `Column` would allow a caller
to swap arguments by mistake. Define `struct Row { unsigned value; };`
and `struct Column { unsigned value; };` to let the compiler distinguish
them. A [structure](./19-structures-and-classes.md) around one number
requires no separate allocation.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [17. Enumerations](./17-enumerations.md) ·
[Contents](./README.md#contents) ·
[19. Structures and classes](./19-structures-and-classes.md) →
