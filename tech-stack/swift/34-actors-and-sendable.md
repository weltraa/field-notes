<a id="readme-top"></a>

## Actors and Sendable

Two tasks want the last seat. Even if checking the count and
decrementing it are individually safe, both callers might see
one seat. Give the actor one operation that does both.

### Isolating state

`Seats.swift`

```swift
actor Seats {
    private var remaining = 1

    func reserve() -> Bool {
        guard remaining > 0 else { return false }
        remaining -= 1
        return true
    }
}

func sell() async {
    let seats = Seats()
    async let first = seats.reserve()
    async let second = seats.reserve()
    let results = await [first, second]
    print(results.count { $0 }) // => 1
}

await sell()
```

An **actor** has reference identity. It serializes access to its
isolated state. Calls from another isolation domain can suspend.
Both tasks refer to the same seats. We don't know which succeeds,
but the check and decrement take place in one synchronous stretch
of actor-isolated code.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reentrancy and isolation

An actor can run another job while an isolated method is
suspended. This **reentrancy** matters even when the compiler
finds no data races.

`Refresh.swift`

```swift
actor Catalog {
    private var revision = 0
    private(set) var title = "Draft"

    func replace(with value: String) {
        revision += 1
        title = value
    }

    func refresh(using load: @Sendable () async -> String) async {
        let seen = revision
        let incoming = await load()
        guard seen == revision else { return }
        replace(with: incoming)
    }
}

let catalog = Catalog()
await catalog.refresh {
    await catalog.replace(with: "Edited")
    return "Old copy"
}
print(await catalog.title) // => Edited
```

The callback deliberately changes the catalog during the wait.
Checking the revision again prevents a stale response from
overwriting a newer edit. Another design is to reserve a resource
before suspending and restore it on failure.

| Spelling | Use it for |
|---|---|
| `actor` | A separate isolation domain per instance |
| `@MainActor` | Declarations that must share the main actor, such as a command's presentation state |
| `nonisolated` on a synchronous member | An operation that needs no access to isolated mutable state |
| `isolated` on an actor parameter | Work within that actor's isolation for the call |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Sending values

`Report.swift`

```swift
struct Report: Sendable {
    let readings: [Int]
}

func summarize(_ report: Report, using rule: @Sendable (Int) -> Bool) -> Int {
    report.readings.count(where: rule)
}

let limit = 5
let report = Report(readings: [1, 5, 6])
print(summarize(report) { $0 >= limit }) // => 2
```

- `Sendable` says a value can safely cross isolation domains.
  A value type with sendable stored values is a natural fit.
  Actors are sendable. A checked sendable class can be `final`
  with immutable, sendable stored properties.
- `@Sendable` constrains a function value and its captures. Use
  an immutable capture like `[limit]` for a snapshot of a local
  `var`. Capturing a mutable class reference by value still
  shares the object.
- `sending` describes a transfer at a boundary. The compiler may
  allow a disconnected non-sendable value to cross when the source
  can no longer race through any alias. [`consuming`](./30-ownership-and-noncopyable-types.md) alone
  doesn't establish that isolation guarantee.

`TransferNote.swift`

```swift
final class Note {
    var text = ""
}

actor Inbox {
    private var latest: Note?

    func accept(_ note: sending Note) {
        latest = note
    }

    func subject() -> String { latest?.text ?? "Empty" }
}

func deliver(to inbox: Inbox) async {
    let note = Note()
    note.text = "Hello"
    await inbox.accept(note)
    // note.text = "Changed" // Error. Access after sending.
}

let inbox = Inbox()
await deliver(to: inbox)
print(await inbox.subject()) // => Hello
```

The local `Note` is mutable and doesn't conform to `Sendable`.
Once the inbox can use it, the sending function must give up
access through `note` and any aliases. Sending an immutable
`String` would be simpler if only the text mattered.

<details>
<summary><strong>Under the hood</strong> · Does conformance add a lock?</summary>

`Sendable` is a marker protocol. The compiler checks the contract.
Synchronization comes from the design. `@unchecked Sendable` puts
the proof on the author. A stored lock is useful only if every
access follows the locking rules. Prefer checked conformance or
actor isolation when they express the intended behavior.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [33. Structured concurrency](./33-structured-concurrency.md) · [Contents](./README.md#contents) · [35. Asynchronous sequences](./35-asynchronous-sequences.md) →
