<a id="readme-top"></a>

## Templates and generic programming

A **template** describes a family of functions or types. Start
with one operation that makes sense for several inputs. Keep
what the operation does visible in its name.

### Finding a range of values

The smallest and largest observations can describe a batch of
temperatures, prices or quantities. We want the two values even
after the original array of numbers goes away.

`observations.cpp`

```cpp
#include <algorithm>
#include <array>
#include <concepts>
#include <cstddef>
#include <print>

template<std::totally_ordered T>
struct Bounds {
    T low;
    T high;
};

template<std::totally_ordered T, std::size_t N>
    requires (N > 0) && std::copy_constructible<T>
constexpr Bounds<T> bounds(const std::array<T, N>& values)
{
    const auto [low, high] = std::ranges::minmax_element(values);
    return {*low, *high};
}

int main()
{
    constexpr std::array prices{250, 350, 125};
    constexpr auto result = bounds(prices);

    static_assert(result.low == 125);
    std::println("{} to {}", result.low, result.high); // => 125 to 350

    const auto batch = bounds(std::array{3u, 7u, 4u, 2u});
    std::println("{} to {}", batch.low, batch.high);   // => 2 to 7
}
```

The [algorithm](./33-algorithms.md) finds the positions of both
extremes in one pass. The function borrows the array and copies
the two selected elements into the result. Returning the positions
instead would leave us with dangling iterators for the temporary
array in the second call.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading template parameters

| Part | What it represents |
|---|---|
| `T` | A type, such as `int` or `unsigned int`. |
| `N` | A compile-time value, the number of array elements. |
| `std::totally_ordered` | A [concept](./26-concepts-and-constraints.md) describing how our elements can be compared. |
| `requires (N > 0)` | Exclude empty arrays. We need two valid positions to dereference. |
| `std::copy_constructible<T>` | Require that we can copy the two elements into the result. |

Copying a number gives us an independent value. A copy of a
[`std::string_view`](./15-strings-and-string-views.md) still borrows
the same text. A constraint on copying can't extend that text's lifetime.

`bounds(prices)` deduces `T` as `int` and `N` as `3` from the
argument type. The caller could also write `bounds<int, 3>(prices)`.
Deduction saves us from repeating details that the array already
provides.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Class templates and deduction

`Bounds<int>` and `Bounds<unsigned>` are different types. Each
contains two members of the chosen type. A class template can
also expose operations that depend on that type.

- `Bounds<int>{2, 7}` selects the element type explicitly.
- `Bounds{2, 7}` deduces it from the aggregate members.
  This is **class template argument deduction** (CTAD).
- `std::array{2, 7}` deduces both the type and the length.
  Mixing `2` and `7u` doesn't deduce a single element type here.

For a function that accepts only one kind of number, a regular
function can be easier to read. Introduce a template when there
is a useful operation to share.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Instantiation and cost

<details>
<summary><strong>Under the hood</strong> · Does the program inspect each element's type at runtime?</summary>

The compiler substitutes the deduced arguments into the template.
When a definition is needed, it can **instantiate** the corresponding
function. For `bounds<int, 3>`, the element type and the array
length are both known before the program runs. There is no runtime
type test in the loop.

</details>

Knowing the type and length can help the compiler inline and
optimize a call. Many distinct combinations can also increase
compilation time and executable size. If length doesn't affect
the algorithm, consider taking [`std::span<const T>`](./14-arrays-and-spans.md)
and handling an empty input at runtime.

Keep a template's definition available where it is instantiated,
usually in a [header](./40-preprocessor-headers-and-modules.md).

**What if the library only supports a few types?** For a class
template `Report<T>`, a header can declare `extern template class Report<int>;`
after the class definition. One source file that sees the member
definitions supplies `template class Report<int>;`. This *explicit
instantiation* can reduce repeated compilation for that type. It
doesn't prevent clients from requesting `Report<double>`. Use a
[constraint](./26-concepts-and-constraints.md) if other types must
be rejected at compile time.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [24. Smart pointers and ownership](./24-smart-pointers-and-ownership.md) · [Contents](./README.md#contents) · [26. Concepts and constraints](./26-concepts-and-constraints.md) →
