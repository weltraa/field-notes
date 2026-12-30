<a id='top'></a>

## Encapsulation and access control

**Encapsulation** keeps a type's representation behind its public
operations. An **invariant** is a condition that must hold after
construction and after each public operation.

### Protecting a rule

A reservation must never exceed the available capacity. Keep the check
and update together so each caller can rely on the same rule.

```cpp
#include <print>

class Capacity {
public:
    explicit Capacity(unsigned limit) : limit_{limit} {}

    unsigned remaining() const
    {
        return limit_ - used_;
    }

    [[nodiscard]] bool reserve(unsigned count)
    {
        if (count == 0 || count > remaining()) {
            return false;
        }
        used_ += count;
        return true;
    }

private:
    unsigned limit_;
    unsigned used_{};
};

int main()
{
    Capacity space{10};
    std::println("{}", space.reserve(7));  // => true
    std::println("{}", space.reserve(5));  // => false
    std::println("{}", space.remaining()); // => 3
}
```

The invariant `used_ <= limit_` makes the subtraction safe. Testing
`used_ + count > limit_` could wrap the unsigned sum before the check.
Once `count` fits in the remaining capacity, the addition also fits.

`remaining() const` returns a snapshot. `reserve` changes the object
only on success. `[[nodiscard]]` <sup>C++17</sup> encourages a warning
when the caller ignores the result. An unrestricted setter or writable
reference to `used_` would let callers bypass the check.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Testing the public contract

Run these calls in order on one `Capacity{10}`. A rejected request must
leave the available capacity unchanged.

| Call | Result | `remaining()` afterwards |
|---|---|---|
| `reserve(7)` | `true` | 3 |
| `reserve(5)` | `false` | 3 |
| `reserve(0)` | `false` | 3 |
| `reserve(3)` | `true` | 0 |
| `reserve(1)` | `false` | 0 |

The exact-fit request checks that failed calls preserved the available
space. These tests still work if the internal representation changes.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Choosing who has access

Access specifiers <sup>C++98</sup> control who can name a member directly.

| Specifier | Access |
|---|---|
| `public` | Anyone with access to the type or object. |
| `private` | Members and friends of the declaring class. |
| `protected` | Also derived classes and their friends, with restrictions. |

For protected nonstatic data, a derived class can access the member
through an object of that derived type or a further derived type. An
arbitrary base object does not qualify.

`friend` grants a specific function or class access to private and
protected members. A [binary operator](./23-operator-overloading.md)
may need that access. A helper checking `space.remaining() == 0` can
use the public interface.

Access control is checked at compile time. Concurrent changes to a
shared object still require [synchronization][sync].

[sync]: ./50-concurrency-and-multithreading.md

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [20. Constructors and destructors](./20-constructors-and-destructors.md) ·
[Contents](./README.md#contents) ·
[22. Inheritance and polymorphism](./22-inheritance-and-polymorphism.md) →
