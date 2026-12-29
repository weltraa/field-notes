<a id="readme-top"></a>

## Program structure

A shop ships cups in boxes of six. How many boxes will hold thirteen
cups? We'll write one function to answer that question and another
to show the result.

### A first program

Save the following file as `packing.cpp`. We'll use a hosted C++23
implementation with the standard library.

`packing.cpp`

```cpp
#include <print>

constexpr unsigned boxes_for(unsigned cups) noexcept
{
    constexpr unsigned capacity = 6;
    const auto full = cups / capacity;
    return cups % capacity == 0 ? full : full + 1;
}

static_assert(boxes_for(0) == 0);
static_assert(boxes_for(6) == 1);
static_assert(boxes_for(7) == 2);

int main()
{
    std::println("{} boxes", boxes_for(13)); // => 3 boxes
}
```

With GCC and a shell, compile the file and run the executable.

```sh
g++ -std=c++23 -Wall -Wextra -pedantic-errors packing.cpp -o packing
./packing
```

| Part | What happens? |
|---|---|
| `#include <print>` | Makes the declaration of `std::println` available. |
| `unsigned boxes_for(unsigned cups)` | A function takes a nonnegative count and returns another count. |
| `constexpr` | Allows this function to run during constant evaluation. |
| `noexcept` | Promises that an exception won't leave this function. |
| `int main()` | Execution of our program begins here after startup. |
| `std::println` | Replaces `{}` with the result and ends the line. |

Reaching the end of `main` returns zero, indicating success. For a
program that reads arguments, use `int main(int argc, char* argv[])`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading the syntax

- A **declaration** introduces a name and tells us what it denotes.
  `const auto full = cups / capacity;` also defines and initializes
  the local object. Its type follows from the expression.
- An **expression** computes a value or has an effect. `cups % capacity`
  gives the number of cups left over after filling complete boxes.
- A **statement** performs a step. `return` ends the function and
  supplies its answer. Braces group statements into a block.
- `std::` names the [namespace](./12-namespaces.md) where we look
  for a library facility. This keeps its origin visible at the call.
- `//` starts a line comment. `/* ... */` can span lines. In the
  examples, `// =>` shows expected output.

**Why declare `full` inside the function?** Only this calculation
uses it. Giving the value a name also lets us read the last line
as a choice between full boxes and one extra box.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Keeping calculation separate from output

`boxes_for` is a **pure function**. The same input gives the same
answer and the call has no observable side effects. We can check
empty, exact and partial boxes with `static_assert` without printing
anything or preparing a test file.

`main` handles the effect we actually want, writing a line. A web
service could call the same calculation and return the number in a
response instead.

<details>
<summary><strong>Under the hood</strong> · Does the program divide four times?</summary>

The compiler must evaluate the three assertions during translation.
They add no runtime tests. The call inside `println` is eligible for
constant folding too, but ordinary calls to a `constexpr` function
can use runtime values. See
[compile-time evaluation](./5-constants-and-compile-time-evaluation.md).

</details>

The expression `(cups + 5) / 6` looks shorter. Near the largest
`unsigned` value the addition can wrap before the division. Using
the quotient and remainder works across the full input range.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

[Contents](./README.md#contents) · [2. Compilation and linking](./2-compilation-and-linking.md) →
