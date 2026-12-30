<a id='top'></a>

## Enumerations

An **enumeration** gives a set of named values a distinct type. Each
name is an *enumerator* with an underlying integer value.

### Naming the choices

Prefer a scoped `enum class` <sup>C++11</sup> for related choices. Its
names belong to the enumeration, and converting a value to an integer
requires an explicit step. An unscoped `enum` <sup>C++98</sup> introduces
its names into the surrounding scope and allows implicit integer
conversion.

```cpp
#include <optional>
#include <print>
#include <utility>

enum class State : unsigned {
    idle = 10,
    running = 20,
    stopped = 30
};

constexpr std::optional<State> decode(unsigned code)
{
    using enum State;
    const auto state = static_cast<State>(code);
    switch (state) {
    case idle:
    case running:
    case stopped:
        return state;
    }
    return std::nullopt;
}

int main()
{
    constexpr auto state = State::running;
    std::println("{}", std::to_underlying(state)); // => 20
    std::println("{}", decode(15).has_value());    // => false
}
```

`using enum State;` <sup>C++20</sup> makes the enumerator names available
inside `decode`. Keep its scope small. Omitting `default` lets a compiler
warn when a new enumerator has no case.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Reading and writing numeric codes

For `enum class Size { small, large };` the underlying type defaults to
`int`. Without explicit values, enumeration starts at zero and increments
by one. Choose explicit codes when an external format depends on them.

`std::to_underlying` <sup>C++23</sup> returns the code in the underlying
type, here `unsigned`. In the other direction, `static_cast<State>(15u)`
produces a value with no matching name. The cast performs no membership
check. The switch accepts only supported codes and returns an empty
[`std::optional`](./41-optional-variant-and-any.md) for the rest.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [16. Strings and string views](./16-strings-and-string-views.md) ·
[Contents](./README.md#contents) ·
[18. Type aliases](./18-type-aliases.md) →
