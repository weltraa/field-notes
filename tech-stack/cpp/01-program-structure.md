<a id='top'></a>

## Program structure

A hosted C++ program has a global function named `main`. The runtime
calls it after startup. Other functions can calculate results that
`main` uses or displays.

### A first program

Save this program as `pages.cpp`. It counts how many pages of ten
lines we need for a given number of lines.

```cpp
#include <print>

constexpr unsigned pages_for(unsigned lines) noexcept
{
    constexpr unsigned capacity = 10;
    const auto full = lines / capacity;
    return lines % capacity == 0 ? full : full + 1;
}

static_assert(pages_for(0) == 0);
static_assert(pages_for(10) == 1);
static_assert(pages_for(11) == 2);

int main()
{
    std::println("{} pages", pages_for(23)); // => 3 pages
}
```

These commands build and run the program using GCC and a shell.
The program uses standard C++23. Other compilers have their own
[build options](./02-compilation-and-linking.md).

```sh
g++ -std=c++23 -Wall -Wextra -pedantic-errors pages.cpp -o pages
./pages
```

- `#include <print>` makes `std::println` <sup>C++23</sup> available.
  The call replaces `{}` with the result and adds a newline.
- `unsigned` is short for `unsigned int`. The function takes a
  nonnegative count and returns a count of the same type.
- `constexpr` <sup>C++11</sup> lets the function participate in
  constant evaluation. `noexcept` <sup>C++11</sup> promises that no
  exception will escape the call.

Reaching the end of `main` returns zero, indicating success.
To accept command-line arguments, use `int main(int argc, char* argv[])`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Reading the syntax

- A **declaration** introduces a name or declares an existing one.
  `const auto full = lines / capacity;` also **defines** an object
  and initializes it. The compiler [deduces](./06-type-deduction.md)
  its type from the expression.
- An **expression** can compute a value or have a side effect.
  `lines % capacity` computes the number of lines left over.
- A **statement** performs a step. A `return` statement ends the
  function and can supply a result. Braces group statements in a block.
- `std::` qualifies a name with the standard library's
  [namespace](./12-namespaces.md).
- `//` starts a line comment. A `/* ... */` comment can span lines.
  In this guide, `// =>` shows expected output.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Keeping calculation separate from output

`pages_for` is a **pure function**. The same input gives the same
answer and the call has no observable side effects. Only `main`
prints. We can test the calculation without setting up a terminal.

`static_assert` <sup>C++11</sup> checks a condition during translation.
The single-argument form <sup>C++17</sup> needs no message. Here we
check empty input, a full page and the first line of a new page.
These checks add no runtime work. The compiler can also fold the call
inside `println` into a constant. Ordinary calls can take
[runtime input](./05-constants-and-compile-time-evaluation.md).

The shorter formula `(lines + 9) / 10` can wrap before division when
`lines` is near the largest `unsigned` value. Using the quotient and
remainder works across the full range.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

[Contents](./README.md#contents) ·
[02. Compilation and linking](./02-compilation-and-linking.md) →
