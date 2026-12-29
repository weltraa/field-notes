<a id="readme-top"></a>

## Async and await

A function may have to wait for a result. An **asynchronous**
function can suspend its task during that wait so the executor
can run other work.

### Calling an asynchronous function

`Lookup.swift`

```swift
actor Directory {
    private let names = [1: "Ada", 2: "Bo"]

    func name(for id: Int) -> String? {
        names[id]
    }
}

func greeting(for id: Int, in directory: Directory) async -> String {
    let name = await directory.name(for: id)
    return "Hello, \(name ?? "guest")"
}

let directory = Directory()
print(await greeting(for: 1, in: directory)) // => Hello, Ada
print(await greeting(for: 9, in: directory)) // => Hello, guest
```

An [actor](./34-actors-and-sendable.md) protects the directory's state. Its method is
synchronous on that actor. Calling from outside may require a
hop to the actor's executor, so we mark the call with `await`.
A Swift executable supports `await` at the top level.

| Spelling | How to read it |
|---|---|
| `func read() async -> Int` | The call may suspend. |
| `func read() async throws -> Int` | It can also fail. |
| `let n = try await read()` | Wait for one result and propagate an error. |
| `() async throws -> Int` | The type of a function with those effects |

Two successive awaited calls run in sequence. Use
[`async let` or a task group](./33-structured-concurrency.md) to start independent work.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Where the work runs

An **executor** schedules work. `await` marks a possible suspension
point. A call may finish without suspending. When execution resumes
we can't generally assume the same thread or unchanged shared state.

- Actor-isolated code runs on the actor's executor.
- `@concurrent` on an async function requests execution off the
  caller's actor. It doesn't promise a new thread.
- `nonisolated(nonsending)` on an async function lets it run with
  the caller's isolation. The default for a plain nonisolated async
  function depends on the target's settings. With the standalone
  commands here it runs on the generic executor. Enabling
  `NonisolatedNonsendingByDefault` changes that default.

<details>
<summary><strong>Under the hood</strong> · What happens to the local variables?</summary>

The compiler can store state needed after suspension in an async
context. Large values and captured references may consequently
live across a wait. Blocking a thread with a semaphore while
waiting for another task can starve the pool that task needs.
Prefer a suspending API such as `try await Task.sleep(for: .seconds(1))`.

See [Swift Evolution on async isolation](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0461-async-function-isolation.md).

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Finishing asynchronous work

`Session.swift`

```swift
actor Log {
    private(set) var entries: [String] = []
    func record(_ entry: String) { entries.append(entry) }
}

func visit(_ log: Log) async {
    defer { await log.record("closed") }
    await log.record("opened")
}

let log = Log()
await visit(log)
print(await log.entries) // => ["opened", "closed"]
```

An [asynchronous `defer`](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0493-defer-async.md) can suspend for cleanup.
The caller resumes after cleanup completes. The task can already
be cancelled. If critical cleanup calls an API that reacts to
cancellation, use a [cancellation shield](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0504-task-cancellation-shields.md)
like `await withTaskCancellationShield { ... }` to let the cleanup
proceed despite the enclosing cancellation. Keep the operation
bounded. A shield doesn't fix a cleanup operation that never ends.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [31. Buffers and spans](./31-buffers-and-spans.md) · [Contents](./README.md#contents) · [33. Structured concurrency](./33-structured-concurrency.md) →
