<a id="readme-top"></a>

## Sets and dictionaries

A guest list needs unique names. A tally needs a count for each
name. A `Set` answers the first question and a `Dictionary` the
second. Neither promises a particular iteration order.

### Working with sets

`Guests.swift`

```swift
var invited: Set = ["Ada", "Eve", "Ada"]
let present: Set = ["Ada", "Bo"]
print(invited.insert("Eve").inserted) // => false
print(invited.contains("Ada")) // => true
print(invited.intersection(present).sorted()) // => ["Ada"]
print(invited.subtracting(present).sorted()) // => ["Eve"]
print(invited.union(present).sorted()) // => ["Ada", "Bo", "Eve"]
```

Without context `["Ada", "Eve"]` is an array. `Set<String>`
states both the collection and the element type. Use
`symmetricDifference` for names in exactly one set. Use
`formUnion` to update an existing set and `union` to get a new one.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Looking up a key

`Visitors.swift`

```swift
var visits: [String: Int] = [:]
for name in ["Bo", "Ada", "Bo"] {
    visits[name, default: 0] += 1
}

print(visits["Bo"] ?? 0) // => 2
print(visits["Eve", default: 0]) // => 0
print(visits.count) // => 2
visits["Ada"] = nil
print(visits.keys.sorted()) // => ["Bo"]
```

| Operation | Result |
|---|---|
| `visits[key]` | An optional count |
| `visits[key, default: 0]` | The stored count or a fallback. Reading alone doesn't insert it. |
| `visits.updateValue(2, forKey: key)` | Replace or insert and return the old optional count. |
| `visits.removeValue(forKey: key)` | Remove and return the old value if present. |

The compound assignment writes the updated integer back. With a
class value, mutating a property on a newly created default object
can leave the key missing. Insert the object explicitly.

For `[String: Int?]`, assigning `nil` removes the key. Assigning
`.some(nil)` stores a present key with a missing count.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Keys and collisions

`Stations.swift`

```swift
struct Station: Hashable {
    let region: String
    let number: Int
}

let a = Station(region: "North", number: 1)
let reports = [(a, 2), (a, 5)]
let totals = Dictionary(reports, uniquingKeysWith: +)
print(totals[a] ?? 0) // => 7
```

`Dictionary(uniqueKeysWithValues:)` requires unique keys and traps
on duplicates. Here we supply a rule for combining two counts.
Use `Dictionary(grouping:by:)` to keep all records for each key.

<details>
<summary><strong>Under the hood</strong> · What happens when two hashes agree?</summary>

A hash helps the collection narrow down the search. It still
checks equality. Equal keys must feed the same components into
`Hasher` in the same order. Swift can synthesize both equality
and hashing for this record.

With well-distributed hashes, lookup takes an expected constant
number of probes. Collisions can increase the work to a linear
scan. Hashing a large key itself takes time. Never persist
`hashValue` or change the fields used for hashing while a reference
is serving as a key.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [8. Arrays and slices](./8-arrays-and-slices.md) · [Contents](./README.md#contents) · [10. Functions and tuples](./10-functions-and-tuples.md) →
