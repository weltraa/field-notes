<a id="readme-top"></a>

## Processes and interpreters

A **process** has its own address space. Separate Python interpreters
can also run in one process with isolated interpreter state. Both
approaches let us split CPU work into independent pieces.

### Choosing a worker

| Tool | What can workers share? | A good first use |
|---|---|---|
| [`asyncio`](./34-async-and-await.md) | Objects on one event loop | Many waits with async libraries |
| [Thread pool](./35-threads-and-the-gil.md) | Objects in an interpreter | Blocking I/O or work that releases the GIL |
| Free-threaded CPython threads with the GIL off | Objects in an interpreter | Parallel Python work with a clear synchronization plan |
| `ProcessPoolExecutor` | Data sent between processes or explicitly shared memory | Large independent CPU jobs and process isolation |
| `InterpreterPoolExecutor` | A process, with isolated Python runtimes | Parallel jobs compatible with multiple interpreters |

Start by measuring one worker. If a calculation takes less time
than sending its input to another worker, adding workers can make
the program slower.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Splitting a calculation

Save this block as `batches.py` and run `python batches.py`.
The workers need an importable module.

```python
from concurrent.futures import ProcessPoolExecutor
from multiprocessing import get_context


def subtotal(batch):
    return sum(price * cups for price, cups in batch)


def main():
    batches = [[(250, 2), (50, 1)], [(100, 3)]]
    context = get_context("spawn")
    with ProcessPoolExecutor(max_workers=2, mp_context=context) as pool:
        parts = pool.map(subtotal, batches, buffersize=2)
        print(sum(parts))  # => 850


if __name__ == "__main__":
    main()
```

The main process partitions the orders and combines the partial
totals. `map` yields in input order. A slow first batch can delay
later results. `buffersize` bounds submitted work whose results
haven't been yielded. For long inputs, `chunksize` can combine
multiple calls into one process job.

<details>
<summary><strong>Under the hood</strong> · Why do we need the main guard?</summary>

With `spawn`, a fresh interpreter imports the code it needs.
Starting a pool at import time could start more workers during
that import. The guard keeps pool creation in the main program.
A module-level function can be looked up by name. Local functions,
lambdas and definitions typed into a REPL are poor choices here.

The pool serializes callables, arguments and results with
[`pickle`](./33-serialization.md). A worker that edits a received list changes its
own copy. Transferring a large list can require time and memory
for the original, serialized bytes and reconstructed objects.
Pass compact inputs and return small summaries.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Process startup and shared data

| Start method | What happens? |
|---|---|
| `spawn` | Start a fresh interpreter. Available across the usual desktop platforms. |
| `forkserver` | Ask a dedicated server to fork workers on supported POSIX systems. |
| `fork` | Duplicate the calling process on POSIX. Inherited thread and lock state can be unsafe. |

Defaults vary by platform and environment. Use
`multiprocessing.get_start_method()` to inspect the selection.
Let a library caller supply a context. Create queues and locks
from that same context.

Use a `multiprocessing.Queue` for messages. For repeated access
to a large binary array, `multiprocessing.shared_memory` can avoid
repeated copies. Coordinate writes and decide who closes each
handle and who removes the shared block. This adds lifetime and
synchronization work.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Several interpreters in one process

```python
from concurrent.futures import InterpreterPoolExecutor


def main():
    with InterpreterPoolExecutor(max_workers=2) as pool:
        print(list(pool.map(sum, [(2, 3), (4, 5)])))  # => [5, 9]


if __name__ == "__main__":
    main()
```

Each worker thread runs its own interpreter. In a GIL-enabled
**CPython** build each has its own GIL. Modules, globals and
built-ins belong to their respective interpreters. Importing a
module in one doesn't initialize it in all the others.

This [executor](https://docs.python.org/3.15/library/concurrent.futures.html)
also serializes submitted calls and results. Check extension
compatibility and account for per-interpreter imports. Workers
share process resources such as file descriptors. A process
crash can still take all the interpreters down together.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [35. Threads and the GIL](./35-threads-and-the-gil.md) · [Contents](./README.md#contents) · [37. Runtime and memory](./37-runtime-and-memory.md) →
