<a id="readme-top"></a>

## Opaque types and existentials

Sometimes the caller supplies a type. Sometimes a function picks
one and keeps its name private. Sometimes we want to put several
different types in the same array. The choice affects what code
can do with the result.

### Who chooses the type

| Declaration | Who chooses? | What survives? |
|---|---|---|
| `func f<T: P>(_ x: T) -> T` | Caller | The result has the input type. |
| `func f(_ x: some P)` | Caller | A generic parameter without a name in this signature |
| `func f() -> some P` | Implementation | One hidden concrete type for this declaration and its generic arguments |
| `var x: any P` | Each assignment | A value supporting the protocol's accessible operations |

Two parameters written `some P` are independent. Name the type
parameter `T` when both inputs must have the same type. A result
written `some P` is an **opaque result type**.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Hiding a result type

`Numbers.swift`

```swift
func evens(in range: ClosedRange<Int>) -> some Sequence<Int> {
    range.lazy.filter { $0.isMultiple(of: 2) }
}

func sum(_ values: some Sequence<Int>) -> Int {
    values.reduce(0, +)
}

print(Array(evens(in: 0...5))) // => [0, 2, 4]
print(sum(evens(in: 0...6))) // => 12
```

The caller knows the [element type](./23-associated-types.md) and can iterate. The
concrete lazy filter type stays private. The compiler checks
that ordinary return paths produce the same underlying type.
Returning an array for one input and a range for another would
fail that check. We can return one representation consistently,
model the alternatives with an enum or choose an existential.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Storing different types

`Labels.swift`

```swift
protocol Label {
    var text: String { get }
}

struct Count: Label {
    let value: Int
    var text: String { "\(value) items" }
}

struct Note: Label {
    let text: String
}

let labels: [any Label] = [Count(value: 3), Note(text: "Fragile")]
print(labels.map(\.text).joined(separator: ", ")) // => 3 items, Fragile

var selected: any Label? = labels.first
print(selected?.text ?? "None") // => 3 items
selected = nil
print(selected?.text ?? "None") // => None
```

An **existential** such as `any Label` can hold a value of any
conforming type. `any Label?` means an optional existential.
Use a [constrained existential](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0353-constrained-existential-types.md)
such as `any Collection<Int>` to allow different collections while
preserving the element type.

Swift can often open an existential for a generic call and use
the hidden type as its argument. Two independent `any Equatable`
values can contain different types. We can't directly compare
them with `==`, which requires matching operands.

<details>
<summary><strong>Under the hood</strong> · Does <code>any</code> allocate on every assignment?</summary>

A typical opaque existential container has an inline buffer, type
metadata and protocol witness information. Small values can fit
inline. Others can require a heap box. Class-bound representations
can be smaller. Calls through a witness may add indirection and
limit inlining. Optimization can remove some of these costs.

An opaque result preserves type identity and can enable
[specialization](./22-generics-and-constraints.md#conditional-extensions). It doesn't guarantee
a particular layout or a zero-cost call. Measure a hot path with
the concrete types and module boundaries the program actually uses.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [23. Associated types](./23-associated-types.md) · [Contents](./README.md#contents) · [25. Sequences and collections](./25-sequences-and-collections.md) →
