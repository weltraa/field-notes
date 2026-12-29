<a id="readme-top"></a>

## Async and await

Suppose we send two orders to separate kitchens. We can start
one, work on the other while the first waits and collect both
results. This overlap is **concurrency**. Running calculations at
the same instant on different cores is **parallelism**.

### Calling a coroutine

```python
import asyncio


async def prepare(item):
    await asyncio.sleep(0)
    return item.upper()


async def main():
    pending = prepare("tea")
    print(await pending)  # => TEA


asyncio.run(main())
```

Calling `prepare("tea")` creates a **coroutine object**. Its body
starts when we await it or schedule it as a task. `asyncio.run`
manages the event loop and shuts it down when the program finishes.
In a shell that already runs a loop, use `await main()` directly.

<details>
<summary><strong>Under the hood</strong> · Does every await switch tasks?</summary>

The loop runs one task at a time in its thread. Awaiting unfinished
work can suspend the current task, keeping its locals available.
The loop can then run ready tasks and resume this one when its
result arrives. Awaiting an already available result may complete
without switching. `asyncio.sleep(0)` explicitly yields control.

`time.sleep` inside the coroutine blocks the loop's thread. Use
`await asyncio.sleep(seconds)` for a delay or
`await asyncio.to_thread(blocking_call, arg)` for blocking I/O.
Cancelling the await doesn't forcibly stop an already running thread.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Starting tasks together

```python
import asyncio


async def prepare(item):
    await asyncio.sleep(0)
    return f"{item} ready"


async def main():
    async with asyncio.TaskGroup() as group:
        tea = group.create_task(prepare("tea"))
        milk = group.create_task(prepare("milk"))
    print(tea.result(), milk.result())  # => tea ready milk ready


asyncio.run(main())
```

Two consecutive `await prepare(...)` calls would finish the first
before starting the second. Here both tasks belong to the same
group. Leaving the block waits for them. Printing results in a
fixed order makes no assumption about which task finished first.

| Tool | When to use it |
|---|---|
| `await operation()` | We need the result before the next step. |
| `TaskGroup` | Related work should finish together. An ordinary failure cancels remaining tasks and the group reports [grouped exceptions](./18-exceptions.md#several-failures-at-once). |
| `asyncio.gather` | Collect results in argument order. By default the first exception propagates without automatically cancelling siblings. |
| `asyncio.create_task` | Start independently managed work. Keep a reference and arrange to await or cancel it. |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Timeouts and cancellation

```python
import asyncio


async def main():
    ready = asyncio.Event()
    try:
        async with asyncio.timeout(0):
            await ready.wait()
    except TimeoutError:
        print("Still waiting")  # => Still waiting


asyncio.run(main())
```

The event is unset. The zero deadline triggers on the next loop
iteration. The timeout context cancels the current task and
translates its cancellation into `TimeoutError` on exit. Catch
that error **outside** the block.

A task can receive `asyncio.CancelledError` when it next suspends
and resumes. Use `try/finally` for cleanup. If we catch cancellation
to do extra work, normally re-raise it. Swallowing it can interfere
with task groups and timeouts.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Consuming an async stream

```python
import asyncio


async def tickets():
    for number in (41, 42):
        await asyncio.sleep(0)
        yield number


async def main():
    print([n async for n in tickets()])  # => [41, 42]


asyncio.run(main())
```

An `async def` containing `yield` defines an async generator.
`async for` awaits successive `__anext__` calls until
`StopAsyncIteration`. `async with` awaits `__aenter__` and
`__aexit__`. Use `contextlib.aclosing` for prompt cleanup when
leaving an async generator early.

For a large input, feed a fixed number of consumers from an
`asyncio.Queue(maxsize=20)`. Awaiting `put` on a full queue lets
consumers catch up. A semaphore can limit active operations but
creating a task per order up front still allocates all those tasks.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [33. Serialization](./33-serialization.md) · [Contents](./README.md#contents) · [35. Threads and the GIL](./35-threads-and-the-gil.md) →
