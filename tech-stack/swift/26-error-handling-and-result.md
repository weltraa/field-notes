<a id="readme-top"></a>

## Error handling and Result

When a lookup misses, `nil` might tell us enough. When a field
fails validation, the caller may need to distinguish a spelling
mistake from a number outside the permitted range.

### Throwing and catching

`Port.swift`

```swift
enum PortError: Error {
    case invalidNumber
    case outOfRange
}

func port(from text: String) throws(PortError) -> UInt16 {
    guard let number = Int(text) else { throw .invalidNumber }
    guard number > 0, let port = UInt16(exactly: number) else {
        throw .outOfRange
    }
    return port
}

for field in ["8080", "zero", "70000"] {
    do {
        let value = try port(from: field)
        print(value) // => 8080
    } catch PortError.invalidNumber {
        print("Enter a number") // => Enter a number
    } catch {
        print("Use 1 through 65535") // => Use 1 through 65535
    }
}
```

`throw` leaves the current path. `try` marks a call that may
throw. Enclose it in `do` with matching `catch` clauses or let
the error propagate from a throwing function. A plain `catch`
binds the error to `error`.

| Form | Use it when |
|---|---|
| `throws` | Several error types may escape. Equivalent to `throws(any Error)`. |
| `throws(PortError)` | A specific failure type is part of the contract. |
| `rethrows` | A higher-order function can throw only because a throwing callback does. |
| `try?` | All failures can mean absence. It doesn't nest an already optional result. |
| `try!` | Failure would be a programming error. It traps if the call throws. |

Adding another source of errors to a function with
[typed throws](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0413-typed-throws.md) may require
translating errors or changing the signature. Prefer plain `throws`
when clients don't need a closed failure type.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Cleaning up on exit

`Cleanup.swift`

```swift
enum JobError: Error { case missing }

func run(_ input: String?) throws {
    defer { print("Done") }
    guard let input else { throw JobError.missing }
    defer { print("Saved \(input)") }
    print("Read \(input)")
}

do {
    try run("A")
    // => Read A
    // => Saved A
    // => Done
    try run(nil)
    // => Done
} catch {
    print("Missing input") // => Missing input
}
```

Register cleanup immediately after acquiring a resource. On normal
scope exit, a return or a thrown error, reached `defer` blocks run
in reverse order. The second call never reaches the inner
registration. A fatal trap doesn't offer this cleanup guarantee.
For asynchronous cleanup see [`async` and `await`](./32-async-and-await.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Storing a result

`Quantities.swift`

```swift
enum QuantityError: Error { case missing, negative }

func validate(_ value: Int) -> Result<Int, QuantityError> {
    value < 0 ? .failure(.negative) : .success(value)
}

let orders: [Result<Int, QuantityError>] = [
    .success(4), .success(-2), .failure(.missing),
]

for order in orders {
    let bill = order.flatMap(validate).map { $0 * 3 }
    switch bill {
    case .success(let cost): print(cost) // => 12
    case .failure(.negative): print("Invalid") // => Invalid
    case .failure(.missing): print("Missing") // => Missing
    }
}
```

The second order fails validation. The third already failed, so
it skips both closures. Use `Result<Success, Failure>` for an outcome we need to retain,
queue or send to a callback. `map` transforms a success,
`flatMap` chains another operation that returns a result and
`mapError` translates the failure. `try bill.get()` returns the
success or throws the stored error.

<details>
<summary><strong>Under the hood</strong> · Does throwing undo earlier writes?</summary>

Changes made before a throw stay visible. For an all-or-nothing
update, validate inputs and build a candidate value locally, then
assign it once. A [copied reference](./15-structures-and-classes.md#references-inside-a-value)
can still point to shared mutable state. External writes may need
a transaction or an explicit recovery operation.

</details>

Use `assert` for debug checks and `precondition` for caller
obligations checked in ordinary release builds too. Keep required
side effects out of both. Handle invalid external input explicitly.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [25. Sequences and collections](./25-sequences-and-collections.md) · [Contents](./README.md#contents) · [27. Automatic reference counting](./27-automatic-reference-counting.md) →
