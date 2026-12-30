<a id='top'></a>

## Expected and error propagation

`std::expected<T, E>` <sup>C++23</sup> holds either a value of type `T`
or an error of type `E`. Each call returns its own result, so a later
call cannot overwrite an earlier error. Use `std::expected<void, E>`
when success has no associated value.

### Parsing and validating

`std::from_chars` <sup>C++17</sup> reports both where parsing stopped and
whether it succeeded. A valid prefix can leave unread characters. Check
both results in the parser, then validate the number separately.

```cpp
#include <charconv>
#include <expected>
#include <print>
#include <string_view>
#include <system_error>

enum class Error { invalid_text, out_of_range };
using Result = std::expected<int, Error>;

[[nodiscard]] Result parse(std::string_view text)
{
    if (text.empty()) {
        return std::unexpected{Error::invalid_text};
    }
    int value{};
    const auto end = text.data() + text.size();
    const auto [stop, ec] = std::from_chars(text.data(), end, value);
    if (stop != end || ec == std::errc::invalid_argument) {
        return std::unexpected{Error::invalid_text};
    }
    if (ec == std::errc::result_out_of_range) {
        return std::unexpected{Error::out_of_range};
    }
    return value;
}

[[nodiscard]] Result percentage(int n)
{
    if (n < 0 || n > 100) {
        return std::unexpected{Error::out_of_range};
    }
    return n;
}

int main()
{
    const auto ratio = parse("25").and_then(percentage)
                                  .transform([](int n) { return n / 100.0; });
    if (ratio) {
        std::println("{}", *ratio); // => 0.25
    }

    const auto bad = parse("2x").and_then(percentage);
    if (!bad) {
        std::println("{}", bad.error() == Error::invalid_text); // => true
    }
}
```

The decimal integer parser skips no whitespace and accepts no leading
`+`. Test the exact result of `parse(text).and_then(percentage)` at
both limits and on either side of them.

| Input | Result |
|---|---|
| `"0"`, `"100"` | The corresponding integer |
| `"-1"`, `"101"` | `Error::out_of_range` |
| `""`, `" 1"`, `"+1"`, `"2x"` | `Error::invalid_text` |

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Combining results

| Operation on `r` | Effect |
|---|---|
| `if (r)` | Test for success. |
| `*r`, `r->field` | Access a known value. |
| `r.error()` | Access a known error. |
| `r.value()` | Return the value or throw `std::bad_expected_access<E>`. |
| `r.and_then(f)` | On success, call `f` returning another `expected`. |
| `r.transform(f)` | On success, map the value to a new result value. |
| `r.transform_error(f)` | On failure, map the error to a new error. |
| `r.or_else(f)` | On failure, call `f` returning another `expected`. |

`and_then` keeps the error type and skips the next call on failure.
`or_else` keeps the value type and skips recovery on success. Both
avoid nesting one `expected` inside another.

The active alternative lives inside the result object. A large error
type can increase the size of every result, even on success.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [42. Error handling and exceptions](./42-error-handling-and-exceptions.md) ·
[Contents](./README.md#contents) ·
[44. Input, output and formatting](./44-input-output-and-formatting.md) →
