<a id='top'></a>

## Constants and compile-time evaluation

A value can stay fixed for one run even when the program reads it
from a file. A **constant expression** meets stricter requirements
that allow the compiler to evaluate it during translation.

### Choosing a specifier

| Specifier | What does it require? |
|---|---|
| `const` <sup>C++98</sup> | Read-only access through this type |
| `constexpr` <sup>C++11</sup> | Constant initialization for an object |
| `consteval` <sup>C++20</sup> | An immediate function |
| `constinit` <sup>C++20</sup> | Static initialization for a variable |

- A `const int` can have a runtime initializer. A `constexpr int`
  is const and requires a constant expression as its initializer.
- A `constexpr` function can participate in constant evaluation and
  can also take runtime arguments. An ordinary call to a `consteval`
  function must produce a constant expression.
- `constinit` applies to variables with static or thread
  [storage duration](./11-scope-linkage-and-storage-duration.md).
  It rejects dynamic initialization. A namespace-scope declaration
  such as `constinit int calls = 0;` still allows later updates.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Checking a calculation

Use one function for compile-time checks and runtime input when
both need the same calculation.

```cpp
#include <print>

[[nodiscard]] constexpr bool in_bounds(int index, int size) noexcept
{
    return index >= 0 && index < size;
}

int main(int argc, char**)
{
    constexpr bool first = in_bounds(0, 3);
    static_assert(first);
    static_assert(!in_bounds(-1, 3));
    static_assert(!in_bounds(3, 3));

    std::println("{}", in_bounds(1, argc)); // => false
}
```

Run without extra arguments. On a typical shell, `argc` is one for
the program name alone. The last call tests whether a first extra
argument exists.

The initializer for `first` and the `static_assert` conditions must
be constant expressions. The last call can run at runtime because
`argc` comes from the execution environment. Large compile-time
calculations can increase build time.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Choosing a path with `if consteval`

`if consteval` <sup>C++23</sup> selects its first branch during
manifest constant evaluation, as in a `constexpr` initializer.

```cpp
#include <print>
#include <string_view>

constexpr std::string_view evaluation()
{
    if consteval {
        return "constant";
    } else {
        return "runtime";
    }
}

int main()
{
    constexpr auto first = evaluation();
    std::println("{}", first);        // => constant
    std::println("{}", evaluation()); // => runtime
}
```

The second call reports `"runtime"` even if the optimizer folds it.
This distinction lets a library use a simple implementation during
constant evaluation and a specialized runtime operation. Both paths
should implement the same contract.

Use [`if constexpr`](./09-control-flow.md#compile-time-branches) to
select code from a compile-time condition such as a property of a type.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [04. Variables and initialization](./04-variables-and-initialization.md) ·
[Contents](./README.md#contents) ·
[06. Type deduction](./06-type-deduction.md) →
