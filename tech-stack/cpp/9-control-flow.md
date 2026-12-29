<a id="readme-top"></a>

## Control flow

A **branch** chooses what to do next. A **loop** repeats work.
When a function has a few exceptional cases, handling them early
can make the usual path easier to follow.

### Limiting a name to a branch

Suppose a customer asks whether we serve a certain drink. We need
the result of a lookup only long enough to answer that question.

`drink_lookup.cpp`

```cpp
#include <algorithm>
#include <array>
#include <print>
#include <string_view>

int main()
{
    constexpr std::array<std::string_view, 3> menu{"tea", "coffee", "milk"};

    if (const auto item = std::ranges::find(menu, "tea"); item != menu.end()) {
        std::println("Serving {}", *item); // => Serving tea
    } else {
        std::println("Unavailable");
    }
}
```

The statement before the semicolon runs once. The name `item`
is available in the condition and both branches, then goes out of
scope. Here the [search](./33-algorithms.md) stops at the first
match. Check the end iterator before reading the result.

For a simple decision that selects a value, consider
`const int price = member ? 200 : 250;`. Only the selected
expression runs.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing a `switch`

Use `switch` when a single integer or [enumeration](./16-enumerations-and-type-aliases.md)
selects among distinct cases. For ranges and combinations of
conditions, `if` and `else if` usually read more directly.

| Construct | Effect |
|---|---|
| `switch (code)` | Evaluate `code` once and jump to the matching label. |
| `case 1:` | Label a constant value. Consecutive labels can share a body. |
| `break;` | Leave the innermost `switch` or loop. |
| `[[fallthrough]];` | Mark an intentional continuation to the next case. |
| `default:` | Handle an unmatched value. Without it, an unmatched value skips the body. |

A case label doesn't create a scope. Use braces around a case body
that declares local variables, so another label can't jump past
their initialization.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Loop choices and early exits

| Need | Form |
|---|---|
| Visit every element | `for (const auto& item : items)` |
| Modify the original elements | `for (auto& item : items)` |
| Keep a counter | `for (int i = 0; i < count; ++i)` |
| Check before the first iteration | `while (condition)` |
| Run at least once | `do { work(); } while (condition);` |

- `continue` skips the rest of the iteration. In a counting `for`
  it still runs the update before the next test.
- `break` exits just the nearest loop or `switch`.
- `return` exits the function. A guard such as
  `if (items.empty()) return 0;` works when zero is the right
  answer for empty input.

If we mean “does any entry match?”, `std::ranges::any_of` expresses
the question and can stop at the first match. For a range of cheap
values, a copy such as `for (int price : prices)` is also reasonable.

<details>
<summary><strong>Under the hood</strong> · Can an early return skip cleanup?</summary>

Leaving a scope normally destroys its automatic objects in reverse
construction order. A [resource owner](./23-memory-management-and-raii.md)
such as a file stream closes the file even if we return early.
That lets us put the failure next to the check that detects it.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Compile-time branches

A normal `if` chooses a path when the program runs. Inside a
template, `if constexpr` lets us choose code for a particular type.

For example, with a template parameter `T`, the condition
`if constexpr (std::is_integral_v<T>)` can select a calculation
using `%` just for integers. The discarded branch isn't instantiated
for the other types. Both branches must still parse.

To ask whether the current call is being evaluated as a constant,
see [`if consteval`](./5-constants-and-compile-time-evaluation.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [8. Type conversions and casting](./8-type-conversions-and-casting.md) · [Contents](./README.md#contents) · [10. Functions and overloading](./10-functions-and-overloading.md) →
