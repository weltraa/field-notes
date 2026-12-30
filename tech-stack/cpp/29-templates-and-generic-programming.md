<a id='top'></a>

## Templates and generic programming

Function and class **templates** <sup>C++98</sup> describe families of
functions and classes. Use a template when several types support the
same useful operation. A concrete function often suffices for one type.

### Finding a range of values

A function template can borrow an array and return its smallest and
largest elements by value. The size is known at compile time.

```cpp
#include <algorithm>
#include <array>
#include <concepts>
#include <cstddef>
#include <print>

template<class T>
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
    constexpr std::array nums{5, -2, 3};
    constexpr auto result = bounds(nums);
    static_assert(result.low == -2 && result.high == 5);

    const auto other = bounds(std::array{3u, 7u, 2u});
    std::println("{} {}", other.low, other.high); // => 2 7
}
```

`std::ranges::minmax_element` <sup>C++20</sup> finds both positions in
one pass. The [constraints](./30-concepts-and-constraints.md) require a
nonempty array of totally ordered, copy-constructible elements. Copying
the integers lets the result outlive the temporary array. A copied
`std::string_view` would still borrow its characters.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Template parameters and deduction

In `bounds(nums)`, the compiler deduces both arguments from the array.
We could also supply them explicitly with `bounds<int, 3>(nums)`.

| Parameter | Meaning |
|---|---|
| `class T` or `typename T` | A type, here `int`. |
| `std::size_t N` | A non-type parameter, here the constant `3`. |
| `std::totally_ordered T` | A type subject to a named constraint. |

**Class template argument deduction** (CTAD) <sup>C++17</sup> uses
initializers to deduce template arguments. `std::array{2, 7}` deduces
`std::array<int, 2>`. Mixing `2` and `7u` fails because the deduction
guide for `std::array` requires identical element types.

Aggregate deduction <sup>C++20</sup> also lets us write `Bounds{2, 7}`
for `Bounds<int>{2, 7}`. `Bounds<int>` and `Bounds<unsigned>` are
distinct types.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Specialization

Supplying template arguments selects a **specialization**. We can
provide a different definition for one exact case or for a pattern.

```cpp
#include <print>

template<class T>
struct Category {
    static constexpr int code = 0;
};

template<class T>
struct Category<T*> {
    static constexpr int code = 1;
};

template<>
struct Category<void*> {
    static constexpr int code = 2;
};

int main()
{
    static_assert(Category<int>::code == 0);
    static_assert(Category<int*>::code == 1);
    std::println("{}", Category<void*>::code); // => 2
}
```

The **primary template** handles the general case. The partial
specialization `Category<T*>` matches pointers and the explicit
specialization with `template<>` handles exactly `void*`. Declare it
before the first use that would implicitly instantiate that case in
each translation unit.

Class templates and variable templates <sup>C++14</sup> allow partial
specialization. For function templates, use overloading or constraints
to handle a family of arguments.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Instantiation and cost

**Instantiation** generates a definition from a template when needed.
For `bounds<int, 3>`, both arguments are known before execution.
The compiler can optimize for each combination. Many combinations can
increase build time and binary size. If only the element type matters,
consider a [span](./15-arrays-and-spans.md) with a runtime length.

Keep definitions available at the point of implicit instantiation,
usually in a header. To share work for a frequently used class type,
place `extern template class Report<int>;` <sup>C++11</sup> after
the class template in the header. In one source file with the member
definitions, supply `template class Report<int>;`.

This **explicit instantiation** uses the existing template definition.
It leaves `Report<double>` available. Use constraints to limit the
permitted types.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [28. Smart pointers and ownership](./28-smart-pointers-and-ownership.md) ·
[Contents](./README.md#contents) ·
[30. Concepts and constraints](./30-concepts-and-constraints.md) →
