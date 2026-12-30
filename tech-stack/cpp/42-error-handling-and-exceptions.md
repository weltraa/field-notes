<a id='top'></a>

## Error handling and exceptions

Choose how to report a failure by asking what the caller can do about it.

| Situation | Interface |
|---|---|
| A lookup may find nothing | `std::optional<T>` <sup>C++17</sup> |
| The caller needs a reason | `std::expected<T, E>` <sup>C++23</sup> |
| A higher layer can handle the failure | An exception <sup>C++98</sup> |
| The program violates an invariant | Fix the bug. Use `assert` to expose it. |

An assertion can disappear when `NDEBUG` is defined. Keep input validation
and operations with side effects outside assertions.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Exceptions and cleanup

Throw by value and catch by `const` reference. As control passes to a
matching handler, stack unwinding destroys the fully constructed local
objects in the scopes it leaves. Owners release their resources through
[RAII](./27-memory-management-and-raii.md).

```cpp
#include <print>
#include <stdexcept>
#include <string>

void rename(std::string& name, std::string replacement)
{
    if (replacement.empty()) {
        throw std::invalid_argument{"empty name"};
    }
    name.swap(replacement);
}

int main()
{
    std::string name{"alpha"};
    try {
        rename(name, "");
    } catch (const std::invalid_argument& error) {
        std::println("{}: {}", error.what(), name); // => empty name: alpha
    }
}
```

Handle an exception where you can recover or explain the failure. Put
specific handlers before a general `catch (const std::exception& error)`
from `<exception>`. Inside a handler, `throw;` rethrows the original
exception, preserving its dynamic type.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Exception guarantees

| Guarantee | What the caller can rely on |
|---|---|
| Basic | Objects stay valid and resources do not leak. Values may change. |
| Strong | Failure leaves the observable state unchanged. |
| No-throw | No exception escapes. Other forms of failure remain possible. |

For a strong guarantee, prepare and validate a replacement before changing
the original. Commit with an operation that cannot throw, such as the
string swap above. Cleanup alone cannot undo an earlier assignment.

If an exception escapes a `noexcept` <sup>C++11</sup> function, the program
calls `std::terminate`. A nonthrowing move constructor can let a
[vector](./33-sequence-containers.md) move its elements during reallocation
while preserving the strong guarantee.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [41. Optional, variant and any](./41-optional-variant-and-any.md) ·
[Contents](./README.md#contents) ·
[43. Expected and error propagation](./43-expected-and-error-propagation.md) →
