<a id="readme-top"></a>

## Enumerations

A parcel can be waiting, on the road or delivered. Three Boolean
properties would let us say all three at once. An **enumeration**
gives us one value that describes the current state.

### Cases and associated values

`Parcel.swift`

```swift
enum Delivery {
    case waiting
    case traveling(trackingID: String)
    case delivered(to: String, hour: Int)
}

func status(_ delivery: Delivery) -> String {
    switch delivery {
    case .waiting:
        "Waiting"
    case .traveling(let id):
        "Track \(id)"
    case .delivered(let name, let hour):
        "Left with \(name) at \(hour):00"
    }
}

let parcel: Delivery = .delivered(to: "Ada", hour: 14)
print(status(parcel)) // => Left with Ada at 14:00
print(status(.traveling(trackingID: "B2"))) // => Track B2
```

Each case can carry **associated values** of its own. Two parcels
can be traveling with different tracking IDs. A waiting parcel
needs no placeholder ID. The expected type lets us omit `Delivery`
before the dot.

Leave out `default` for a closed set of cases. If we add `.returned`,
the compiler points out each switch that still needs a decision.
For [nonfrozen enums](./36-modules-and-access-control.md#evolving-a-library) in a library we may
need to handle cases we haven't seen yet.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Raw values and iteration

`Priority.swift`

```swift
enum Priority: Int, CaseIterable {
    case low = 1
    case normal
    case high
}

print(Priority.high.rawValue) // => 3
print(Priority(rawValue: 8) == nil) // => true
print(Priority.allCases.map(\.rawValue)) // => [1, 2, 3]
```

A **raw value** is a fixed, unique value for a case. The integer
sequence continues from the previous value. For `String`, an
omitted value uses the case name. `init(rawValue:)` is failable.
Write each value explicitly for a persistent format so that
renaming or reordering cases doesn't change the stored codes.

Swift can synthesize `allCases` for a simple `CaseIterable` enum
without associated values or availability restrictions.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Recursive cases

`Sum.swift`

```swift
enum Expression {
    case number(Int)
    indirect case add(Expression, Expression)

    var value: Int {
        switch self {
        case .number(let n): n
        case .add(let left, let right): left.value + right.value
        }
    }
}

let sum = Expression.add(.number(2), .add(.number(3), .number(4)))
print(sum.value) // => 9
```

A [computed property](./16-properties-and-methods.md) can inspect the current case with
`switch self`. Each addition asks its two children for a value.
For deeply nested input, consider an explicit stack to avoid
exhausting the call stack.

<details>
<summary><strong>Under the hood</strong> · How much space does a case take?</summary>

A recursive value stored entirely inside itself would require
unbounded space. `indirect` lets Swift store the payload through
indirection, which can cost a heap allocation and a pointer load.

Other enums can often store the largest payload and enough
information to identify the case. Spare bit patterns can reduce
the space needed for the discriminator. Avoid deriving a file
format from the in-memory layout.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [12. Functional programming](./12-functional-programming.md) · [Contents](./README.md#contents) · [14. Pattern matching](./14-pattern-matching.md) →
