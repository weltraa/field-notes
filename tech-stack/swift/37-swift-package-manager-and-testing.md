<a id="readme-top"></a>

## Swift Package Manager and testing

Let's turn the [page calculation](./1-program-structure.md) into a library. A command
will parse a count and print the result. Tests can call the same
library without launching the command.

### Setting up a package

Create a fresh directory with Swift Package Manager (**SwiftPM**).
Replace the generated manifest and add the files named below.
Run all subsequent commands in `Notebook`.

```sh
mkdir Notebook
cd Notebook
swift package init --type empty --name Notebook
mkdir -p Sources/PageKit Sources/Pages Tests/PageKitTests
```

`Package.swift`

```swift
// swift-tools-version: 6.4
import PackageDescription

let package = Package(
    name: "Notebook",
    products: [
        .library(name: "PageKit", targets: ["PageKit"]),
        .executable(name: "pages", targets: ["Pages"]),
    ],
    targets: [
        .target(name: "PageKit"),
        .executableTarget(name: "Pages", dependencies: ["PageKit"]),
        .testTarget(name: "PageKitTests", dependencies: ["PageKit"]),
    ],
    swiftLanguageModes: [.v6]
)
```

| Name | What does it describe? |
|---|---|
| Package | The manifest, source targets and dependencies distributed together |
| Product | A library or executable the package makes available |
| Target | A set of sources with its own dependencies, normally compiled as a [module](./36-modules-and-access-control.md) |
| Tools version | Minimum Swift tools used to interpret the manifest |
| `.v6` | Swift 6 language mode for the package's Swift targets |

For an external library, declare a package dependency and refer
to its product in the consuming target's dependencies. SwiftPM
records the selected versions in `Package.resolved`. Keep it with
an application's sources for reproducible dependency resolution.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### A library and a client

`Sources/PageKit/Notebook.swift`

```swift
public struct Notebook {
    public let pageSize: Int

    public init?(pageSize: Int) {
        guard pageSize > 0 else { return nil }
        self.pageSize = pageSize
    }

    public func pagesNeeded(for observations: Int) -> Int? {
        guard observations >= 0 else { return nil }
        let (full, extra) = observations.quotientAndRemainder(dividingBy: pageSize)
        return extra == 0 ? full : full + 1
    }
}
```

`Sources/Pages/main.swift`

```swift
import PageKit

if let input = CommandLine.arguments.dropFirst().first,
    let count = Int(input),
    let book = Notebook(pageSize: 8),
    let pages = book.pagesNeeded(for: count)
{
    print(pages) // => 3
} else {
    print("Enter a nonnegative count") // => Enter a nonnegative count
}
```

```sh
swift package describe
swift build
swift run pages 17
swift run pages -1
swift build -c release
```

The two output comments correspond to the two runs in order.
`CommandLine.arguments` starts with the executable name. The client
handles invalid text and the library enforces numeric constraints.
For an interactive program, `readLine()` returns `nil` at the end
of standard input.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Testing the contract

`Tests/PageKitTests/NotebookTests.swift`

```swift
import PageKit
import Testing

@Test(arguments: [0, -1])
func invalidSize(_ size: Int) {
    #expect(Notebook(pageSize: size) == nil)
}

@Test(arguments: [0, 1, 8, 9, 17])
func pageCount(_ count: Int) throws {
    let book = try #require(Notebook(pageSize: 8))
    let pages = try #require(book.pagesNeeded(for: count))
    #expect(pages * book.pageSize >= count)
    #expect(pages == 0 || (pages - 1) * book.pageSize < count)
}

@Test
func negativeCount() throws {
    let book = try #require(Notebook(pageSize: 8))
    #expect(book.pagesNeeded(for: -1) == nil)
}
```

```sh
swift test                   # => All three tests pass.
swift test --filter pageCount # => Five argument cases pass.
```

`#expect` records an issue and lets the test continue. `try #require`
unwraps an optional or throws on failure, stopping this test if
uncaught. A test can also be `async` or `async throws`. For a
throwing API, use `#expect(throws: SomeError.self) { try ... }`
to check the failure type.

**Why two expectations for the page count?** We need enough pages
to hold the observations and one fewer must be insufficient.
For zero observations, the second condition rules out every
positive answer.
These checks test the contract without repeating the division.

<details>
<summary><strong>Under the hood</strong> · What stays independent between tests?</summary>

Swift Testing can run tests and parameterized cases concurrently.
Each case constructs a fresh notebook. Avoid relying on execution
order, shared mutable globals or the same temporary filename.
Use plain `import` to exercise the public API. With testing enabled,
`@testable import PageKit` also exposes internal declarations to
tests that genuinely need them.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [36. Modules and access control](./36-modules-and-access-control.md) · [Contents](./README.md#contents) · [38. Macros](./38-macros.md) →
