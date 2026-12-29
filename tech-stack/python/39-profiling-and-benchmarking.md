<a id="readme-top"></a>

## Profiling and benchmarking

A **profile** helps us find where the program spends time. A
**benchmark** compares the cost of a particular operation. First
check that the two versions give the same answer.

### Finding expensive calls

Save this as `report.py`. We want to know how often a price
calculation runs when we process a batch.

```python
from profiling.tracing import Profile


def subtotal(price, cups):
    return price * cups


with Profile() as profile:
    total = sum(subtotal(250, n) for n in range(1, 101))

calls = [
    e.callcount for e in profile.getstats() if e.code is subtotal.__code__
]
print(total, calls)  # => 1262500 [100]
```

For a full table, try the [first program](./1-program-structure.md).

```sh
python -m profiling.tracing -s cumulative receipt.py
```

Read `ncalls` for the call count and `tottime` for time in the
function itself. `cumtime` includes the functions it calls.
A high cumulative time can point to expensive work in a child
function.

| Tool | Useful question | Cost or limitation |
|---|---|---|
| `profiling.tracing` | Which functions did this run call and how often? | Recording call events adds overhead. |
| `profiling.sampling` | Where does a long-running program spend most of its time? | Periodic stack samples can miss short calls. |
| `time.perf_counter` | How long did the user wait? | Includes sleep and other waits. |
| `time.process_time` | How much CPU time did this process use? | Excludes sleep and work in child processes. |

For a longer program, try `python -m profiling.sampling run app.py`
on a supported system. A short receipt can finish before the
sampler gets enough observations. Measure the final speed without
a profiler attached.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Comparing two searches

Suppose we check many ticket numbers against one set of open
tickets. A list search visits items one at a time. A set pays
up front to build a [hash table](./11-dictionaries-and-sets.md#order-and-views).

```python
from timeit import repeat

tickets = list(range(1_000))
index = set(tickets)
target = 999
print((target in tickets) == (target in index))  # => True

for data in (tickets, index):
    inputs = {"data": data, "target": target}
    runs = repeat("target in data", globals=inputs, number=500, repeat=5)
    nanoseconds = min(runs) * 1e9 / 500
    print(type(data).__name__, f"{nanoseconds:.1f} ns per lookup")
    # => list ... ns per lookup
    # => set ... ns per lookup
```

The numbers in place of `...` depend on the machine and the load.
`number` is the count per trial. `repeat` gives us five totals
in seconds. We divide the fastest total by 500 and convert to
nanoseconds. The minimum estimates the time with little
interference. Also inspect the spread. A best case alone tells
us little about a service's slowest requests.

<details>
<summary><strong>Under the hood</strong> · Does building the set pay off?</summary>

This test times **lookups only** near the end of a list. For a
single lookup, time `target in set(tickets)` as well. Building the
set takes O(n) expected time and extra space. Reusing it for `q`
queries changes the expected work from up to O(qn) comparisons to
O(n + q) operations for these small integers. Include misses and
early hits when they occur in real data.

`timeit` temporarily disables cyclic garbage collection by default.
If the operation creates many cycles, enable collection in setup
and compare with a full application run.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Tracking allocations

```python
import tracemalloc

tracemalloc.start()
before = tracemalloc.take_snapshot()
orders = [bytearray(1_024) for _ in range(100)]
after = tracemalloc.take_snapshot()
changes = after.compare_to(before, "lineno")
current, peak = tracemalloc.get_traced_memory()
print(any(row.size_diff > 0 for row in changes))  # => True
print(peak >= current > 0)  # => True
tracemalloc.stop()
```

Read `changes[0].traceback` and `changes[0].size_diff` to find
a line with a large change in live traced bytes. A snapshot can
miss temporary objects released before the next snapshot. Use
`reset_peak` before a phase and read the peak afterward. Tracing
itself needs memory. Native allocations outside the traced domains
and total process memory can tell a different story.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Checking a change

1. Specify the input sizes, expected result and cost that matters.
   Include any [copying](./3-names-identity-and-mutability.md), serialization or setup the caller pays.
2. Record the interpreter build, [GIL state](./35-threads-and-the-gil.md), machine and worker
   count. Keep the comparison conditions the same.
3. Separate startup from steady use. Warm the same caches for both
   versions. Rebuild mutable inputs when a trial changes them.
4. Repeat with representative data and a larger input. Measure peak
   memory as well as time.
5. Run the [tests](./38-testing-and-debugging.md) and measure the complete operation again.
   Keep the simpler implementation if the extra complexity buys
   no meaningful improvement.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [38. Testing and debugging](./38-testing-and-debugging.md) · [Contents](./README.md#contents) · [40. Pythonic APIs](./40-pythonic-apis.md) →
