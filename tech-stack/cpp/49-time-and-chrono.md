<a id='top'></a>

## Time and chrono

`<chrono>` <sup>C++11</sup> gives time a unit and an origin. A **duration**
counts ticks. A **time point** identifies an instant relative to a clock's
epoch. A **clock** provides time points through `now()`.

### Durations and units

Duration literals <sup>C++14</sup> keep the unit in the type. Adding seconds
and milliseconds gives a duration in milliseconds. `count()` extracts the
number of ticks in that unit.

```cpp
#include <chrono>
#include <print>

int main()
{
    using namespace std::chrono_literals;
    using std::chrono::seconds;

    constexpr auto delay = 2s + 250ms;
    constexpr auto whole = std::chrono::duration_cast<seconds>(delay);
    std::println("{}", delay.count()); // => 2250
    std::println("{}", whole.count()); // => 2
}
```

| Conversion to whole seconds | `2250ms` | `-2250ms` |
|---|---|---|
| `duration_cast` truncates toward zero | 2 | −2 |
| `floor` <sup>C++17</sup> rounds down | 2 | −3 |
| `ceil` <sup>C++17</sup> rounds up | 3 | −2 |
| `round` <sup>C++17</sup> rounds to nearest, ties to even | 2 | −2 |

Use `ceil` when converting a positive wait to coarser units must preserve
at least the requested duration.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Choosing a clock

| Clock in `std::chrono` | Use |
|---|---|
| `steady_clock` | Elapsed time, deadlines and timeouts |
| `system_clock` | Real-world timestamps, subject to clock adjustments |
| `high_resolution_clock` | Short tick period, possibly an alias |

Adding a duration to a time point gives a new time point. Subtracting two
points on the same clock gives a duration. A steady clock never goes
backward. Changing the units of a measurement cannot improve resolution.

To test a deadline without sleeping, let the caller supply the current
time. Check one tick before, exactly at and one tick after the deadline.

```cpp
#include <chrono>

using Clock = std::chrono::steady_clock;

constexpr bool expired(Clock::time_point now, Clock::time_point deadline)
{
    return now >= deadline;
}

int main()
{
    constexpr Clock::duration tick{1};
    constexpr Clock::time_point limit{tick};
    static_assert(!expired(limit - tick, limit));
    static_assert(expired(limit, limit));
    static_assert(expired(limit + tick, limit));
}
```

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Calendar dates and time zones

`std::chrono::year_month_day` <sup>C++20</sup> can represent invalid dates.
Check `ok()` before converting to `sys_days`, a system time point with
day precision. Use it for day arithmetic across month and year boundaries.

```cpp
#include <chrono>

int main()
{
    using namespace std::chrono;
    constexpr auto date = 2024y / February / 28d;
    static_assert(date.ok());
    constexpr auto tomorrow = year_month_day{sys_days{date} + days{1}};
    static_assert(tomorrow == 2024y / February / 29d);
    static_assert(!(2023y / February / 29d).ok());
}
```

Adding one calendar month to January 31 can yield an invalid February
date. Decide whether to reject it or use the last day of that month.

`std::chrono::zoned_time` <sup>C++20</sup> associates a time zone with a
system time point. `std::chrono::locate_zone("America/Monterrey")` looks
up a zone by name. Clock changes can skip or repeat a local time. For
daily events, advance the local date and resolve the time again. The
interval between consecutive local midnights can differ from 24 hours.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [48. Numerics and random numbers](./48-numerics-and-random-numbers.md) ·
[Contents](./README.md#contents) ·
[50. Concurrency and multithreading](./50-concurrency-and-multithreading.md) →
