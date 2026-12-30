<a id='top'></a>

## Type conversions and casting

A *conversion* produces a value of another type. An implicit
conversion follows from the surrounding expression. A *cast* requests
a conversion explicitly.

### Choosing where to convert

A conversion changes the operations that follow it. To preserve a
fractional quotient, convert an operand before the division.

```cpp
#include <print>

int main()
{
    const int a{5};
    const int b{2};
    const double whole = a / b;
    const auto late = static_cast<double>(a / b);
    const auto ratio = static_cast<double>(a) / b;

    std::println("{:.1f}", whole); // => 2.0
    std::println("{:.1f}", late);  // => 2.0
    std::println("{:.1f}", ratio); // => 2.5
}
```

Both `whole` and `late` start with integer division, which discards
the fraction. In `ratio`, the left operand is already a `double`,
so the right operand converts to `double` before division.

The same timing matters for overflow. Choose a suitable type for the
calculation and check the range before multiplying. Casting an
overflowing product afterward comes too late.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Promotions and mixed signs

The **usual arithmetic conversions** find a common type for many
binary operations. Integer promotions first convert types such as
`short` to `int`. For a small unsigned type, promotion chooses `int`
if it covers the full range and `unsigned int` otherwise.

After promotion, mixed signed and unsigned integers follow these
rules, in order.

1. If the unsigned type has equal or higher rank, use it.
2. If the signed type can represent every value of the unsigned type,
   use the signed type.
3. Otherwise use the unsigned counterpart of the signed type.

| Expression | Result | Reason |
|---|---|---|
| `-1 < 1U` | `false` | The `int` converts to the largest `unsigned int`. |
| `std::cmp_less(-1, 1U)` | `true` | Compare mathematical values. |
| `std::in_range<unsigned>(-1)` | `false` | Negative input is out of range. |

The integer comparison helpers <sup>C++20</sup> live in `<utility>`.
For a signed position and an unsigned size, check both bounds, as
in `index >= 0 && std::cmp_less(index, size)`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Checking a narrower type

A numeric `static_cast` performs the requested conversion without
checking that the value fits. Validate external input first.
An [optional](./41-optional-variant-and-any.md) result
<sup>C++17</sup> keeps a valid zero distinct from failure.

```cpp
#include <optional>
#include <print>
#include <utility>

[[nodiscard]] constexpr std::optional<unsigned short> narrow(int value)
{
    if (!std::in_range<unsigned short>(value)) {
        return std::nullopt;
    }
    return static_cast<unsigned short>(value);
}

int main()
{
    std::println("{}", narrow(0).has_value());  // => true
    std::println("{}", narrow(-1).has_value()); // => false
}
```

- Converting an integer to an unsigned type reduces it modulo one
  more than the maximum value of the destination type.
- Converting a floating-point value to an integer other than `bool`
  truncates toward zero. If the truncated value falls outside the
  destination range, the behavior is undefined.
- A numeric conversion to `bool` tests for a nonzero value.
  `static_cast<bool>(0.5)` is `true`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Choosing a named cast

A named cast <sup>C++98</sup> makes the requested conversion visible.
A C-style cast such as `(int)x` can hide several different operations.

| Cast | Typical purpose |
|---|---|
| `static_cast<T>(x)` | Request a known conversion, such as `int` to `double`. |
| `dynamic_cast<T*>(p)` | Check a downcast through a polymorphic base. |
| `const_cast<T>(x)` | Change `const` or `volatile` qualification. |
| `reinterpret_cast<T>(x)` | Perform certain low-level conversions. |

- A failed checked `dynamic_cast` to a pointer yields `nullptr`.
  A failed reference cast throws `std::bad_cast`.
- Modifying an object originally defined as `const` through a cast
  has undefined behavior. For read-only input, accept `const T&` or
  `const T*` so callers can preserve the guarantee.
- Reinterpreting a pointer still requires valid type, alignment
  and [lifetime](./26-object-lifetime.md) for any access.

To copy a representation between equally sized, trivially copyable
types, consider `std::bit_cast` <sup>C++20</sup> from `<bit>`.
The resulting bits must still represent a valid destination value.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [07. Expressions and operators](./07-expressions-and-operators.md) ·
[Contents](./README.md#contents) ·
[09. Control flow](./09-control-flow.md) →
