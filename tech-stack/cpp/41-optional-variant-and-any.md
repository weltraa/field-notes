<a id='top'></a>

## Optional, variant and any

Choose a type that describes the permitted states. A missing value,
a fixed set of alternatives and an open set of types require different
access checks.

### A value that might be missing

`std::optional<T>` <sup>C++17</sup> from `<optional>` holds either a
`T` or no value. `std::nullopt` expresses absence, leaving values
such as zero available for ordinary results.

```cpp
#include <optional>
#include <print>

constexpr std::optional<int> digit(char ch)
{
    if (ch < '0' || ch > '9') {
        return std::nullopt;
    }
    return ch - '0';
}

int main()
{
    const auto zero = digit('0');
    std::println("{}", zero.has_value()); // => true
    std::println("{}", zero.value_or(-1)); // => 0

    const auto doubled = digit('4').transform([](int n) { return 2 * n; });
    std::println("{}", doubled.value_or(-1)); // => 8
    std::println("{}", digit('x').value_or(-1)); // => -1
}
```

After `if (zero)` succeeds, `*zero` reads the stored value. Dereferencing
an empty optional has undefined behavior in C++23. Calling `value()`
on an empty optional throws `std::bad_optional_access`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Combining optional operations

The first three operations below were added in <sup>C++23</sup>.
They call the function only on the branch that needs it.

| Operation | With a value | Empty |
|---|---|---|
| `opt.transform(f)` | Wrap `f(*opt)` in an optional. | Stay empty. |
| `opt.and_then(f)` | Return the optional from `f(*opt)`. | Stay empty. |
| `opt.or_else(f)` | Keep the value. | Call `f()` for the same optional type. |
| `opt.value_or(x)` | Return the value. | Return the fallback. |

Use `and_then` when the next operation can also fail. It avoids
nesting optionals. If the caller needs a reason for failure, consider
[`std::expected`](./43-expected-and-error-propagation.md).

`opt.value_or(load())` always evaluates `load()` before the call.
`opt.or_else([] { return load_optional(); })` delays the lookup until
the optional is empty.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### A choice between known types

`std::variant` <sup>C++17</sup> from `<variant>` holds one of a fixed
list of alternatives. A visitor must handle every alternative.

```cpp
#include <print>
#include <string>
#include <variant>

struct Display {
    void operator()(int n) const { std::println("{}", n); }
    void operator()(const std::string& s) const { std::println("{}", s); }
};

int main()
{
    const std::variant<int, std::string> value = 42;
    std::visit(Display{}, value); // => 42
}
```

`std::get_if<int>(&value)` returns a pointer to the stored integer
or `nullptr`. A variant stores the active alternative inside itself
and needs room for the largest one. A string can still allocate its
own characters.

If a change of alternative throws, a variant can become
`valueless_by_exception()`. Visiting it then throws
`std::bad_variant_access`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### An open set of types

`std::any` <sup>C++17</sup> from `<any>` can hold an object of any
copy-constructible type. Storage can require an allocation. The consumer
must know which type to request.

For `std::any data = 42;`, `std::any_cast<int>(&data)` returns a
pointer to the integer. `std::any_cast<long>(&data)` returns `nullptr`
because the type must match exactly. The value form
`std::any_cast<long>(data)` throws `std::bad_any_cast` on that mismatch.
Prefer a variant when the alternatives are known so the compiler can
check the visitor.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [40. Pairs, tuples and structured bindings][previous] ·
[Contents](./README.md#contents) ·
[42. Error handling and exceptions](./42-error-handling-and-exceptions.md) →

[previous]: ./40-pairs-tuples-and-structured-bindings.md
