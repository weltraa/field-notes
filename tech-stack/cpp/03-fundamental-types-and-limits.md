<a id='top'></a>

## Fundamental types and limits

A type determines which values an object can hold and which operations
we can perform on it. Start with the required range and precision.
Check the implementation when a particular representation matters.

### Integers and characters

The standard integer types have minimum widths. Each row shows the
ranges guaranteed by those widths in C++23. An implementation may
provide more bits.

| Signed type | Minimum bits | Signed range | Unsigned range |
|---|---|---|---|
| `signed char` | 8 | −128 to 127 | 0 to 255 |
| `short` | 16 | −32,768 to 32,767 | 0 to 65,535 |
| `int` | 16 | −32,768 to 32,767 | 0 to 65,535 |
| `long` | 32 | −2³¹ to 2³¹ − 1 | 0 to 2³² − 1 |
| `long long` <sup>C++11</sup> | 64 | −2⁶³ to 2⁶³ − 1 | 0 to 2⁶⁴ − 1 |

Use `int` for ordinary arithmetic when its range suffices. Unsigned
arithmetic wraps modulo 2<sup>N</sup> for a result type with N value bits.
[Signed overflow](./53-undefined-behavior-and-portability.md) has
undefined behavior even with two's complement <sup>C++20</sup>.

- Plain `char` is a distinct type whose range matches either
  `signed char` or `unsigned char`. The literal `'A'` has type `char`.
- `char16_t` and `char32_t` <sup>C++11</sup> and `char8_t`
  <sup>C++20</sup> hold UTF code units. A visible character may
  require several units. The width of `wchar_t` is implementation-defined.
- `bool` <sup>C++98</sup> has two values, `true` and `false`.
- `nullptr` <sup>C++11</sup> is a null pointer constant. Its type
  is `std::nullptr_t` from `<cstddef>`.
- `void` indicates the absence of a value. A function returning
  `void` can perform work without returning a result object.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Numeric literals

An integer literal's base, value and suffix determine its type.
The following literals all represent forty-two.

| Spelling | Type |
|---|---|
| `42`, `052`, `0x2A` | `int` in decimal, octal and hexadecimal |
| `0b101010` <sup>C++14</sup> | `int` in binary |
| `42U` | `unsigned int` |
| `42L`, `42LL` | `long`, `long long` |
| `42UZ` <sup>C++23</sup> | `std::size_t` |

Use a digit separator <sup>C++14</sup> for readability, as in
`1'000'000`. A leading zero selects octal, so `010` means eight.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Choosing a width

| Need | Type | Header |
|---|---|---|
| Object size in bytes | `std::size_t` | `<cstddef>` |
| Difference of array pointers | `std::ptrdiff_t` | `<cstddef>` |
| Exactly 32 unsigned bits, if available | `std::uint32_t` | `<cstdint>` |
| At least 32 signed bits | `std::int_least32_t` | `<cstdint>` |
| Raw storage as bytes | `std::byte` | `<cstddef>` |

`sizeof(char)` is always `1`. `CHAR_BIT` from `<climits>` gives the
number of bits in one C++ byte, at least eight. `<cstdint>`
<sup>C++11</sup> provides width-specific integers. `std::byte`
<sup>C++17</sup> supports bit operations without integer arithmetic.

Smaller elements can let more data fit in cache. Arithmetic on
`short` still promotes it to `int` for ordinary addition. Measure
the memory savings and the calculation cost separately.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Floating point and numeric limits

| Type | Literal | Typical choice |
|---|---|---|
| `float` | `1.5f` | Smaller elements when the precision suffices |
| `double` | `1.5` | General calculations |
| `long double` | `1.5L` | Extra precision when available |

`std::numeric_limits<T>` <sup>C++98</sup> describes the actual type.
Some implementations give `long double` and `double` the same precision.

```cpp
#include <limits>
#include <print>

int main()
{
    using Limits = std::numeric_limits<double>;
    std::println("{}", Limits::lowest() < 0);   // => true
    std::println("{}", Limits::min() > 0);      // => true
    std::println("{}", Limits::digits10 >= 10); // => true
}
```

| Member | Meaning |
|---|---|
| `lowest()` <sup>C++11</sup> | Lowest finite value |
| `max()` | Highest finite value |
| `min()` | Integer minimum or smallest positive normal floating value |
| `digits10` | Decimal digits preserved on conversion to `T` and back |
| `epsilon()` | Gap from 1 to the next larger floating-point value |

Binary floating point approximates many decimal fractions. Adjacent
values have different spacing at different magnitudes. Choose an
error tolerance in the units and scale of the measurement.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [02. Compilation and linking](./02-compilation-and-linking.md) ·
[Contents](./README.md#contents) ·
[04. Variables and initialization](./04-variables-and-initialization.md) →
