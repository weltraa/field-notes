<a id="readme-top"></a>

## Modules and access control

A **module** is a unit of compilation and a namespace. A library
can spread its implementation over many files and expose just a
few names to the program that imports it.

### Importing a module

`Observation.swift`

```swift
import Foundation

struct Observation: Codable {
    let species: String
    let count: Int
}

let data = Data(#"{"species":"heron","count":3}"#.utf8)
do {
    let bird = try JSONDecoder().decode(Observation.self, from: data)
    Swift::print(bird.species, bird.count) // => heron 3
} catch {
    print("Invalid observation")
}
```

`Foundation` provides `Data` and `JSONDecoder` on the desktop
platforms used by Swift. `Codable` combines `Encodable` and
`Decodable`. Swift can synthesize the conformance from these
properties. `Observation.self` is the type value that tells the
decoder which result we want.

| Syntax | Purpose |
|---|---|
| `import Foundation` | Make public declarations available in this file. |
| `import struct Foundation.Data` | Import just that structure by name. |
| `Swift::print` | Select a declaration in a particular module when names could conflict. |
| `#if canImport(Foundation)` | Conditionally compile code when the module is available. |
| `#if os(Windows)` | Isolate code specific to one operating system. |

A module can be available without providing every platform API.
Keep conditional code near the dependency. Avoid leaking an
operating system's path or handle type into a portable algorithm.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Access levels

| Level | Who can use the declaration? |
|---|---|
| `private` | The enclosing declaration and its extensions in the same file. A top-level private name stays in the file. |
| `fileprivate` | Other code in this source file |
| `internal` | The same module. The usual default. |
| `package` | Modules in the same package |
| `public` | Importers of this module |
| `open` | Also allows external subclassing or overriding of eligible class members. |

A declaration can't expose a less accessible type in its public
signature. Members of a public structure are normally internal
until we mark them public. Its synthesized memberwise initializer
is at most internal.

`Stock.swift`

```swift
public struct Stock {
    public private(set) var count: Int

    public init?(count: Int) {
        guard count >= 0 else { return nil }
        self.count = count
    }

    public mutating func takeOne() -> Bool {
        guard count > 0 else { return false }
        count -= 1
        return true
    }
}

if var stock = Stock(count: 1) {
    print(stock.takeOne()) // => true
    print(stock.count) // => 0
}
```

A caller can observe the count and request a change. Only the
implementation can assign to `count`. See the [package example](./37-swift-package-manager-and-testing.md)
for a client compiled in a separate module.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Evolving a library

- **Source compatibility** asks whether clients still compile.
  Renaming an argument label breaks calls using the old label.
- **Binary compatibility** asks whether already compiled clients
  can use a replacement binary. Swift's library evolution support
  matters for separately distributed binary frameworks. Don't
  assume a binary built for one target will run on another.
- A nonfrozen public enum in a library built for evolution can
  gain cases. In a client, handle known cases and add
  `@unknown default` to cover future ones while retaining a
  diagnostic for newly known cases.

<details>
<summary><strong>Under the hood</strong> · Why keep a representation private?</summary>

Publishing a layout with `@frozen` or exposing a function body
with `@inlinable` gives the optimizer more information across
modules. Clients may then rely on that layout or keep a copy of
the old implementation. Those commitments can limit future changes.
Start with a small [public API](./39-api-design.md) and measure before adding them.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [35. Asynchronous sequences](./35-asynchronous-sequences.md) · [Contents](./README.md#contents) · [37. Swift Package Manager and testing](./37-swift-package-manager-and-testing.md) →
