<a id="readme-top"></a>

## Time and chrono

A **duration** answers “How long?” A **time point** answers “When?”
A **clock** tells us where those points come from. The types in
`<chrono>` keep units attached to our values during calculations.

### Durations and units

A bakery sends an update every two seconds and waits another
250 milliseconds for a reply. We can add the two durations directly.

`reply_window.cpp`

```cpp
#include <chrono>
#include <print>

int main()
{
    using namespace std::chrono_literals;

    constexpr auto window = 2s + 250ms;
    constexpr auto whole = std::chrono::duration_cast<std::chrono::seconds>(window);

    std::println("{}", window.count()); // => 2250
    std::println("{}", whole.count()); // => 2
}
```

The sum uses milliseconds so it can represent both operands.
`count()` returns the number of ticks in the current unit. Keep the
duration intact until a caller or output format needs a plain number.

| For `2250ms` | Result |
|---|---|
| `std::chrono::duration_cast<std::chrono::seconds>` | 2 seconds, truncating toward zero |
| `std::chrono::floor<std::chrono::seconds>` | 2 seconds, rounding down |
| `std::chrono::ceil<std::chrono::seconds>` | 3 seconds, rounding up |
| `std::chrono::round<std::chrono::seconds>` | 2 seconds, nearest with ties to even |

For `-2250ms`, truncation gives −2 seconds and flooring gives −3.
Use `ceil` for a positive wait that must last at least as long as
the requested duration when converted to coarser units.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing a clock

| Clock in `std::chrono` | Use it for |
|---|---|
| `steady_clock` | Elapsed time, deadlines and timeouts |
| `system_clock` | Timestamps that refer to real-world dates and times |
| `high_resolution_clock` | A short tick period. It may be an alias of either clock above. |

Given `using Clock = std::chrono::steady_clock;` and
`const auto start = Clock::now();`, the following expressions have
different types.

- `start + timeout` gives another time point when `timeout` is
  a compatible duration.
- `Clock::now() - start` gives an elapsed duration.
- `Clock::now() >= deadline` answers whether a deadline has passed.

**How can we test a timeout without waiting?** Let
`expired(now, deadline)` compare two `Clock::time_point` values
using `now >= deadline`. The caller supplies `Clock::now()`. A test
can supply fixed values and check the exact tick when the answer
changes.

| Time supplied by the test | Expired? |
|---|---|
| `deadline - Clock::duration{1}` | `false` |
| `deadline` | `true` |
| `deadline + Clock::duration{1}` | `true` |

<details>
<summary><strong>Under the hood</strong> · Why can a wall clock give a misleading timing?</summary>

The system clock can be adjusted while our code runs. A steady
clock never goes backward, and its tick rate is steady. Its origin
needn't correspond to a calendar date.

For a short task, measure a batch of representative operations.
Build the inputs before timing, use the result afterward and keep
printing outside the timed region. Compare several runs of optimized
builds. Converting measurements to nanoseconds doesn't improve the
clock's actual resolution.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Calendar dates

A date such as February 29 needs a year before we know whether
it exists. `year_month_day` can represent invalid combinations.
Check `ok()` before treating a date as a day on the timeline.

`leap_day.cpp`

```cpp
#include <chrono>
#include <print>

int main()
{
    using namespace std::chrono;
    constexpr auto date = 2024y / February / 28d;
    static_assert(date.ok());

    constexpr auto tomorrow = year_month_day{sys_days{date} + days{1}};
    std::println("{}", tomorrow == 2024y / February / 29d); // => true
    std::println("{}", (2023y / February / 29d).ok()); // => false
}
```

`sys_days` represents a system time point with day precision.
Converting through it lets us add one day across month and year
boundaries. Adding a calendar month directly to January 31 can
produce an invalid February date. Decide whether to reject it or
choose the month's last day.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Local time and time zones

A local appointment such as 09:00 needs a date and time zone to
identify an instant. `std::chrono::zoned_time` associates a time
zone with a system time point.

- `std::chrono::locate_zone("America/Monterrey")` looks up a named
  zone in the time-zone database.
- During a clock change, a local time can occur twice or be skipped.
  Handle ambiguous and nonexistent times when accepting local input.
- A duration of 24 hours is fixed. The interval between consecutive
  local midnights can be shorter or longer. For a daily appointment,
  advance the local calendar date and resolve the local time again.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [41. Numerics and random numbers](./41-numerics-and-random-numbers.md) · [Contents](./README.md#contents) · [43. Concurrency and multithreading](./43-concurrency-and-multithreading.md) →
