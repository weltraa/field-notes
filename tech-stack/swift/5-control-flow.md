<a id="readme-top"></a>

## Control flow

A condition has to produce a `Bool`. An empty string, a zero
count and a missing reading each need a test of their own.

### Choosing a branch

`Admission.swift`

```swift
func admission(for age: Int) -> String {
    guard age >= 0 else { return "Invalid age" }
    let rate = if age < 12 { "child" } else { "standard" }
    return "Use the \(rate) rate"
}

print(admission(for: 8)) // => Use the child rate
print(admission(for: -1)) // => Invalid age
```

- Use `if` to do something conditionally. Add `else if` for
  another test and `else` for the remaining cases.
- Use `guard` to state what must hold for the next lines to make
  sense. Its `else` block must leave the enclosing scope, for
  example with `return`, `continue` or `throw`.
- Use `if` as an expression when each path supplies a value.
  Include an `else` and give the branches compatible types.

Write `if name.isEmpty` to test a string and `if count > 0` to
test a count. For a missing value, use [optional binding](./6-optionals.md#optional-binding).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Selecting a case

`Postage.swift`

```swift
func rate(forGrams grams: Int) -> String {
    switch grams {
    case ...0: "invalid"
    case 1...50: "letter"
    case 51...500: "large letter"
    default: "parcel"
    }
}

print(rate(forGrams: 50)) // => letter
print(rate(forGrams: 51)) // => large letter
```

A `switch` must cover every possibility. Here we use it as the
function's single expression, so Swift returns its value. In a
`switch` statement a case can contain several statements. Control
leaves the switch at the end of the matching case.

Put the most specific [patterns](./14-pattern-matching.md) first. A comma between
patterns gives a case several alternatives. `fallthrough` in a
statement runs the next case body without testing its pattern.
Usually we can group the alternatives instead.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Loops and early exits

`Samples.swift`

```swift
let samples = [4, -1, 7, 0, 3]
var total = 0

for sample in samples {
    if sample == 0 { break }
    guard sample > 0 else { continue }
    total += sample
}

print(total) // => 11
print(Array(stride(from: 6, through: 0, by: -2))) // => [6, 4, 2, 0]
```

The negative reading skips one iteration. Zero ends the loop, so
we never add the final three.

| Form | When to use it |
|---|---|
| `for item in items` | Visit each element. Use `_` when only the repetition matters. |
| `for item in items where item > 0` | Visit just the elements that pass a test. |
| `while condition` | Check before each trip through the body. |
| `repeat { ... } while condition` | Run the body at least once. |
| `stride(from:to:by:)` | Advance by a step, excluding the endpoint. Use `through:` to allow it. |
| `break outer` | Leave a loop labeled `outer:` from a nested loop. |

**Why use `0..<count`?** At zero the half-open range is empty.
`0...count - 1` would have a lower bound greater than its upper
bound and trap. For actual collection positions, use
[`indices`](./8-arrays-and-slices.md#indices-and-bounds).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [4. Operators and expressions](./4-operators-and-expressions.md) · [Contents](./README.md#contents) · [6. Optionals](./6-optionals.md) →
