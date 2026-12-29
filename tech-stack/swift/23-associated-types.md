<a id="readme-top"></a>

## Associated types

A source of names produces strings. A source of scores produces
integers. How can a protocol describe the result if the conforming
type gets to choose it?

### Letting the conformer choose

`Sources.swift`

```swift
protocol Source {
    associatedtype Output
    func read() -> Output
}

struct Name: Source {
    func read() -> String { "Ada" }
}

struct Score: Source {
    typealias Output = Int
    func read() -> Output { 42 }
}

func sample<S: Source>(_ source: S) -> S.Output {
    source.read()
}

print(sample(Name()).uppercased()) // => ADA
print(sample(Score()) + 1) // => 43
```

`Output` names a type that belongs to a conformance. Swift infers
`Name.Output` from the return type of `read()`. For `Score` we've
spelled out the same relationship with `typealias`. Each type has
one choice of `Output` for this protocol.

| Name | Who supplies the type? |
|---|---|
| `S` in `sample<S: Source>` | The caller, usually through inference |
| `S.Output` | The conformance of `S` to `Source` |
| `Self` in a protocol | The particular conforming type |

A requirement such as `func merged(with other: Self) -> Self`
relates the argument and the result to the receiver itself.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Connecting two conformances

`Transfer.swift`

```swift
func appendAll<S: Sequence, C: RangeReplaceableCollection>(
    _ source: S, to destination: inout C
) where S.Element == C.Element {
    destination.append(contentsOf: source)
}

var numbers = [1, 2]
appendAll(3...5, to: &numbers)
print(numbers) // => [1, 2, 3, 4, 5]
```

The range and the array are different types. Only their elements
need to agree. `Sequence` supplies iteration. The destination must
also support adding elements. See [collection protocols](./25-sequences-and-collections.md)
for a guide to choosing requirements.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Primary associated types

`FirstLine.swift`

```swift
protocol Reader<Item> {
    associatedtype Item
    func first() -> Item?
}

struct Lines: Reader {
    let text: [String]
    func first() -> String? { text.first }
}

func heading(from reader: some Reader<String>) -> String {
    reader.first() ?? "Untitled"
}

print(heading(from: Lines(text: ["North", "South"]))) // => North
print(heading(from: Lines(text: []))) // => Untitled
```

The angle brackets on `Reader<Item>` identify `Item` as a
**primary associated type**. We still declare it in the body.
`some Reader<String>` accepts a reader whose `Item` equals
`String`. Similarly, `some Collection<Int>` says which elements
we read while leaving the collection type open.

<details>
<summary><strong>Under the hood</strong> · Why keep the element type visible?</summary>

If all we know is `any Reader`, a successful read could give us
any of several unrelated types. We can't promise string operations
on that result. `any Reader<String>` keeps the equality constraint
even when we [hide the reader's type](./24-opaque-types-and-existentials.md). It also makes
requirements that take an `Item` as input useful through that
interface.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [22. Generics and constraints](./22-generics-and-constraints.md) · [Contents](./README.md#contents) · [24. Opaque types and existentials](./24-opaque-types-and-existentials.md) →
