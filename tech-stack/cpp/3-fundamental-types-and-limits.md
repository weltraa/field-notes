<a id="readme-top"></a>

## Fundamental types and limits

Choose a type by asking what values make sense. A count needs
whole numbers, a measurement may need fractions and a yes-or-no
question needs only two answers.

### Integers and characters

These are the **minimum ranges** for the standard integer types.
The actual range can be wider on your machine.

| Type | Signed range, at least | Unsigned range, at least |
|---|---|---|
| `signed char`, `unsigned char` | −128 to 127 | 0 to 255 |
| `short` | −32,768 to 32,767 | 0 to 65,535 |
| `int` | −32,768 to 32,767 | 0 to 65,535 |
| `long` | −2,147,483,648 to 2,147,483,647 | 0 to 4,294,967,295 |
| `long long` | −9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 | 0 to 18,446,744,073,709,551,615 |

- `int` is a useful starting point for ordinary arithmetic. Unsigned
  arithmetic wraps modulo the number of representable values.
  Overflow in signed arithmetic has undefined behavior.
- `char` is a distinct type whose range matches either `signed char`
  or `unsigned char`. A character literal like `'A'` has type `char`.
- `char8_t`, `char16_t` and `char32_t` hold UTF code units.
  `wchar_t` depends on the implementation. A visible character
  can take more than one code unit.
- `bool` has two values, `true` and `false`. Use `nullptr` for a
  null pointer value. Its own type is `std::nullptr_t`.
- `void` marks the absence of a value. A function returning `void`
  can perform work without supplying a result.

The spelling of an integer literal helps select its type. For example,
`42` is an `int`, `42U` an `unsigned int`, and `42LL` a `long long`.
`0b101010`, `0x2A` and `42` all represent the same number.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing a width

| Need | Type | Header |
|---|---|---|
| Size of an object in bytes | `std::size_t` | `<cstddef>` |
| Difference between array pointers | `std::ptrdiff_t` | `<cstddef>` |
| Exactly 32 unsigned bits, if supported | `std::uint32_t` | `<cstdint>` |
| At least 32 signed bits | `std::int_least32_t` | `<cstdint>` |
| Raw storage viewed as bytes | `std::byte` | `<cstddef>` |

`sizeof(char)` is always `1`. `CHAR_BIT` from `<climits>` gives
the number of bits in one C++ byte. It is at least eight.

<details>
<summary><strong>Under the hood</strong> · Do smaller integers make arithmetic faster?</summary>

A million short readings can take less space than a million `int`
values. If so, more can fit in the same amount of cache. But a
`short` is promoted to `int` for ordinary addition. The storage
savings and the cost of the calculation are separate questions.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Floating point and numeric limits

| Type | Literal | When to use it |
|---|---|---|
| `float` | `1.5f` | Its precision is sufficient and smaller elements save space. |
| `double` | `1.5` | A starting point for general measurements. |
| `long double` | `1.5L` | We need more precision and our implementation provides it. |

Check the actual limits. Some implementations give `long double`
and `double` the same precision.

`limits.cpp`

```cpp
#include <limits>
#include <print>

int main()
{
    using Reading = std::numeric_limits<double>;

    std::println("{}", Reading::lowest() < 0);   // => true
    std::println("{}", Reading::min() > 0);      // => true
    std::println("{}", Reading::digits10 >= 10); // => true
}
```

| Member of `std::numeric_limits<T>` | Meaning |
|---|---|
| `lowest()` | Most negative finite value, or zero for an unsigned integer. |
| `max()` | Largest finite value. |
| `min()` | For integers, the minimum. For floating point, the smallest positive normal value. |
| `digits10` | Decimal digits we can preserve through conversion to `T` and back. |
| `epsilon()` | For floating point, the gap from `1` to the next larger value. |

Many decimal fractions have only approximate binary representations.
Choose an error tolerance in the units of the measurement. The
spacing between adjacent values changes with magnitude, so
`epsilon()` alone rarely describes the accuracy we need.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [2. Compilation and linking](./2-compilation-and-linking.md) · [Contents](./README.md#contents) · [4. Variables and initialization](./4-variables-and-initialization.md) →
