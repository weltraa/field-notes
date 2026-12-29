<a id="readme-top"></a>

## Constants and compile-time evaluation

A price read from a file can stay fixed for one run. The number of
days in a week can be known while we compile. C++ lets us express
both ideas.

### Choosing a specifier

| Spelling | What do we want to guarantee? |
|---|---|
| `const int price = read_price();` | We won't change the value through this name. The initializer can run at runtime. |
| `constexpr int days = 7;` | The object is constant and its initializer must be a constant expression. |
| `constexpr int twice(int x)` | This function can participate in constant evaluation. Runtime calls are allowed. |
| `consteval int twice(int x)` | An ordinary call must produce a compile-time constant. This is an **immediate function**. |
| `constinit int calls = 0;` at namespace scope | The variable must have static initialization. It can still change later. |

`constinit` applies to objects with static or thread storage duration.
Use it to catch an accidental dependency on dynamic initialization
before the program starts.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Checking a calculation

Let's reuse the [box calculation](./1-program-structure.md).
This time we know the size of a display in advance, but customers
can request any number of samples when they run the program.

`shipping.cpp`

```cpp
#include <print>

[[nodiscard]] constexpr unsigned boxes_for(unsigned cups) noexcept
{
    constexpr unsigned capacity = 6;
    const auto full = cups / capacity;
    return cups % capacity == 0 ? full : full + 1;
}

int main(int argc, char**)
{
    constexpr auto display = boxes_for(13);
    static_assert(display == 3);
    static_assert(boxes_for(0) == 0);
    static_assert(boxes_for(6) == 1);

    const auto samples = argc > 0 ? static_cast<unsigned>(argc - 1) : 0U;
    std::println("{}", display);            // => 3
    std::println("{}", boxes_for(samples)); // => 0
}
```

Run without extra arguments. On a typical shell, `argc` is one for
the program name alone. Each extra argument stands for a sample cup.
The two calls use the same **pure function**. Its result depends
only on the input, and printing stays outside the calculation.

<details>
<summary><strong>Under the hood</strong> · Does <code>constexpr</code> make every call faster?</summary>

`display` needs a constant expression. The compiler must be able to
evaluate that call during translation. The number of command-line
arguments arrives later, so `boxes_for(samples)` can execute at
runtime. Moving work into constant evaluation can save runtime work
but large calculations can also slow builds.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing a path with `if consteval`

A function can use a simple calculation during constant evaluation
and a specialized library operation at runtime. The statement
`if consteval` tests how the current call is being evaluated.

`evaluation.cpp`

```cpp
#include <print>
#include <string_view>

constexpr std::string_view evaluation()
{
    if consteval {
        return "constant";
    } else {
        return "runtime";
    }
}

int main()
{
    constexpr auto first = evaluation();

    std::println("{}", first);        // => constant
    std::println("{}", evaluation()); // => runtime
}
```

The second answer stays `"runtime"` even when the compiler can
optimize away the call. Use this distinction sparingly. Two
implementations of the same calculation should agree on the result.

Use [`if constexpr`](./9-control-flow.md) to choose a branch from
a compile-time condition such as a property of a type.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [4. Variables and initialization](./4-variables-and-initialization.md) · [Contents](./README.md#contents) · [6. Type deduction](./6-type-deduction.md) →
