<a id="readme-top"></a>

## Error handling, exceptions and expected

An order form accepts quantities from 1 to 100. If someone enters
`"2x"`, we can ask them to fix the field. If opening the order
database fails, the form may have to leave the whole operation.
Choose an interface that tells callers how to respond.

### Choosing how to report a problem

| Situation | Useful interface |
|---|---|
| A search may find nothing | [`std::optional<T>`](./36-optional-variant-and-any.md) when absence is enough |
| A caller needs a reason for failure | `std::expected<T, E>` with a value or a typed error |
| An operation cannot meet its contract and the handler is further up the call chain | Throw an exception |
| A programming assumption failed | Fix the invariant. An `assert` can expose it during testing. |

Keep error information with the operation that produced it. A
caller can inspect an `expected` result after another call without
having to preserve a global error code.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Parsing and validating

`std::from_chars` reads a number from a range of characters. It
reports both an error code and where it stopped. We want a whole
decimal integer, so we reject any leftover text.

`order_quantity.cpp`

```cpp
#include <charconv>
#include <expected>
#include <print>
#include <string_view>
#include <system_error>

enum class Problem { invalid_text, out_of_range };
using Quantity = std::expected<int, Problem>;

[[nodiscard]] Quantity parse_number(std::string_view text)
{
    if (text.empty()) {
        return std::unexpected{Problem::invalid_text};
    }

    int value{};
    const auto end = text.data() + text.size();
    const auto [stop, error] = std::from_chars(text.data(), end, value);
    if (stop != end || error == std::errc::invalid_argument) {
        return std::unexpected{Problem::invalid_text};
    }
    if (error == std::errc::result_out_of_range) {
        return std::unexpected{Problem::out_of_range};
    }
    return value;
}

[[nodiscard]] Quantity check_quantity(int value)
{
    if (value < 1 || value > 100) {
        return std::unexpected{Problem::out_of_range};
    }
    return value;
}

int main()
{
    const auto order = parse_number("3").and_then(check_quantity);
    const auto cents = order.transform([](int n) { return 250 * n; });
    if (cents) {
        std::println("{}", *cents); // => 750
    }

    const auto bad = parse_number("2x").and_then(check_quantity);
    if (!bad) {
        std::println("{}", bad.error() == Problem::invalid_text); // => true
    }
}
```

The parser accepts neither leading whitespace nor a leading `+`.
Test the combined operation at both ends of its promised range.

| Input to `parse_number(text).and_then(check_quantity)` | Expected result |
|---|---|
| `"1"`, `"100"` | Success at both limits |
| `"0"`, `"101"` | `Problem::out_of_range` |
| `""`, `" 1"`, `"+1"`, `"2x"` | `Problem::invalid_text` |

Checking the exact error catches changes that a simple success or
failure check would miss.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Combining results

| Operation | What happens? |
|---|---|
| `if (result)` | Check whether the value is present. |
| `*result` or `result->field` | Access a known success. Check first. |
| `result.error()` | Read the error after checking for failure. |
| `result.value()` | Get the value or throw `std::bad_expected_access<E>`. |
| `result.and_then(f)` | Run a step that returns another `expected` with the same error type. |
| `result.transform(f)` | Turn a successful value into a new value. |
| `result.transform_error(f)` | Translate an error, for instance into a message. |
| `result.or_else(f)` | Try a recovery step on failure. |

<details>
<summary><strong>Under the hood</strong> · Who skips the second check?</summary>

`and_then` inspects which alternative is active. For `"2x"` it
propagates the error without calling `check_quantity`. On success
it passes the integer to that function. We avoid a nested
`expected<expected<...>>`.

An `expected` stores the active alternative inside the object.
There is no separate allocation for that storage. A large error
type can still increase the size of every result, including the
successful ones.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Exceptions and cleanup

Throw by value and catch by `const` reference, for example
`catch (const std::exception& error)`. Catch an exception where
we can recover or explain what failed. Inside a handler, `throw;`
propagates the original exception.

As control travels to a handler, destructors release the resources
owned by objects in the scopes we leave. This is why
[RAII](./23-memory-management-and-raii.md) also works on failure.

**What remains if an update throws?** Check the operation's
exception guarantee.

| Guarantee | What a caller can rely on |
|---|---|
| Basic | The object stays valid and resources don't leak. Values may have changed. |
| Strong | If an exception escapes, the operation has no observable effect. |
| No-throw | No exception escapes. The operation can still report failure by other means. |

To give an order update the strong guarantee, build a replacement
in memory first, then commit it with a nonthrowing swap. Releasing
resources alone can't undo an earlier change to the original order.

If an exception escapes a `noexcept` function, the program calls
`std::terminate`. Use that promise when the function can keep it.
A `noexcept` move constructor can also help a
[vector](./29-sequence-containers.md) move elements during growth.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [36. Optional, variant and any](./36-optional-variant-and-any.md) · [Contents](./README.md#contents) · [38. Input, output and formatting](./38-input-output-and-formatting.md) →
