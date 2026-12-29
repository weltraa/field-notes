<a id="readme-top"></a>

## Copy-on-write

Saving a copy of a large array sounds expensive. What if we only
read the two copies? **Copy-on-write** (CoW) lets the standard
library share storage until a change requires separation.

### Observing independent values

`History.swift`

```swift
let saved = [3, 5, 8]
var current = saved
current[0] = 1
current.append(13)
print(saved) // => [3, 5, 8]
print(current) // => [1, 5, 8, 13]
```

The independent results are part of the array's contract. The
way the library avoids copying unchanged data is an implementation
strategy. `String`, `Dictionary` and `Set` also use CoW storage
where appropriate. A structure doesn't automatically acquire CoW
for a class reference we put inside it.

| Operation | Typical cost for a native array |
|---|---|
| Assign an array | Copy a small representation and share a buffer. |
| Read an element | Index the buffer. No separation needed. |
| Replace an element in unique storage | Update it in place. |
| First write with another live copy | May allocate and copy all `n` elements. |
| Append at capacity | May allocate a larger buffer and move or copy elements, even with one owner. |

Copying an array of objects copies [references](./15-structures-and-classes.md#references-inside-a-value).
Changing an object's property can therefore be visible through
both arrays. Replacing the array element is a different operation.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Building a value around shared storage

`Journal.swift`

```swift
struct Journal {
    private final class Storage {
        var text: String
        init(_ text: String) { self.text = text }
    }

    private var storage = Storage("")
    var text: String { storage.text }

    mutating func append(_ line: String) {
        if !isKnownUniquelyReferenced(&storage) {
            storage = Storage(storage.text)
        }
        storage.text.append(line)
    }
}

var draft = Journal()
draft.append("A")
let saved = draft
draft.append("B")
print(saved.text, draft.text) // => A AB
```

The copy of `Journal` starts with another reference to the same
storage. We check uniqueness **before every mutation**. If we
can't establish it, we create a private copy. Keep the storage
private so a caller can't change it behind our back.

<details>
<summary><strong>Under the hood</strong> · Is that uniqueness check a lock?</summary>

[`isKnownUniquelyReferenced`](https://developer.apple.com/documentation/swift/isknownuniquelyreferenced%28_%3A%29-98zpp)
checks strong ownership conservatively. A false result is a reason
to copy even when we suspect there's only one owner. It doesn't
protect concurrent reads and writes to the same variable. Use
[isolation](./34-actors-and-sendable.md) to coordinate access.

This example illustrates the mechanism. A real journal containing
only a `String` needs no extra class. The string already manages
its storage. Our wrapper adds a separate allocation and ARC work.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Keeping copies inexpensive

- Use `reserveCapacity(_:)` once when we have a useful estimate.
  Repeatedly reserving exactly one extra element can interfere
  with geometric growth.
- Keeping a snapshot before each append can force a copy on
  each iteration. For `n` growing snapshots the total number of
  copied elements can be quadratic. Store changes or take fewer
  snapshots if the history allows it.
- A long-lived [slice](./8-arrays-and-slices.md#working-with-a-slice) can also keep a
  buffer shared. Consider [`UniqueArray`](./31-buffers-and-spans.md) if the design
  requires one owner and no snapshots.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [27. Automatic reference counting](./27-automatic-reference-counting.md) · [Contents](./README.md#contents) · [29. Memory safety and exclusive access](./29-memory-safety-and-exclusive-access.md) →
