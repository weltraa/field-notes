<a id='top'></a>

## Control flow

A **branch** selects a path. A **loop** repeats work. Keep each
condition close to the operation it controls.

### Limiting a name to a branch

An `if` statement with an initializer <sup>C++17</sup> can give the
result of a search a name for just the condition and both branches.

```cpp
#include <algorithm>
#include <array>
#include <print>

int main()
{
    constexpr std::array nums{2, 3, 5, 7};

    if (const auto it = std::ranges::find(nums, 5); it != nums.end()) {
        std::println("{}", *it); // => 5
    } else {
        std::println("No match");
    }
}
```

The statement before the semicolon runs once.
[`std::ranges::find`](./38-algorithms.md) <sup>C++20</sup> stops at
the first match. Check the result against the end iterator before
dereferencing it. The name `it` goes out of scope after the `else`.

Use `if` and `else if` for ranges or combinations of conditions.
When choosing a single value, `const int step = forward ? 1 : -1;`
evaluates only the selected branch.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Choosing a `switch`

A `switch` selects among constant values of an integer or
[enumeration](./17-enumerations.md). It can also have an initializer
before the condition <sup>C++17</sup>.

| Construct | Effect |
|---|---|
| `switch (code)` | Evaluate `code` once and jump to the matching label. |
| `case 1:` | Label one constant value. Adjacent labels can share a body. |
| `break;` | Leave the innermost `switch` or loop. |
| `[[fallthrough]];` | Mark intentional continuation to the next label. |
| `default:` | Handle an unmatched value. |

Execution continues past subsequent labels unless control leaves
the body. Use `[[fallthrough]];` <sup>C++17</sup> to document that
intent. With no match and no `default`, execution skips the body.

A label creates no scope. Put a case's local declarations in braces
so another label cannot jump past their initialization.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Loop choices and early exits

| Need | Form |
|---|---|
| Read each element | `for (const auto& x : values)` |
| Modify each element | `for (auto& x : values)` |
| Keep a counter | `for (int i = 0; i < count; ++i)` |
| Check before each iteration | `while (condition)` |
| Run at least once | `do { work(); } while (condition);` |

A range-based `for` <sup>C++11</sup> visits elements in sequence.
Copying a cheap value such as an `int` is often convenient.

```cpp
#include <array>
#include <print>
#include <span>

bool has_negative(std::span<const int> values)
{
    for (int value : values) {
        if (value < 0) {
            return true;
        }
    }
    return false;
}

int main()
{
    constexpr std::array nums{1, -2, 3};
    std::println("{}", has_negative(nums)); // => true
}
```

- `continue` skips the rest of the iteration. A counting `for` still
  performs its update before the next test.
- `break` exits the innermost loop or `switch`.
- `return` exits the function as soon as the result is known. Leaving
  a scope normally destroys automatic objects in reverse construction
  order. A [resource owner](./27-memory-management-and-raii.md) can
  therefore clean up even on an early return.

For a simple predicate, `std::ranges::any_of` <sup>C++20</sup> from
`<algorithm>` expresses the same search and can also stop early.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Compile-time branches

`if constexpr` <sup>C++17</sup> selects a branch from a constant
condition. In a template, a check such as
`if constexpr (std::is_integral_v<T>)` can restrict an expression
using `%` to integer types. Include `<type_traits>` for that test.

Both branches must parse. Once the condition is resolved for a
specialization, the discarded branch is not instantiated. Outside
templates, both branches still have to be well-formed.

To test whether a call is being evaluated as a constant, use
[`if consteval`](./05-constants-and-compile-time-evaluation.md).

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [08. Type conversions and casting](./08-type-conversions-and-casting.md) ·
[Contents](./README.md#contents) ·
[10. Functions and overloading](./10-functions-and-overloading.md) →
