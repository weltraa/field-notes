<a id="readme-top"></a>

## Arrays and spans

An **array** owns a fixed number of elements stored next to each
other. A **span** borrows consecutive elements and remembers how
many there are. The owner and the view have different lifetimes.

### Choosing the owner

| Type | When to choose it |
|---|---|
| `std::array<int, 4>` from `<array>` | We know the size at compile time and want a value we can copy or return. |
| `int[4]` | An existing interface requires a built-in array. |
| `std::vector<int>` from `<vector>` | We need to choose or change the size while running. |
| `std::span<const int>` from `<span>` | A function only needs to read a consecutive sequence owned elsewhere. |

`std::array<int, 4> counts{};` initializes all four integers to
zero. `std::array counts{4, 2, 7, 3};` deduces the type and size
from the values. Both provide `size()`, `begin()` and `end()`.

A built-in array can lose its size when passed to a function.
The parameter `int values[4]` adjusts to `int* values`. A caller
could pass a pointer to a single integer. A fixed-extent span can
make the expected count part of the type.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Passing a view

Suppose we want the sum for one part of a day. The calculation only
needs a sequence of counts. The caller can decide which hours to use.

`hourly_sales.cpp`

```cpp
#include <algorithm>
#include <array>
#include <functional>
#include <print>
#include <span>

[[nodiscard]] constexpr long long total(std::span<const int> counts)
{
    return std::ranges::fold_left(counts, 0LL, std::plus{});
}

int main()
{
    const std::array sales{4, 2, 7, 3};
    const std::span day{sales};

    std::println("{}", total(day));               // => 16
    std::println("{}", total(day.subspan(1, 2))); // => 9
    std::println("{}", total(day.last(1)));       // => 3
}
```

`fold_left` starts from `0LL` and adds each element to the running
total. The same function accepts a vector of integers or a built-in
integer array. An empty span gives us zero.

<details>
<summary><strong>Under the hood</strong> · How much does a slice cost?</summary>

`subspan(1, 2)` creates a view that starts at the second element.
This takes constant time and copies no elements. A dynamic-extent
span typically stores a pointer and a count. For `std::span<int, 4>`
the count is already part of the type.

Adding the values still visits every selected element. The view
saves us the allocation and copy of a temporary collection.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Indexing and slicing

Indices start at zero. With `day` from the example, the final index
is `3`.

| Expression | What it gives us |
|---|---|
| `day[2]` | The third element, `7`. |
| `day.first(2)` | A view of `4, 2`. |
| `day.subspan(1)` | A view of `2, 7, 3`. |
| `day.subspan<1, 2>()` | A view of `2, 7` whose type records the length `2`. |
| `day.size()` | Number of elements, `4`. |
| `day.size_bytes()` | Number of bytes in those elements, `4 * sizeof(int)`. |

In C++23, `span::operator[]` and slicing require valid bounds.
Check `index < day.size()` for an unsigned index. For a slice,
check `offset <= day.size()` before checking
`count <= day.size() - offset`. This avoids overflow in
`offset + count`. For a checked access on the owning array,
`sales.at(index)` throws `std::out_of_range` for an invalid index.

**What if the data forms a grid?** `std::mdspan` from `<mdspan>`
can view six consecutive elements as two rows of three. With the
default `std::layout_right`, `grid[1, 0]` refers to the fourth
element and `grid[1, 2]` to the sixth. Walking across each row in
the inner loop visits consecutive elements, which can help cache
locality. With `std::layout_left`, walk down each column instead.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Views and lifetimes

`std::span<const int>` prevents changes through the view.
`const std::span<int>` fixes which region we view while still
allowing writes to its elements.

A span doesn't keep its owner alive. Returning a span into a local
array leaves it dangling. A vector can invalidate a span by
reallocating or destroying the selected elements. If the result
must survive independently, return an owning collection.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [13. References and pointers](./13-references-and-pointers.md) · [Contents](./README.md#contents) · [15. Strings and string views](./15-strings-and-string-views.md) →
