<a id='top'></a>

## Input, output and formatting

A stream <sup>C++98</sup> represents a sequence of characters. Separating
input, calculation and output lets a function work with a file, a terminal
or an in-memory string.

### Formatting output

`std::format` <sup>C++20</sup> builds a string. `std::print` and
`std::println` <sup>C++23</sup> write directly to a destination. The latter
adds a newline.

| Destination | Expression |
|---|---|
| Standard output | `std::println("{}", n)` |
| Standard error | `std::println(stderr, "{}", n)` |
| String | `std::format("{}", n)` |
| End of a string | `std::format_to(std::back_inserter(s), "{}", n)` |
| Output stream | `out << n << '\n'` or `std::println(out, "{}", n)` |

Use `<print>` for standard output and C file overloads, `<cstdio>` for
`stderr` and `<ostream>` for stream overloads. Include `<format>` for
string formatting and `<iterator>` for `std::back_inserter`.

```cpp
#include <format>
#include <print>

int main()
{
    const auto label = std::format("{:<6} {:04}", "ID", 7);
    std::println("{}", label);             // => ID     0007
    std::println("{:.2f} {:#x}", 2.5, 31); // => 2.50 0x1f
}
```

| Field | Meaning |
|---|---|
| `{}` | Default presentation of the next argument |
| `{:<6}` | Left alignment, minimum width six |
| `{:04}` | Zero padding, minimum width four |
| `{:.2f}` | Fixed point with two fractional digits |
| `{:#x}` | Hexadecimal with the `0x` prefix |
| `{{`, `}}` | Literal braces |

The compiler checks literal format strings against the argument types.
Pass user text as data with `std::println("{}", text)` so any braces in
it stay literal.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Reading words and lines

`>>` extracts a formatted value. `std::getline` reads up to a delimiter
and consumes it. By default, the delimiter is a newline.

```cpp
#include <istream>
#include <print>
#include <sstream>
#include <string>

int main()
{
    std::istringstream input{"7 dark blue\n"};
    int id{};
    std::string label;

    if (input >> id && std::getline(input >> std::ws, label)) {
        std::println("{}: {}", id, label); // => 7: dark blue
    }
}
```

Use `std::cin` and `std::cout` from `<iostream>` for standard input
and output. `std::ws` consumes all leading whitespace, including newlines.
If blank lines matter, read whole lines and
[parse](./43-expected-and-error-propagation.md) each one separately.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Stream state and buffering

| Test | Meaning |
|---|---|
| `if (in >> n)` | Extraction succeeded. |
| `in.eof()` | A read reached the end. The last value may be valid. |
| `in.fail()` | Either `failbit` or `badbit` is set. |
| `in.bad()` | The stream encountered a serious I/O error. |

Test the read itself in a loop. To recover from a format error, reset
the flags with `clear()` and consume the offending input before retrying.

`std::endl` writes a newline and flushes the stream. Use `'\n'` for
ordinary lines and flush when the receiver needs the data immediately.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [43. Expected and error propagation](./43-expected-and-error-propagation.md) ·
[Contents](./README.md#contents) ·
[45. Files and filesystem](./45-files-and-filesystem.md) →
