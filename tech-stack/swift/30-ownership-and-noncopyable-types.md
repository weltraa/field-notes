<a id="readme-top"></a>

## Ownership and noncopyable types

We can inspect a ticket many times, but we want to redeem it
only once. If copying the ticket would also copy the right to
redeem it, we need to control **ownership**.

### Borrowing and consuming

| Parameter | What can the function do? | What does the caller keep? |
|---|---|---|
| `borrowing T` | Read a value temporarily. | The original value |
| `inout T` | Update a value through [exclusive access](./29-memory-safety-and-exclusive-access.md). | The updated value |
| `consuming T` | Take ownership, store it, return it or let it be destroyed. | A copy can remain if `T` is copyable. |

For ordinary copyable arguments, start with an unmarked parameter.
Swift can choose an efficient passing convention. Use explicit
ownership when the contract requires it or profiling justifies
controlling copies.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### A single owner

`Ticket.swift`

```swift
struct Ticket: ~Copyable {
    let number: Int

    consuming func redeem() -> String {
        "Admit \(number)"
    }
}

func inspect(_ ticket: borrowing Ticket) -> Int {
    ticket.number
}

func visit() {
    let ticket = Ticket(number: 42)
    print(inspect(ticket)) // => 42
    print(inspect(ticket)) // => 42
    print(ticket.redeem()) // => Admit 42
    // print(inspect(ticket)) // Error. The ticket was consumed.
}

visit()
```

`~Copyable` suppresses the usual `Copyable` requirement. This
structure can't be implicitly duplicated. The two loans end when
`inspect` returns. The method consumes `self`, so another read of
that local would be an error. A `var` could be initialized with a
fresh ticket before its next use.

This rule applies to a particular value. It can't prevent a second
call to `Ticket(number: 42)`. A real issuer must also control
construction and track redemptions across processes.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Making a transfer explicit

`Handoff.swift`

```swift
func duplicate(_ text: borrowing String) -> String {
    copy text
}

func passAlong<T: ~Copyable>(_ value: consuming T) -> T {
    value
}

func ship() {
    let label = String("North")
    let spare = duplicate(label)
    let sent = passAlong(consume label)
    print(spare, sent) // => North North
}

ship()
```

`copy` asks for an owned copy of a copyable value borrowed from
the caller. `consume` ends this local binding's current value,
even for a copyable type. A consuming call alone can make an
implicit copy of an ordinary value that's still needed later.

`T: ~Copyable` accepts **both** kinds of type. A plain `<T>`
would normally require `Copyable`. State the ownership convention
on a parameter whose type might be noncopyable.

<details>
<summary><strong>Under the hood</strong> · Does transferring ownership move bytes?</summary>

A transfer changes who is responsible for the value. The compiler
can reuse storage or move a representation. Copying a `String`
can still share its [buffer](./28-copy-on-write.md). Consuming a class reference
transfers that reference and leaves other strong owners intact.

A noncopyable structure can declare `deinit` to release a resource
when destroyed. Moving it to a new owner transfers that cleanup
responsibility. Use explicit operations for cleanup that can fail.

</details>

See Swift Evolution on [parameter ownership](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0377-parameter-ownership-modifiers.md)
and [noncopyable generics](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0427-noncopyable-generics.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [29. Memory safety and exclusive access](./29-memory-safety-and-exclusive-access.md) · [Contents](./README.md#contents) · [31. Buffers and spans](./31-buffers-and-spans.md) →
