<a id='top'></a>

## Arrays and spans

An **array** owns a fixed number of contiguous elements. A **span**
borrows contiguous elements and records their count.

### Choosing the owner

| Type | Size and ownership |
|---|---|
| `int[4]` <sup>C++98</sup> | Built-in array of four integers. |
| `std::array<int, 4>` <sup>C++11</sup> | Fixed size, copyable as a unit. |
| `std::vector<int>` <sup>C++98</sup> | Owns storage that can grow. |
| `std::span<int>` <sup>C++20</sup> | Borrows a sequence of any length. |

`std::array<int, 4> nums{};` initializes all four integers to zero.
`std::array nums{4, 2, 7, 3};` deduces the type and size <sup>C++17</sup>.
Both provide `size()`, `begin()` and `end()`.

A parameter declared `int nums[4]` adjusts to `int* nums`. A caller could
pass the address of a single integer. Use `std::span<int, 4>` to make the
expected count part of the parameter type.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Passing a view

A `std::span<const int>` parameter accepts a built-in array, a
`std::array` or a vector of integers. `std::ranges::fold_left` <sup>C++23</sup>
adds each selected element to the running total here. An empty span
leaves the initial value `0LL` unchanged.

```cpp
#include <algorithm>
#include <array>
#include <functional>
#include <print>
#include <span>

constexpr long long total(std::span<const int> nums)
{
    return std::ranges::fold_left(nums, 0LL, std::plus{});
}

int main()
{
    const std::array nums{4, 2, 7, 3};
    const std::span view{nums};

    std::println("{}", total(view));               // => 16
    std::println("{}", total(view.subspan(1, 2))); // => 9
    std::println("{}", total(view.last(1)));       // => 3
}
```

A dynamic-extent span typically holds a pointer and a count. Slicing
takes constant time and copies no elements. Summing the slice still
visits every selected element.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Indexing and slicing

| Expression | Result |
|---|---|
| `view[2]` | Third element, `7` |
| `view.first(2)` | View of `4, 2` |
| `view.subspan(1)` | View of `2, 7, 3` |
| `view.subspan<1, 2>()` | View of `2, 7` with fixed extent `2` |
| `view.size()` | Element count, `4` |
| `view.size_bytes()` | Storage size, `4 * sizeof(int)` |

Span indexing and slicing require valid bounds. For unsigned indices,
check `index < view.size()`. For a slice, check `offset <= view.size()`
before `count <= view.size() - offset` to avoid overflow in `offset + count`.
On the owning `std::array`, `nums.at(index)` throws `std::out_of_range`
for an invalid index.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Multidimensional views

`std::mdspan` <sup>C++23</sup> maps several indices to one storage
location. This grid uses the same six integers as the array.

```cpp
#include <array>
#include <mdspan>
#include <print>

int main()
{
    std::array nums{1, 2, 3, 4, 5, 6};
    std::mdspan grid{nums.data(), 2, 3};

    grid[1, 0] = 9;
    std::println("{} {}", nums[3], grid[1, 2]); // => 9 6
}
```

With the default `std::layout_right`, the rightmost index varies fastest.
Walk across each row in the inner loop to visit consecutive elements.
With `std::layout_left`, walk down each column. Supply enough storage for
the layout and keep each index within its dimension.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Views and lifetimes

`std::span<const int>` allows only reads through the view. A
`const std::span<int>` fixes the region while allowing element updates.

Neither span keeps the storage alive. Returning a view of a local array
leaves it dangling. A vector can invalidate a view by reallocating or
destroying the selected elements. Return an owning container for a
result that must survive independently.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [14. Pointers](./14-pointers.md) ·
[Contents](./README.md#contents) ·
[16. Strings and string views](./16-strings-and-string-views.md) →
