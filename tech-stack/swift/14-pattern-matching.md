<a id="readme-top"></a>

## Pattern matching

A **pattern** describes the shape of a value. It can test a case,
bind parts of it to names and ignore the rest.

### Matching several conditions

`Position.swift`

```swift
func describe(_ point: (Int, Int)) -> String {
    switch point {
    case (0, 0):
        "origin"
    case (0, _), (_, 0):
        "axis"
    case (let x, let y) where x == y:
        "diagonal"
    case (-2...2, -2...2):
        "nearby"
    default:
        "far away"
    }
}

print(describe((0, 0))) // => origin
print(describe((0, 2))) // => axis
print(describe((-2, -2))) // => diagonal
print(describe((1, 2))) // => nearby
```

`(0, 0)` fits several cases. Swift takes the first match. The
underscore accepts a value without naming it. `case let (x, y)`
is another spelling of `case (let x, let y)`. A `where` clause
can inspect the names just bound. Provide a fallback for the
values that fail the condition.

| Pattern | What matches? |
|---|---|
| `let (x, y)` | A pair, introducing two constants |
| `(let x, 0)` | A pair whose second component is zero |
| `1...5` | An expression pattern covering the closed range |
| `.success(let value)` | The success case of a [`Result`](./26-error-handling-and-result.md#storing-a-result) |
| `let value?` | An optional containing a value |
| `let value as Int` | A value that [casts to `Int`](./20-inheritance-and-type-casting.md#checking-a-type) |

Alternatives in one case must bind the same names with the same
types. A `where` after the last alternative applies only to that
alternative. Repeat the test if both need it.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Selecting one case

`Reading.swift`

```swift
enum Reading {
    case missing
    case sample(station: String, value: Int)
}

func alarm(for reading: Reading) -> String {
    guard case .sample(let station, let value) = reading else {
        return "Offline"
    }
    return value > 50 ? "Check \(station)" : "OK"
}

let latest = Reading.sample(station: "Pier", value: 61)
if case .sample(_, let value) = latest, value > 50 {
    print(value) // => 61
}
print(alarm(for: latest)) // => Check Pier
print(alarm(for: .missing)) // => Offline
```

Read `case pattern = value` from right to left. Try the pattern
against the value. Use `if case` when only a match needs work
and `guard case` when the remaining lines depend on the match.
Use `switch` when each outcome needs its own response.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Filtering a loop

`Gaps.swift`

```swift
let readings: [Int?] = [nil, 0, 3, nil, 5]
for case let value? in readings where value > 0 {
    print(value)
    // => 3
    // => 5
}
```

The `?` pattern unwraps each present element. The condition then
excludes zero. No intermediate array is needed.

<details>
<summary><strong>Under the hood</strong> · How does a range match a number?</summary>

For an expression pattern, Swift looks for a suitable `~=`
operator. `1...5 ~= 3` checks membership in the range. An
expression pattern using an ordinary equatable value can use
equality. Enum case patterns and tuple destructuring have their
own language rules.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [13. Enumerations](./13-enumerations.md) · [Contents](./README.md#contents) · [15. Structures and classes](./15-structures-and-classes.md) →
