<a id="readme-top"></a>

## Type conversions and casting

A **conversion** produces a value of a different type. Some happen
implicitly as part of an expression. A **cast** requests one
explicitly. The moment we change the type matters.

### Choosing where to convert

Suppose five liters fill two containers. We want to calculate the
amount per container, including the fraction.

`liters.cpp`

```cpp
#include <print>

int main()
{
    const int liters{5};
    const int containers{2};

    const double whole = liters / containers;
    const auto late = static_cast<double>(liters / containers);
    const auto share = static_cast<double>(liters) / containers;

    std::println("{:.1f} {:.1f} {:.1f}", whole, late, share); // => 2.0 2.0 2.5
}
```

1. The first division uses two integers. The result `2` is then
   converted to `double`.
2. Casting the result still gives `2.0`. The fraction was lost
   during division.
3. Converting one operand first makes the division use floating
   point. We get `2.5`.

Likewise, casting a product after an overflowing integer multiplication
comes too late. Choose a suitable type for the calculation and check
the range before performing it.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Promotions and mixed signs

A small integer such as `short` usually takes part in arithmetic
as an `int`. For two integer operands of different signedness, the
common type depends on their ranks and ranges.

| Comparison | Result | Why? |
|---|---|---|
| `-1 < 1U` | `false` | The `int` converts to `unsigned int` and becomes its maximum value. |
| `std::cmp_less(-1, 1U)` | `true` | Compares the mathematical integer values. |
| `std::in_range<unsigned>(-1)` | `false` | A negative value doesn't fit in an unsigned type. |

The comparison helpers live in `<utility>`. For a signed position
and a container size, check for a negative position as well as the
upper bound. A negative index can still be less than the size.

<details>
<summary><strong>Under the hood</strong> · Does an explicit cast check the range?</summary>

A numeric `static_cast` performs the conversion. For example, an
integer converted to an unsigned type wraps modulo one more than
the largest value. A floating-point value converted to an integer
other than `bool` discards the fraction. If the truncated value
doesn't fit, the behavior is undefined. Check the input before the
conversion. A conversion to `bool` tests for a nonzero value, so
`static_cast<bool>(0.5)` is `true`.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Checking a narrower type

We need a nonnegative ticket number that fits in an `unsigned short`.
Returning an [optional](./36-optional-variant-and-any.md) keeps a
valid zero distinct from an invalid number.

`ticket_number.cpp`

```cpp
#include <optional>
#include <print>
#include <utility>

[[nodiscard]] constexpr std::optional<unsigned short> ticket_number(int value)
{
    if (!std::in_range<unsigned short>(value)) {
        return std::nullopt;
    }
    return static_cast<unsigned short>(value);
}

int main()
{
    std::println("{}", ticket_number(0).has_value());  // => true
    std::println("{}", ticket_number(-1).has_value()); // => false
}
```

This places the check at the point where an outside value enters
our code. Later calculations can use the narrower type directly.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing a named cast

| Cast | Use and limits |
|---|---|
| `static_cast<T>(x)` | Request a known conversion such as `int` to `double`. |
| `dynamic_cast<T*>(p)` | Check a downcast through a polymorphic base. Failure gives `nullptr`. A failed reference cast throws `std::bad_cast`. |
| `const_cast<T>(x)` | Change qualifiers. Writing through the result when the object was defined as `const` has undefined behavior. |
| `reinterpret_cast<T>(x)` | Low-level conversions such as certain pointer conversions. Access still has to respect type, alignment and lifetime rules. |

A C-style cast like `(int)x` can hide several kinds of conversion.
Prefer a named operation. If a function only reads data, let its
parameter accept `const` input so its callers can keep that guarantee.

For a representation copy between equally sized, trivially copyable
types, consider `std::bit_cast` from `<bit>`. The resulting bits
must still represent a valid value of the target type.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [7. Operators and expressions](./7-operators-and-expressions.md) · [Contents](./README.md#contents) · [9. Control flow](./9-control-flow.md) →
