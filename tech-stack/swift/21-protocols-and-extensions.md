<a id="readme-top"></a>

## Protocols and extensions

Two kinds of report need a heading. They have different fields,
so we'll ask each for just the behavior the formatter uses. A
**protocol** describes those requirements. A type adopts the
protocol by declaring **conformance**.

### Requirements and extensions

`HeadingsForReports.swift`

```swift
protocol Report {
    var title: String { get }
    func summary() -> String
}

extension Report {
    func summary() -> String { title }

    func heading() -> String {
        "[\(summary())]"
    }
}

struct Survey: Report {
    let title: String
}

struct Census {
    let title: String
    let count: Int
}

extension Census: Report {
    func summary() -> String { "\(title), \(count)" }
}

print(Survey(title: "Lake").heading()) // => [Lake]
print(Census(title: "Owls", count: 4).heading()) // => [Owls, 4]
```

A stored constant can meet `{ get }`. Use `{ get set }` for a
requirement the caller must be able to write. A `mutating func`
requirement permits conforming value types to update themselves.
Use `: AnyObject` on a protocol that needs reference identity.

An **extension** adds functionality to an existing type. It can
add methods, computed properties, subscripts, initializers and
conformances. It can't add stored instance properties or override
an existing implementation. Here the protocol extension supplies
a default implementation and builds another operation from it.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Which implementation runs

`Dispatch.swift`

```swift
protocol Label {
    func name() -> String
}

extension Label {
    func name() -> String { "plain" }
    func border() -> String { "thin" }
}

struct Stamp: Label {
    func name() -> String { "stamp" }
    func border() -> String { "thick" }
}

func describe<T: Label>(_ item: T) {
    print(item.name(), item.border())
}

let stamp = Stamp()
print(stamp.name(), stamp.border()) // => stamp thick
describe(stamp) // => stamp thin
```

`name` is a requirement. `Stamp` supplies its implementation.
`border` only appears in the extension. The [generic function](./22-generics-and-constraints.md)
knows only `T: Label` and selects the extension member. Declare
`border` in the protocol if conformers should customize that call.

<details>
<summary><strong>Under the hood</strong> · What does the conformance record?</summary>

The implementation of a requirement is called a **witness**.
Unspecialized generic code can find it through a witness table.
An extension-only helper has no such entry. The compiler may
specialize the generic function for `Stamp`, but it must preserve
the same choice for `border`.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Standard library protocols

`Routes.swift`

```swift
struct Route: Hashable, CustomStringConvertible {
    let number: Int
    var description: String { "R\(number)" }
}

let route = Route(number: 8)
print(route == Route(number: 8)) // => true
print(Set([route, route]).count) // => 1
print(route) // => R8
```

| Protocol | What should callers be able to do? |
|---|---|
| `Equatable` | Compare values with `==`. |
| `Hashable` | Use the value as a [key](./9-sets-and-dictionaries.md#keys-and-collisions). It refines `Equatable`. |
| `Comparable` | Order values consistently using `<` and equality. |
| `CustomStringConvertible` | Obtain a readable `description`. |
| `Identifiable` | Track an entity by a stable `id` over a documented scope. |

Swift can synthesize equality and hashing here from `number`.
They should reflect the meaning of equality in the domain. A route's
identity could stay constant even when its schedule changes.

This is one way to practice **protocol-oriented programming**.
Keep requirements small, supply shared algorithms in extensions
and let each type choose its representation. Avoid adding a
protocol for every concrete type without a use for the abstraction.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [20. Inheritance and type casting](./20-inheritance-and-type-casting.md) · [Contents](./README.md#contents) · [22. Generics and constraints](./22-generics-and-constraints.md) →
