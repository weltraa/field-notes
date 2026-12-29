<a id="readme-top"></a>

## Structured concurrency

Two surveys cover different areas. We can count their results
independently and combine the totals. **Structured concurrency**
ties the lifetime of each child task to a scope in its parent.

### A fixed number of tasks

`Surveys.swift`

```swift
@concurrent
func countLarge(_ readings: [Int]) async -> Int {
    readings.count { $0 >= 10 }
}

func combined() async -> Int {
    async let east = countLarge([4, 10, 15])
    async let west = countLarge([12, 7])
    return await east + west
}

print(await combined()) // => 3
```

Each `async let` starts a child. We wait when we need the results.
Writing `let east = await countLarge(...)` first would finish that
call before starting the next. Concurrent work can proceed over
the same interval. Parallel execution depends on resources and
isolation. For five comparisons the sequential loop is cheaper
on typical machines.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### A variable number of tasks

`Batches.swift`

```swift
func totals(_ batches: [[Int]]) async -> [Int] {
    await withTaskGroup(of: (Int, Int).self) { group in
        for (index, batch) in batches.enumerated() {
            group.addTask {
                (index, batch.reduce(0, +))
            }
        }

        var result = Array(repeating: 0, count: batches.count)
        for await (index, total) in group {
            result[index] = total
        }
        return result
    }
}

let sums = await totals([[1, 3], [], [2, 5]])
print(sums) // => [4, 0, 7]
```

The group yields results in completion order. Only the parent
writes the array. The index travels with each total so the
returned order matches the input. For a large stream of jobs,
start a limited number of children and add one more each time
`group.next()` returns a result.

Use `withThrowingTaskGroup` for throwing children. Observe their
errors with `try await group.next()` or `for try await`. A child
throwing doesn't by itself guarantee that the parent rethrows.
If an error escapes the group body, remaining children are
cancelled and awaited before the error propagates.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Cancellation and scope exit

`Stop.swift`

```swift
func work() async -> String {
    do {
        try await Task.sleep(for: .seconds(60))
        return "Finished"
    } catch is CancellationError {
        return "Cancelled"
    } catch {
        return "Failed"
    }
}

let task = Task { await work() }
task.cancel()
print(await task.value) // => Cancelled
```

Cancellation is cooperative. `Task.sleep` responds by throwing.
In a long calculation, call `try Task.checkCancellation()` at
useful boundaries or inspect `Task.isCancelled` and return an
appropriate partial result. Cancellation doesn't undo work.

| Tool | Who waits? |
|---|---|
| `async let` | The scope cancels and waits for outstanding, unawaited children on exit. |
| Task group | The group waits for all children, even after `cancelAll()`. Normal return alone doesn't cancel them. |
| `Task { ... }` | The owner of the handle decides when to await or cancel. |
| `Task.detached { ... }` | Also unstructured, without inheriting the caller's actor context, task-local values or priority. |

<details>
<summary><strong>Under the hood</strong> · Can we return as soon as the fastest child finishes?</summary>

We can take the first result and request `group.cancelAll()`.
The group still waits for the other children to finish. A child
blocked in an operation that ignores cancellation can delay the
whole scope. A timeout implemented as a race needs a cancellation
plan for the operation it races.

</details>

An unstructured `Task` can inherit actor isolation, priority and
task-local values. Dropping its handle doesn't cancel the work.
Prefer child tasks when the caller owns the whole operation.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [32. Async and await](./32-async-and-await.md) · [Contents](./README.md#contents) · [34. Actors and Sendable](./34-actors-and-sendable.md) →
