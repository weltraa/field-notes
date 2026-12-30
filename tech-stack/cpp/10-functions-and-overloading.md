<a id='top'></a>

## Functions and overloading

A *function* describes an operation through its parameters and return
type. Choose names and types that make the inputs, results and possible
changes clear at the call site.

### A function with two results

Return related results in a single record with named fields.
This function divides a count into complete groups and a remainder.
By contract, a group size of zero leaves every element ungrouped.

```cpp
#include <print>

struct Split {
    unsigned groups{};
    unsigned remaining{};
};

[[nodiscard]] constexpr Split split(unsigned count, unsigned size = 8)
{
    if (size == 0) {
        return {.groups = 0, .remaining = count};
    }
    return {.groups = count / size, .remaining = count % size};
}

int main()
{
    constexpr auto result = split(19);
    static_assert(result.groups == 2);
    static_assert(result.remaining == 3);
    static_assert(split(19, 0).remaining == 19);

    const auto [groups, left] = split(19, 6);
    std::println("{} groups, {} left", groups, left); // => 3 groups, 1 left
}
```

- `count` and `size` are **parameters**. In `split(19, 6)`, the
  supplied expressions `19` and `6` are **arguments**.
- `Split` is the return type. A
  [structured binding](./40-pairs-tuples-and-structured-bindings.md)
  <sup>C++17</sup> gives its fields local names in declaration order.
- `[[nodiscard]]` <sup>C++17</sup> asks the compiler to warn when
  a caller discards the result.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Declaring a function

A **declaration** makes the function's name and type available for
checking calls. A **definition** also supplies the body. Make the
declaration visible before calling the function.

| Intent | Declaration |
|---|---|
| Take no arguments | `int count();` |
| Return no value | `void refresh();` |
| Read a cheap independent value | `int clamp(int value);` |
| Read a larger object without copying | `int total(const Record& data);` |
| Modify an existing object | `void reset(State& state);` |

Group inputs that describe a single concept. A pair of dimensions
gives width and height a common type. Independent inputs can keep
separate names.

```cpp
#include <print>

struct Dimensions {
    unsigned width;
    unsigned height;
};

constexpr bool fits(Dimensions item, Dimensions bounds)
{
    return item.width <= bounds.width && item.height <= bounds.height;
}

int main()
{
    const Dimensions image{640, 480};
    const Dimensions frame{800, 600};
    std::println("{}", fits(image, frame)); // => true
}
```

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Default arguments and overloads

A **default argument** <sup>C++98</sup> supplies an omitted trailing
argument. In the first example, `split(19)` calls the same function
as `split(19, 8)`. Write the default once on the declaration visible
to callers.

Names in a default argument are looked up where it is declared.
The expression is evaluated each time a call omits that argument.
If the default is `current_size()`, an explicit size skips that call.
Changing a default in a header requires callers to recompile to
pick up the new value.

Use **overloads** <sup>C++98</sup> for one operation that accepts
different kinds of inputs. Given `void show(int);` and
`void show(double);`, the compiler ranks viable candidates by how
well the arguments match.

| Call | Selected overload |
|---|---|
| `show(2)` | `int` is an exact match. |
| `show(2.5)` | `double` is an exact match. |
| `show(2.5f)` | Promotion to `double` beats conversion to `int`. |
| `show(2L)` | Ambiguous. Both require conversions of equal rank. |

A return type alone cannot distinguish overloads. Adding
`void show(int, int = 0);` would also make `show(2)` ambiguous.

Keep a default when its value is part of the public contract. If
the library chooses the current policy, provide `split(unsigned)`
and `split(unsigned, unsigned)` with no default. The first overload
can choose a size and call the second from the library's source file.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [09. Control flow](./09-control-flow.md) ·
[Contents](./README.md#contents) ·
[11. Scope, linkage and storage duration][next] →

[next]: ./11-scope-linkage-and-storage-duration.md
