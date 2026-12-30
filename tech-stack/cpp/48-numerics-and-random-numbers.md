<a id='top'></a>

## Numerics and random numbers

Choose a representation that can hold intermediate results as well as
the final answer. The initial value and the order of operations can
both change the result.

### Numeric tools

| Expression | Result | Header |
|---|---|---|
| `std::gcd(18, 24)` <sup>C++17</sup> | `6` | `<numeric>` |
| `std::lcm(6, 8)` <sup>C++17</sup> | `24` | `<numeric>` |
| `std::midpoint(10, 15)` <sup>C++20</sup> | `12` | `<numeric>` |
| `std::hypot(3.0, 4.0)` <sup>C++11</sup> | `5.0` | `<cmath>` |
| `std::round(-2.5)` <sup>C++11</sup> | `-3.0` | `<cmath>` |
| `std::isfinite(1.0)` <sup>C++11</sup> | `true` | `<cmath>` |
| `std::numbers::pi_v<float>` <sup>C++20</sup> | π as `float` | `<numbers>` |

- `gcd` and `lcm` require both magnitudes to fit in the common type.
  `std::gcd(INT_MIN, 0)` violates this requirement. The least common
  multiple must also [fit](./03-fundamental-types-and-limits.md).
- `midpoint` avoids overflow and rounds an odd integer sum toward the
  first argument. `std::midpoint(15, 10)` gives `13`.
- `hypot` computes a length while avoiding undue intermediate overflow
  or underflow. `round` rounds halfway cases away from zero.
- `std::numbers::pi` gives π as a `double`. Use `pi_v<T>` for a different
  floating-point type.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Choosing the accumulator

`std::accumulate` <sup>C++98</sup> stores each intermediate result in
the type of the initial value. An integer initial value can discard
a fractional part at every step.

```cpp
#include <array>
#include <numeric>
#include <print>

int main()
{
    constexpr std::array values{1.5, 2.5, 0.75};
    const auto first = values.begin();
    const auto last = values.end();

    std::println("{}", std::accumulate(first, last, 0));   // => 3
    std::println("{}", std::accumulate(first, last, 0.0)); // => 4.75
}
```

`accumulate` and [`std::ranges::fold_left`](./38-algorithms.md) <sup>C++23</sup>
combine elements in order. `std::reduce` and
`std::transform_reduce` <sup>C++17</sup> may regroup and reorder the work,
which can change floating-point rounding. `transform_reduce` also applies
a transformation without storing an intermediate container.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Drawing random values

In `<random>` <sup>C++11</sup>, an **engine** produces a sequence of numbers.
A **distribution** maps engine outputs to outcomes with specified
probabilities.

```cpp
#include <print>
#include <random>

int main()
{
    std::mt19937 engine{42};
    std::uniform_int_distribution<int> die{1, 6};
    const int roll = die(engine);
    std::println("{}", roll >= 1 && roll <= 6); // => true
}
```

An engine with ten equally likely outputs from 0 to 9 would map both
0 and 6 to 1 under `n % 6 + 1`. Only 5 would map to 6. A uniform
distribution can reject surplus values and draw again to avoid this bias.

- Reuse the engine. Recreating it with a fixed seed restarts its sequence.
  Distribution results can differ between standard libraries.
- `std::random_device{}()` can supply a seed. An implementation may use a
  deterministic source.
- `std::bernoulli_distribution{0.25}` models a yes-or-no event with a
  one-in-four chance of success.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [47. Modules](./47-modules.md) ·
[Contents](./README.md#contents) ·
[49. Time and chrono](./49-time-and-chrono.md) →
