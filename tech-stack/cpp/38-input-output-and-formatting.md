<a id="readme-top"></a>

## Input, output and formatting

Reading a value, deciding what it means and displaying it are
separate jobs. Keeping them separate lets us reuse the same
calculation in a terminal, a file or a test.

### Choosing an output function

| If we want to… | Use |
|---|---|
| Print a message to standard output | `std::print("Total: {}", total)` |
| Finish the line too | `std::println("Total: {}", total)` |
| Send a diagnostic to standard error | `std::println(stderr, "Bad order: {}", id)` with `<cstdio>` |
| Return formatted text as a `std::string` | `std::format("Total: {}", total)` from `<format>` |
| Append to an existing string | `std::format_to(std::back_inserter(text), "{}", total)` |
| Work with a stream supplied by the caller | `out << total << '\n'` or `std::println(out, "{}", total)` |

Include `<print>` for the standard output and C file overloads.
The C++ stream overloads live in `<ostream>`. Use `<iterator>`
for `std::back_inserter`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading a format string

A shop stores prices in whole cents. We can print the dollars and
the last two digits separately, keeping the calculation integral.

`price_tag.cpp`

```cpp
#include <print>
#include <string_view>

int main()
{
    constexpr unsigned cents = 305;
    constexpr std::string_view item = "Tea";

    std::println("{:<6} USD {}.{:02}", item, cents / 100, cents % 100);
    // => Tea    USD 3.05
    std::println("Item #{:04}", 7); // => Item #0007
}
```

| Field | Meaning |
|---|---|
| `{}` | Format the next argument with its default presentation. |
| `{:<6}` | Left-align in a field at least six characters wide. |
| `{:02}` | Pad a number with leading zeros to a minimum width of two. |
| `{:.2f}` | Show a floating-point value with two digits after the decimal point. |
| `{:#x}` | Print an integer in hexadecimal with its base prefix. |
| `{{` and `}}` | Print literal braces. |

<details>
<summary><strong>Under the hood</strong> · What gets checked before the program runs?</summary>

With a literal format string, the compiler can check the fields
against the argument types. For instance, `{:d}` asks for an integer
and can't format a string. The actual characters can still depend
on runtime data. Pass user text as an argument, as in
`std::println("{}", message)`, so braces in the text stay literal.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading words and lines

The extraction operator `>>` reads a formatted value.
`std::getline` reads up to a delimiter and consumes it. An
`std::istringstream` lets us try both with fixed input.

`order_line.cpp`

```cpp
#include <print>
#include <sstream>
#include <string>

int main()
{
    std::istringstream input{"3 green tea\n"};
    int count{};
    std::string item;

    if (input >> count && std::getline(input >> std::ws, item)) {
        std::println("{} x {}", count, item); // => 3 x green tea
    }
}
```

Replace `input` with `std::cin` from `<iostream>` to read from
standard input. `std::ws` discards **all** leading whitespace,
including newlines. If blank lines matter, read each whole line
first and [parse](./37-error-handling-exceptions-and-expected.md)
its contents separately.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Stream state and cost

| Check | What it tells us |
|---|---|
| `if (input >> value)` | The extraction succeeded. Use the value inside this branch. |
| `input.eof()` | A read encountered the end of the input. The last value may still be valid. |
| `input.fail()` | The stream has its failure or bad state flag set. |
| `input.bad()` | The stream encountered a serious underlying error. |

Test the operation itself in a loop. After a recoverable formatting
error, `clear()` resets the state flags. We still need to consume
the offending input before trying again.

`std::endl` adds a newline **and flushes the stream**. A plain
`'\n'` lets output stay buffered. Flush when the receiver needs
the data now, as with an interactive prompt. For many records,
write directly to the destination when no caller needs a separate
formatted string.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [37. Error handling, exceptions and expected](./37-error-handling-exceptions-and-expected.md) · [Contents](./README.md#contents) · [39. Files and filesystem](./39-files-and-filesystem.md) →
