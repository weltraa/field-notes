<a id="readme-top"></a>

## Threads and the GIL

**Threads** run in the same process and can share Python objects.
They are useful when several blocking operations spend most of
their time waiting. Shared state needs an explicit plan.

### Starting and joining threads

```python
from queue import Queue
from threading import Thread


def send(result):
    result.put("tea ready")


messages = Queue(maxsize=1)
worker = Thread(target=send, args=(messages,))
worker.start()
print(messages.get())  # => tea ready
worker.join()
```

`target=send` passes the function. `target=send(messages)` would
call it in the starting thread. `start` runs the target in a new
thread. `join` waits for the thread to finish. It doesn't return
the target's result or propagate its exception.

A `Queue` coordinates producers and consumers. A full bounded
queue makes `put` wait. Joining a producer before draining a full
queue can leave both sides waiting. For task tracking, call
`task_done` once per `get`, usually in a `finally` block.
`queue.join()` then waits for the unfinished count to reach zero.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Waiting for results

```python
from concurrent.futures import ThreadPoolExecutor

with ThreadPoolExecutor(max_workers=2) as pool:
    jobs = [pool.submit(str.upper, item) for item in ("tea", "milk")]
    print([job.result() for job in jobs])  # => ['TEA', 'MILK']
```

A **future** represents a pending result. `result()` waits and
returns the value or raises the worker's exception. Use
`as_completed(jobs)` to handle whichever finishes first. The
context manager shuts the pool down and waits for pending work.

These tiny calls illustrate scheduling. In a real pool, choose
jobs large enough to pay for queuing and waking a worker. Avoid
having a worker wait for another job in the same saturated pool.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Sharing mutable state

```python
from concurrent.futures import ThreadPoolExecutor
from threading import Lock

stock = {"tea": 1}
lock = Lock()


def reserve(item):
    with lock:
        if stock[item] < 1:
            return False
        stock[item] -= 1
        return True


with ThreadPoolExecutor(max_workers=2) as pool:
    results = list(pool.map(reserve, ["tea", "tea"]))
print(sum(results), stock["tea"])  # => 1 0
```

A **lock** admits one holder at a time. Every participant must
follow the same rule for this stock. Protect the check and the
decrement together. Holding the lock during a slow network call
would make other customers wait needlessly. Acquire several locks
in a consistent order to avoid deadlock.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### The GIL and free threading

In a **CPython** interpreter with the **global interpreter lock**
enabled, only one thread executes Python bytecode at a time.
Blocking I/O often releases the GIL. Some native libraries also
release it during computation. On a free-threaded build with the
GIL off, Python threads can run simultaneously on multiple cores.

```python
import sys
import sysconfig

supports_free_threads = sysconfig.get_config_var("Py_GIL_DISABLED") == 1
gil_on = sys._is_gil_enabled()
print("Free-threaded build", supports_free_threads)
# => Free-threaded build False
print("GIL enabled", gil_on)  # => GIL enabled True
```

The comments show the standard build. Compare the two values
after starting a different interpreter.

| CPython configuration | `supports_free_threads` | `gil_on` |
|---|---|---|
| Standard build | `False` | `True` |
| Free-threaded build, GIL disabled | `True` | `False` |
| Free-threaded build, GIL enabled | `True` | `True` |

Use `python -VV` to inspect the build. A free-threaded build can
start with `-X gil=1`. Importing an extension without declared
support can also re-enable the GIL. Check the running state after
loading the dependencies used in a [benchmark](./39-profiling-and-benchmarking.md).

<details>
<summary><strong>Under the hood</strong> · Does the GIL make a reservation atomic?</summary>

Two callers can each see an available cup before either changes
the count. The GIL gives no language-level guarantee that the
whole operation happens in one step. Free-threaded **CPython**
uses internal locks and other techniques to protect built-in
containers. Even [documented atomic operations](https://docs.python.org/3.15/library/threadsafety.html)
don't turn a sequence of calls into one transaction.

Parallel work can also cost more memory and synchronization.
Measure independent jobs and contention separately. The
[free-threading guide](https://docs.python.org/3.15/howto/free-threading-python.html)
explains extension support and runtime differences.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [34. Async and await](./34-async-and-await.md) · [Contents](./README.md#contents) · [36. Processes and interpreters](./36-processes-and-interpreters.md) →
