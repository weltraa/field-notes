<a id="readme-top"></a>

## API design

Before writing a method body, write two calls. Can we tell what
will change? Can we tell what comes back? The
[Swift API Design Guidelines](https://www.swift.org/documentation/api-design-guidelines/)
put the reader of those calls first.

### Reading a call

| At the call site | What the name tells us |
|---|---|
| `notebook.pagesNeeded(for: 17)` | The result tells us how many pages we'll need. |
| `queue.remove(at: 2)` | Two is a position. |
| `queue.removeAll { $0 == 2 }` | Two is the value we're looking for. |
| `order.isEmpty`, `report.hasWarnings` | A Boolean reads like a statement we can test. |
| `catalog.contains(book)` | The direct object needs no extra label. |
| `distance(from: origin, to: station)` | The labels distinguish two arguments of the same type. |

Use `UpperCamelCase` for types and protocols and `lowerCamelCase`
for values, methods and enum cases. Keep familiar acronyms together,
as in `URLParser` and `fileURL`. Give protocols that describe a
role noun names such as `Collection`. Name capabilities after the
operation they support, as in `Equatable` or `Sendable`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Naming a pair of operations

`Playlist.swift`

```swift
struct Playlist {
    private(set) var tracks: [String]

    init(_ tracks: [String]) {
        self.tracks = tracks
    }

    /// Reverses the playback order.
    ///
    /// - Complexity: O(n), where n is the number of tracks.
    mutating func reverse() {
        tracks.reverse()
    }

    /// Returns a playlist in the opposite playback order.
    func reversed() -> Self {
        var result = self
        result.reverse()
        return result
    }
}

var list = Playlist(["Intro", "Finale"])
let other = list.reversed()
print(list.tracks) // => ["Intro", "Finale"]
print(other.tracks) // => ["Finale", "Intro"]
list.reverse()
print(list.tracks == other.tracks) // => true
```

For a verb, use the imperative for the mutation and a form such
as `reversed` or `appending` for the returned value. With a noun,
use a pair like `union` and `formUnion`. One implementation here
defines the ordering rule for both calls.

<details>
<summary><strong>Under the hood</strong> · Does the shorter call cost less?</summary>

`list.reverse()` can reorder uniquely owned elements in place.
`list.reversed()` must preserve the original value, which can
force a [buffer copy](./28-copy-on-write.md). Conversely the standard library's
`Array.reversed()` can return a view. Look at the result type
and documented complexity before assuming a new array was built.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Documenting the contract

A useful documentation comment starts with what the caller gets.
Include units, boundary cases, effects and nonobvious costs. Use
the type system to remove choices that would make no sense.

`RangeCheck.swift`

```swift
/// Returns the first reading outside the inclusive limits.
///
/// Returns nil if every reading fits, including for an empty input.
/// - Complexity: O(n) in the number of readings.
func firstOutlier(
    in readings: some Sequence<Int>,
    limits: ClosedRange<Int> = 0...100
) -> Int? {
    readings.first { !limits.contains($0) }
}

print(firstOutlier(in: [0, 100]) == nil) // => true
print(firstOutlier(in: [5, 9, 12], limits: 2...8) ?? 0) // => 9
```

- A range keeps the endpoints together. A [sequence](./25-sequences-and-collections.md) allows
  a single pass. An [optional](./6-optionals.md) represents a normal miss.
- Use a default when omission has a clear meaning. Prefer an enum
  over a Boolean flag whose meaning we would have to look up.
- Document a property's cost if reading it takes more than constant
  time. Make an expensive action easy to spot at the call site.
- Test the [public contract](./37-swift-package-manager-and-testing.md#testing-the-contract) with empty
  input, both endpoints and two outliers in different positions.
  A caller asking for the first outlier cares about order.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [38. Macros](./38-macros.md) · [Contents](./README.md#contents) · [40. Performance](./40-performance.md) →
