<a id="readme-top"></a>

## Initialization

An **initializer** establishes the first valid state of a value
or object. Every stored property needs a value by the time
initialization succeeds.

### Defaults and memberwise initialization

`Coordinate.swift`

```swift
struct Coordinate {
    var row = 0
    var column = 0
}

extension Coordinate {
    init(diagonal index: Int) {
        self.init(row: index, column: index)
    }
}

let origin = Coordinate()
let left = Coordinate(row: 3)
let point = Coordinate(diagonal: 5)
print(origin.row, left.column, point.column) // => 0 0 5
```

The structure gets a default initializer because its properties
have defaults. It also gets a **memberwise initializer** with an
argument for each of these variables. We can omit defaulted
arguments. A stored `let` with an initial value is already fixed.

Declaring a custom initializer inside the structure would suppress
these synthesized initializers. Put an extra initializer in an
[extension](./21-protocols-and-extensions.md) to preserve them. Write an explicit `public init`
for clients of another module.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Rejecting invalid input

`Month.swift`

```swift
struct Month {
    let number: Int

    init?(_ number: Int) {
        guard (1...12).contains(number) else { return nil }
        self.number = number
    }
}

if let month = Month(5) {
    print(month.number) // => 5
}
print(Month(13) == nil) // => true
```

| Form | When to use it |
|---|---|
| `init(...)` | Every supported input yields a value. |
| `init?(...)` | Failure is expected and absence is enough. |
| `init(...) throws` | The caller needs a [reason for failure](./26-error-handling-and-result.md). |
| `init(...) async throws` | Construction must wait for a fallible asynchronous operation. |

Here we deliberately put the initializer inside `Month`. A
synthesized `Month(number: 13)` would bypass our range check.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Class initialization

`Pass.swift`

```swift
class Pass {
    let owner: String

    init(owner: String) {
        self.owner = owner
    }
}

final class DayPass: Pass {
    let day: Int

    init(owner: String, day: Int) {
        self.day = day
        super.init(owner: owner)
    }

    convenience init(day: Int) {
        self.init(owner: "Guest", day: day)
    }
}

let pass = DayPass(day: 4)
print(pass.owner, pass.day) // => Guest 4
```

A **designated initializer** initializes the properties introduced
by its class and delegates up to a designated initializer of its
immediate superclass. A **convenience initializer** delegates across
to another initializer on the same class. That chain must reach
a designated initializer.

<details>
<summary><strong>Under the hood</strong> · Why assign the day before calling the superclass?</summary>

In the first phase, each class initializes its own stored properties
on the way up the chain. We can't call an instance method, read an
instance property or pass `self` to other code until that phase
finishes. A partially initialized object would be visible to it.

In the second phase the initializers can customize the instance
on the way back down. Change inherited writable properties after
`super.init` returns.

</details>

Use `override` when matching a superclass's designated initializer.
A `required init` must be available in each subclass, either
inherited or implemented. Repeat `required` on an implementation
of that requirement. For cleanup of class instances see [`deinit`](./27-automatic-reference-counting.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [16. Properties and methods](./16-properties-and-methods.md) · [Contents](./README.md#contents) · [18. Subscripts and key paths](./18-subscripts-and-key-paths.md) →
