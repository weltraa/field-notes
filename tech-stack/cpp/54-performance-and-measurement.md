<a id='top'></a>

## Performance and measurement

Start with the result the caller needs. A faster implementation is useful
only if it preserves the public contract on the inputs that matter.

### Measuring a useful change

To check whether any element is negative, collecting every negative value
stores more information than the caller needs. `std::ranges::any_of`
<sup>C++20</sup> can stop at the first match without allocating a result
container.

**`scan.cpp`**

```cpp
#include <algorithm>
#include <array>
#include <initializer_list>
#include <iterator>
#include <print>
#include <span>
#include <vector>

using View = std::span<const int>;

constexpr bool negative(int n)
{
    return n < 0;
}

bool collect_and_check(View data)
{
    std::vector<int> matches;
    std::ranges::copy_if(data, std::back_inserter(matches), negative);
    return !matches.empty();
}

bool has_negative(View data)
{
    return std::ranges::any_of(data, negative);
}

int main()
{
    constexpr std::array first{-1, 2, 3};
    constexpr std::array last{1, 2, -3};
    constexpr std::array none{1, 2, 3};

    for (View data : {View{first}, View{last}, View{none}, View{}}) {
        if (collect_and_check(data) != has_negative(data)) {
            return 1;
        }
    }
    std::println("{}", has_negative(last)); // => true
}
```

A short-circuiting scan can finish after one comparison when the first
element matches. A match only at the end and a nonempty input with no
matches both require a full scan. If callers need all matches, keep the
collection or offer a [lazy view](./39-ranges-and-views.md).

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Timing a workload

The example checks agreement. Its tiny fixed inputs let the compiler
precompute answers. For timing, supply representative runtime data and
build with optimization. With GCC, a starting point is
`g++ -std=c++23 -O2 scan.cpp -o scan`.

1. Record the compiler, library, flags, hardware and input sizes. Include
   different match positions and frequencies.
2. Prepare data outside the timed region. Use [`steady_clock`][clock]
   around a batch of operations. Keep output outside the interval.
3. Use the result afterward. Check that optimization has neither removed
   the work nor moved it outside the measurement. Run diagnostics separately.
4. Repeat and compare distributions, allocations and peak memory.
   A single elapsed time can hide substantial variation.

[clock]: ./49-time-and-chrono.md#choosing-a-clock

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Comparing implementations

For the [Pimpl example][pimpl], replay the same sequence of new and
repeated IDs against both containers. Check every return value. Measure
construction separately from insertion and lookup. Faster lookups may
require more memory per instance.

For a build-time change, compare [clean and incremental builds][modules].
For parallel work, compare against a sequential baseline and check
[contention](./51-atomics-and-the-memory-model.md#updating-under-contention)
before increasing the worker count.

[pimpl]: ./46-preprocessor-and-headers.md#hiding-an-implementation
[modules]: ./47-modules.md#building-the-interface

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [53. Undefined behavior and portability][previous] ·
[Contents](./README.md#contents)

[previous]: ./53-undefined-behavior-and-portability.md
