<a id="readme-top"></a>

## Asynchronous sequences

A single lookup gives us one answer. A sensor can give us a
series of readings separated by waits. **AsyncSequence** lets
the consumer ask for the next value asynchronously.

### Pulling the next value

`Feed.swift`

```swift
func feed() -> AsyncStream<Int> {
    AsyncStream { continuation in
        continuation.yield(2)
        continuation.yield(5)
        continuation.yield(8)
        continuation.finish()
    }
}

let readings = feed().filter { $0 >= 5 }.map { $0 * 2 }
for await value in readings {
    print(value)
    // => 10
    // => 16
}
```

Think of the loop as an [iterator](./25-sequences-and-collections.md#writing-an-iterator) whose
`next()` can suspend. `nil` ends iteration. The sequence can apply
transformations as we ask for values. Processing one element at
a time doesn't start a new task for every element.

| Source | Consumer |
|---|---|
| `AsyncStream<Element>` | `for await` reads values until the stream finishes. |
| `AsyncThrowingStream<Element, any Error>` | `for try await` can also receive a failure. Catch it or propagate it. |
| [Task group](./33-structured-concurrency.md#a-variable-number-of-tasks) | Iterate completed child results as they arrive. |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Buffering a producer

`Latest.swift`

```swift
let (stream, continuation) = AsyncStream.makeStream(
    of: Int.self,
    bufferingPolicy: .bufferingNewest(2)
)

for reading in [10, 20, 30] {
    if case .dropped(let old) = continuation.yield(reading) {
        print("Dropped \(old)") // => Dropped 10
    }
}
continuation.finish()

for await reading in stream {
    print(reading)
    // => 20
    // => 30
}
```

All three values arrive before iteration starts. The consumer
drains the two buffered values before it sees the end. A real
callback can call `yield` later, possibly while the loop waits.

| Policy | With a full buffer |
|---|---|
| `.unbounded`, the default | Keep growing. A fast producer can exhaust memory. |
| `.bufferingNewest(n)` | Drop the oldest pending value to admit a newer one. |
| `.bufferingOldest(n)` | Keep the earlier values and drop the incoming one. |

<details>
<summary><strong>Under the hood</strong> · Is a bounded buffer enough to slow the producer?</summary>

`yield` returns a result without waiting for the consumer. The
buffer limits pending storage by dropping values. It doesn't
supply backpressure. If every record matters, arrange for the
source to wait for demand or use an API with a suspending send.

Finish the stream on completion. Handle `.terminated` from `yield`
and use `onTermination` to unregister callbacks or cancel upstream
work. A consumer leaving a loop early may still hold the stream.
Give long-lived subscriptions an explicit cancellation path.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Adapting a single callback

`Callback.swift`

```swift
func lookup(_ reply: @escaping @Sendable (Int) -> Void) {
    reply(42)
}

func answer() async -> Int {
    await withCheckedContinuation { continuation in
        lookup { value in
            continuation.resume(returning: value)
        }
    }
}

print(await answer()) // => 42
```

The callback here replies immediately. The same bridge works
when the reply arrives later. Resume a checked continuation
**exactly once** on every path. A second resume traps. Missing
the reply leaves a suspended task. For a fallible operation use
`withCheckedThrowingContinuation`. Cancellation also needs a plan
to stop the source and resolve the pending continuation once.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [34. Actors and Sendable](./34-actors-and-sendable.md) · [Contents](./README.md#contents) · [36. Modules and access control](./36-modules-and-access-control.md) →
