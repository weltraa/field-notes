<a id='top'></a>

## Type traits and metaprogramming

A **type trait** asks a question about a type or forms a related
type at compile time. The standard traits live in `<type_traits>`
<sup>C++11</sup>.

### Asking about a type

The suffix `_t` <sup>C++14</sup> names a transformed type. The suffix
`_v` <sup>C++17</sup> gives a value. For `using T = const int&;`,
the reference and the object it refers to have different properties.

| Trait | Result |
|---|---|
| `std::is_reference_v<T>` | `true` |
| `std::is_const_v<T>` | `false` |
| `std::remove_reference_t<T>` | `const int` |
| `std::remove_cvref_t<T>` <sup>C++20</sup> | `int` |
| `std::is_same_v<std::remove_cvref_t<T>, int>` | `true` |

A reference has no top-level `const`. To test the referred-to type,
use `std::is_const_v<std::remove_reference_t<T>>`. Removing the reference
first preserves the object's qualification.

For enumeration types, `std::is_enum_v<T>` accepts both kinds.
`std::is_scoped_enum_v<T>` <sup>C++23</sup> identifies scoped enums.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Selecting an implementation

A [constraint](./30-concepts-and-constraints.md) controls which types
are accepted. An `if constexpr` <sup>C++17</sup> selects code inside
a template for an accepted type.

```cpp
#include <concepts>
#include <print>
#include <type_traits>

constexpr bool negative(std::integral auto value)
{
    using T = decltype(value);
    if constexpr (std::is_signed_v<T>) {
        return value < 0;
    } else {
        return false;
    }
}

int main()
{
    static_assert(negative(-3));
    static_assert(!negative(3u));
    std::println("{}", negative(-1)); // => true
}
```

For an unsigned argument the compiler discards the comparison during
instantiation. For a signed argument the value can still be known
only at runtime. Both branches must parse, and errors independent of
the template arguments can still be diagnosed.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Choosing the simplest tool

Use **metaprogramming** when the answer changes a type or the operations
that need to compile. For a calculation that only produces a value,
start with an ordinary function and add `constexpr` if needed.

| Goal | Tool |
|---|---|
| Check a compile-time property | `static_assert` <sup>C++11</sup> |
| Limit valid calls | A concept or requires-clause. |
| Choose between two types | `std::conditional_t<condition, A, B>` |
| Select an implementation inside a template | `if constexpr` |

If the same expression works for every permitted type, write it once.
Extra specializations can increase build time and code size.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [30. Concepts and constraints](./30-concepts-and-constraints.md) ·
[Contents](./README.md#contents) ·
[32. Lambdas and function objects](./32-lambdas-and-function-objects.md) →
