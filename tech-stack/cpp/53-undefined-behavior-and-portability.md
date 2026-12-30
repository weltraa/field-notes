<a id='top'></a>

## Undefined behavior and portability

A successful build and a plausible result cannot establish that the
program meets the language and library requirements.

### What the standard guarantees

| Category | Meaning |
|---|---|
| Defined | The rules determine the result for the given inputs. |
| Implementation-defined | The implementation documents its choice. |
| Unspecified | Several outcomes are allowed. The choice can vary. |
| Undefined behavior | The standard imposes no requirements. |

Integer division truncates toward zero <sup>C++11</sup>, so `-7 / 2` gives
`-3`. The signedness of plain `char` is implementation-defined.

In `report(left(), right())` the argument order is unspecified. The
evaluations are indeterminately sequenced <sup>C++17</sup>. One completes
before the other. Use separate statements when the order matters.

Signed overflow, invalid dereferences and data races have undefined
behavior. For a signed `int x`, every defined evaluation of `x + 1 > x`
is true, so an optimizer can replace the comparison with `true`.
Check the [limit](./03-fundamental-types-and-limits.md) before adding.

For portable files, specify byte order and field widths. A raw object
representation may include padding, addresses or platform-specific layout.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Checking a boundary without overflowing

Unsigned arithmetic wraps modulo a power of two. A check such as
`offset + count <= data.size()` can therefore accept an invalid range.
Check the offset before subtracting it from the size.

**`window.cpp`**

```cpp
#include <array>
#include <cstddef>
#include <limits>
#include <optional>
#include <print>
#include <span>

using View = std::span<const int>;

[[nodiscard]] std::optional<View> window(View data, std::size_t offset,
                                         std::size_t count)
{
    if (offset > data.size() || count > data.size() - offset) {
        return std::nullopt;
    }
    return data.subspan(offset, count);
}

int main()
{
    constexpr std::array data{10, 20, 30, 40};
    constexpr auto huge = std::numeric_limits<std::size_t>::max();

    if (const auto middle = window(data, 1, 2)) {
        std::println("{}", middle->size()); // => 2
    }
    std::println("{}", window(data, 4, 0).has_value());    // => true
    std::println("{}", window(data, 1, huge).has_value()); // => false
}
```

`||` skips the subtraction when the offset is too large. An empty window
at the end is valid. An absent result signals an invalid request.
The returned [span](./15-arrays-and-spans.md) borrows its storage.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Diagnostics and boundary tests

| Check | Cases to review |
|---|---|
| Lifetime | A temporary behind a view or a pointer after reallocation |
| Bounds | An empty container's `front()` or a dereferenced end iterator |
| Types | Narrowing or access through an incompatible type |
| Preconditions | Sorting with `<=` or searching an incorrectly ordered range |
| Synchronization | Conflicting accesses without an ordering guarantee |

With GCC, AddressSanitizer detects many invalid accesses and
UndefinedBehaviorSanitizer checks operations such as signed overflow.

```sh
g++ -std=c++23 -g -O1 -Wall -Wextra -pedantic-errors \
    -fsanitize=address,undefined -fno-omit-frame-pointer window.cpp -o window
./window
```

Test empty, single-element, largest valid and first invalid inputs.
A clean run covers only the paths exercised. Use a separate build
with `-fsanitize=thread` to check concurrent code for data races.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [52. Coroutines and generators](./52-coroutines-and-generators.md) ·
[Contents](./README.md#contents) ·
[54. Performance and measurement](./54-performance-and-measurement.md) →
