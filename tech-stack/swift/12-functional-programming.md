<a id="readme-top"></a>

## Functional programming

We have a list of strings from a rain gauge. Which readings are
valid and how much rain did we collect? Each step can be a small
function that takes a value and returns a value.

### Choosing a transformation

`Rainfall.swift`

```swift
let fields = ["3", "?", "0", "-1", "5"]
let readings = fields.compactMap { Int($0) }
let valid = readings.filter { $0 >= 0 }
let labels = valid.map { "\($0) mm" }

print(labels.joined(separator: ", ")) // => 3 mm, 0 mm, 5 mm
print(valid.reduce(0, +)) // => 8
print([[3, 0], [5]].flatMap { $0 }) // => [3, 0, 5]
```

| Operation | What do we want? |
|---|---|
| `map` | One transformed value per input |
| `compactMap` | Only the non-`nil` results |
| `flatMap` | The elements from each returned sequence, joined in order |
| `filter` | The original elements that pass a test |
| `reduce` | One result, starting with an initial value |
| `first(where:)`, `contains(where:)` | A match or a yes/no answer as soon as we can decide |
| `allSatisfy` | Whether every element passes, including `true` for an empty input |

Discarding a bad field is a policy decision. If a report must
account for every field, preserve the position and the
[reason for failure](./26-error-handling-and-result.md#storing-a-result).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Building a result

`Frequencies.swift`

```swift
let words = ["bee", "ant", "bee"]
let counts = words.reduce(into: [String: Int]()) { result, word in
    result[word, default: 0] += 1
}
print(counts["bee"] ?? 0) // => 2
```

`reduce(into:)` passes the accumulator as an [`inout` argument](./10-functions-and-tuples.md#updating-an-argument).
We can update the same dictionary throughout. Building an array
with `reduce([]) { $0 + [$1] }` can repeatedly copy the entire
prefix. Use `map` or `append` when that's all we need.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Delaying the work

`Threshold.swift`

```swift
func atLeast(_ minimum: Int) -> (Int) -> Bool {
    { reading in reading >= minimum }
}

let readings = [1, 4, 6, 8]
let labels = readings.lazy
    .filter(atLeast(4))
    .map { "\($0) mm" }

print(labels.first ?? "Dry") // => 4 mm
print(Array(labels)) // => ["4 mm", "6 mm", "8 mm"]
```

`atLeast(4)` makes a predicate that remembers four. We can test
it separately or pass it to another algorithm.

<details>
<summary><strong>Under the hood</strong> · How many readings do we visit?</summary>

For `first`, the lazy view only needs to find the first match.
The eager versions of `filter` and `map` produce intermediate
arrays and process all their inputs. Optimizations may remove
some work if the observable behavior stays the same.

A lazy view holds its source and closures. It doesn't cache the
results. Making an array here starts another traversal. Store
that array if we need the transformed values repeatedly.

</details>

Keep the transformations free of observable effects when possible.
Use a `for` loop for output, early exits or a series of updates
whose order matters.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [11. Closures](./11-closures.md) · [Contents](./README.md#contents) · [13. Enumerations](./13-enumerations.md) →
