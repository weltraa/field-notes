<a id="readme-top"></a>

## Numerics and random numbers

For a total, choose an accumulator type large enough for the full
sum. For a simulation, decide whether we need a repeatable sequence
or a fresh starting point.

### Numeric tools

| Task | Example | Header |
|---|---|---|
| Greatest common divisor | `std::gcd(18, 24)` gives `6` | `<numeric>` |
| Least common multiple | `std::lcm(6, 8)` gives `24` | `<numeric>` |
| Midpoint without overflowing the sum | `std::midpoint(10, 15)` gives `12` | `<numeric>` |
| Length from two perpendicular components | `std::hypot(3.0, 4.0)` gives `5.0` | `<cmath>` |
| Round a tie away from zero | `std::round(-2.5)` gives `-3.0` | `<cmath>` |
| Check for a finite result | `std::isfinite(value)` | `<cmath>` |
| Use π in a given precision | `std::numbers::pi` or `std::numbers::pi_v<float>` | `<numbers>` |

For integer arguments, `midpoint` rounds an odd difference toward
its first argument. Reversing the example gives `13`. For `gcd`
and `lcm`, both absolute values must fit in the common type.
For example, the magnitude of `INT_MIN` is too large for an `int`,
so `std::gcd(INT_MIN, 0)` violates that requirement. The result
of `lcm` must also [fit](./3-fundamental-types-and-limits.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing the accumulator

We record quantities in kilograms. An integer starting value can
silently discard each fractional part as the total grows.

`weight.cpp`

```cpp
#include <array>
#include <numeric>
#include <print>

int main()
{
    constexpr std::array weights{1.5, 2.5, 0.75};
    const auto total = std::accumulate(weights.begin(), weights.end(), 0.0);

    std::println("{}", total); // => 4.75
}
```

Using `0` here would produce the integer `3`. Each intermediate
sum is stored as an `int`. With `0.0`, the accumulator is a `double`.

| Operation | What can we rely on? |
|---|---|
| `std::accumulate` | Combine values left to right using the initial value's type as the accumulator. |
| [`std::ranges::fold_left`](./33-algorithms.md) | Combine a range in order with an explicit operation. |
| `std::reduce` | The implementation can reorder and regroup the work. |
| `std::transform_reduce` | Transform and combine without building an intermediate container. Regrouping is allowed. |

Regrouping can help parallel execution. It can also change the
rounded result of floating-point addition. Choose a fixed order
when that matters.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Drawing random values

The **engine** produces a sequence of numbers. The **distribution**
maps those numbers to the outcomes we need. Here each roll is
between 1 and 6, including both ends.

`die.cpp`

```cpp
#include <print>
#include <random>

int main()
{
    std::mt19937 engine{42};
    std::uniform_int_distribution<int> die{1, 6};

    const int first = die(engine);
    std::println("{}", first >= 1 && first <= 6); // => true
}
```

- A fixed seed gives us a repeatable engine sequence for tests.
  The exact distribution mapping can vary between standard libraries.
- For a fresh seed, `std::random_device{}()` can supply one.
  Implementations may fall back to a deterministic source.
- Create the engine once and reuse it for each draw. Rebuilding
  it with the same seed restarts the sequence.
- `std::bernoulli_distribution{0.25}` models a yes-or-no event
  whose probability of success is one quarter.

<details>
<summary><strong>Under the hood</strong> · Why avoid a remainder for a die roll?</summary>

Imagine an engine that produces ten equally likely values from 0
through 9. With `value % 6 + 1`, both 0 and 6 become 1. Only 5
becomes 6. The first face is twice as likely as the last one.

A uniform distribution can reject surplus outcomes and draw again
to give each face the same probability. One roll may consume
several engine values.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [40. Preprocessor, headers and modules](./40-preprocessor-headers-and-modules.md) · [Contents](./README.md#contents) · [42. Time and chrono](./42-time-and-chrono.md) →
