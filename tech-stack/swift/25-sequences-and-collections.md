<a id="readme-top"></a>

## Sequences and collections

A stream of incoming records and a stored array can both supply
one record at a time. Only one of them promises that we can go back
and visit the same records again.

### Choosing a protocol

| Requirement | What can the algorithm assume? |
|---|---|
| `Sequence` | An iterator can supply successive elements. One pass may exhaust the source. |
| `Collection` | Repeatable traversal and positions we can subscript |
| `BidirectionalCollection` | Also move to the preceding index. |
| `RandomAccessCollection` | Compute index distances and offsets in constant time. |
| `MutableCollection` | Replace elements in place without changing the shape. |
| `RangeReplaceableCollection` | Replace a subrange with a different number of elements. |

Require the least that lets the algorithm meet its contract.
For a single pass, use `Sequence`. For a second pass over a
one-shot source, collect it first if it fits in memory. A
`Collection` can have a linear-time `count`. Use `isEmpty` when
we only need to know whether it has elements.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Writing an iterator

`Countdown.swift`

```swift
struct Countdown: Sequence {
    let start: Int

    struct Iterator: IteratorProtocol {
        var remaining: Int

        mutating func next() -> Int? {
            guard remaining > 0 else { return nil }
            defer { remaining -= 1 }
            return remaining
        }
    }

    func makeIterator() -> Iterator {
        Iterator(remaining: start)
    }
}

let countdown = Countdown(start: 3)
var cursor = countdown.makeIterator()
print(cursor.next() ?? 0) // => 3
print(cursor.next() ?? 0) // => 2
print(Array(countdown)) // => [3, 2, 1]
```

Each iterator gets its own counter. `defer` decrements it after
the return value has been computed. Once `next()` returns `nil`,
later calls on that iterator must keep returning `nil`.

<details>
<summary><strong>Under the hood</strong> · What does a loop ask for?</summary>

For a `Sequence`, think of `for item in source` as creating an
iterator and repeatedly binding the result of `next()`. Swift can
optimize this down to a loop over storage.

Swift also supports [`Iterable`](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0516-borrowing-sequence.md)
for borrowing elements, including [noncopyable ones](./31-buffers-and-spans.md).
Where both protocols are available, an ordinary `for` loop prefers
`Sequence`. Don't infer an exact number of physical copies from
the spelling of the loop.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Building a collection

`Strip.swift`

```swift
struct Strip: Collection {
    let samples: [Int]
    var startIndex: Int { samples.startIndex }
    var endIndex: Int { samples.endIndex }

    func index(after i: Int) -> Int { samples.index(after: i) }

    subscript(i: Int) -> Int { samples[i] }
}

let strip = Strip(samples: [4, 2, 6])
print(strip.first ?? 0) // => 4
print(Array(strip.dropFirst())) // => [2, 6]
print(strip.firstIndex(of: 6) ?? -1) // => 2
```

The subscript supplies the element type. `endIndex` is the position
just past the last element. Never read it or advance it. An empty
strip has equal start and end indices. We get searching, slicing
and many other operations from protocol extensions.

The wrapper exposes only forward traversal in its contract. Its
array happens to support random access. Promise that capability
only when all required operations have the specified complexity.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [24. Opaque types and existentials](./24-opaque-types-and-existentials.md) · [Contents](./README.md#contents) · [26. Error handling and Result](./26-error-handling-and-result.md) →
