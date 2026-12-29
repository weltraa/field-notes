<a id="readme-top"></a>

## Arrays and slices

An **array** keeps elements of one type in order. Two entries can
have the same value and still occupy different positions.

### Creating and changing an array

`Stops.swift`

```swift
var stops: [String] = []
stops.append("lake")
stops.append(contentsOf: ["mill", "lake"])
stops.insert("farm", at: 1)
print(stops.joined(separator: ", ")) // => lake, farm, mill, lake

stops[1] = "barn"
print(stops.remove(at: 2)) // => mill
print(stops.popLast() ?? "empty") // => lake
print(stops) // => ["lake", "barn"]
```

`[String]` is shorthand for `Array<String>`. We can also write
`var stops = [String]()`. Use `Array(repeating: 0, count: 10)`
for ten zeros. Repeating one [class instance](./15-structures-and-classes.md#sharing-an-instance)
stores ten references to that same instance.

| Operation | Work for an array with unique storage |
|---|---|
| `isEmpty`, `count`, valid subscript | Constant time |
| `append(_:)` | Amortized constant time across a series of appends |
| `popLast()` | Constant time, returns `nil` if empty |
| `insert(_:at:)`, `remove(at:)` | May shift all later elements |
| `firstIndex(of:)` | Up to one comparison per element |

These costs assume constant-time element operations. A write to
[shared storage](./28-copy-on-write.md) can also require copying the elements.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Indices and bounds

`Positions.swift`

```swift
var scores = [2, 4, 6]
for index in scores.indices {
    scores[index] *= 2
}

let index = 3
if scores.indices.contains(index) {
    print(scores[index])
} else {
    print("No score") // => No score
}
print(scores.first ?? 0, scores.last ?? 0) // => 4 12
```

A valid array index lies in `0..<scores.count`. The subscript traps
outside that range. `first` and `last` are optionals. Recompute
indices after insertions and removals. To filter in place use
`scores.removeAll { $0 < 5 }` instead of removing as we walk.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Working with a slice

`Suffix.swift`

```swift
let readings = [10, 11, 12, 13]
let tail = readings.dropFirst(2)
print(tail.startIndex, tail.endIndex) // => 2 4
for (offset, value) in tail.enumerated() {
    print(offset, value)
    // => 0 12
    // => 1 13
}
print(tail[tail.startIndex]) // => 12
print(Array(tail)[0]) // => 12
```

The offset from `enumerated()` counts iterations starting at zero.
Use `tail.indices` to subscript the slice. `prefix`, `suffix` and
`dropFirst` also handle a request larger than the input.

<details>
<summary><strong>Under the hood</strong> · What does a slice keep alive?</summary>

The standard library can give an `ArraySlice` a view into the
array's buffer in constant time. A small slice can therefore keep
a large allocation alive, including elements outside the slice.

Convert it to an `Array` for independent long-term storage or
zero-based indexing. Keep the slice for a short scan. Changing a
slice variable preserves the original array's value.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [7. Strings and Unicode](./7-strings-and-unicode.md) · [Contents](./README.md#contents) · [9. Sets and dictionaries](./9-sets-and-dictionaries.md) →
