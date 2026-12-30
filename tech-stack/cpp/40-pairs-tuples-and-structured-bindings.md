<a id='top'></a>

## Pairs, tuples and structured bindings

A function can return related values as one object. **Structured
bindings** <sup>C++17</sup> let the caller give each component a local
name at initialization.

### Choosing a result type

| Type | Best fit |
|---|---|
| `std::pair` <sup>C++98</sup> | Two values with clear roles. |
| `std::tuple` <sup>C++11</sup> | A positional group in generic code. |
| A named `struct` | Fields whose meaning matters throughout the API. |

A pair from `<utility>` exposes `first` and `second`. For a tuple
from `<tuple>`, use `std::get<0>(value)` to read the first component.
`std::get<T>(value)` <sup>C++14</sup> works when `T` occurs exactly
once. The index or type must be known at compile time.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Returning a named result

A named result lets callers use a single field without remembering
its position. Returning a record also avoids output parameters.

```cpp
#include <print>

struct Parts {
    unsigned quotient;
    unsigned remainder;
};

constexpr Parts split_minutes(unsigned minutes)
{
    return {minutes / 60, minutes % 60};
}

int main()
{
    const auto [hours, minutes] = split_minutes(125);
    std::println("{} {}", hours, minutes); // => 2 5
}
```

The returned `Parts` is constructed directly as the result. A structured
binding uses declaration order, so `hours` refers to the first field
regardless of its spelling. Keeping the result together with
`const auto parts = split_minutes(125);` also permits `parts.remainder`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Binding by value or reference

For a named `std::pair<std::string, int> entry`, a structured binding
first introduces a hidden object or reference. The individual names
then give access to its components.

| Declaration | Effect |
|---|---|
| `auto [s, n] = entry;` | Copy the pair once and name the copy's fields. |
| `auto& [s, n] = entry;` | Bind to the original fields. |
| `const auto& [s, n] = entry;` | Read the original fields without copying. |
| `auto&& [s, n] = expr;` | Bind to an lvalue or rvalue. |

With `auto&&`, the hidden reference follows the initializer's value
category. The names `s` and `n` are lvalue expressions in either case.
With `auto&`, incrementing `n` changes `entry.second`. In a loop such
as `for (const auto& [key, value] : counts)`, borrowing a map entry
can avoid copying a string on each iteration.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Unpacking arguments

`std::apply` <sup>C++17</sup> from `<tuple>` passes the components of
a tuple-like object as separate arguments to a callable.

```cpp
#include <print>
#include <tuple>
#include <utility>

int main()
{
    constexpr std::pair values{3, 4};
    constexpr auto add = [](int a, int b) { return a + b; };
    std::println("{}", std::apply(add, values)); // => 7
}
```

To assign into existing variables, use `std::tie(a, b) = values;`
<sup>C++11</sup>. For new names, a structured binding keeps declaration
and initialization together.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [39. Ranges and views](./39-ranges-and-views.md) ·
[Contents](./README.md#contents) ·
[41. Optional, variant and any](./41-optional-variant-and-any.md) →
