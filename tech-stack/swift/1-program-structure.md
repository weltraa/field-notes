<a id="readme-top"></a>

## Program structure

A notebook holds eight observations per page. How many pages do we
need for seventeen observations? We'll write a function to do the
arithmetic and print the answer from the same file.

### A first program

`Pages.swift`

```swift
func pagesNeeded(for observations: Int) -> Int {
    precondition(observations >= 0)
    let perPage = 8
    let fullPages = observations / perPage
    let leftovers = observations % perPage
    return leftovers == 0 ? fullPages : fullPages + 1
}

let pages = pagesNeeded(for: 17)
print("\(pages) pages") // => 3 pages
```

Install [Swift](https://www.swift.org/install/). In the directory
containing the file, compile it and run the executable. The shell
commands in this guide use a Unix shell. On Windows, give the
executable a name like `pages.exe` and run `.\pages.exe` in PowerShell.

```sh
swiftc --version
swiftc -language-mode 6 Pages.swift -o pages
./pages
```

We use the **Swift 6.4.4 toolchain** in **Swift 6 language mode**.
For a quick run, `swift -language-mode 6 Pages.swift` executes the
file without asking us to name an executable.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading the syntax

| Part | How to read it |
|---|---|
| `func` | Declare a function. Braces enclose its body. |
| `for observations: Int` | Write `for:` at the call and use `observations` inside. The argument must be an integer of type `Int`. |
| `-> Int` | The function returns an `Int`. |
| `let` | Give a value a name we won't reassign. |
| `return` | End this call and give its result to the caller. |
| `"\(pages) pages"` | Insert the value into a string. |
| `print` | Write the string and a newline to standard output. |

- A **declaration** introduces a name. An **expression** like
  `observations / perPage` computes a value. A **statement** like
  `return` directs execution.
- `//` starts a line comment. We use `// =>` for expected output.
  Block comments start with `/*`, end with `*/` and can nest.
- A newline usually separates statements. Indent the contents of
  a block by four spaces.

The `precondition` states that the count must be nonnegative. For
untrusted input, [check the count before doing arithmetic](./37-swift-package-manager-and-testing.md#a-library-and-a-client).
Two full pages take sixteen observations. The remainder is one,
so the [conditional expression](./4-operators-and-expressions.md#making-a-choice) adds a page.
Try zero and sixteen observations. We need zero and two pages,
respectively.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Where execution starts

The top-level statements run in order. Defining a function alone
doesn't run its body. We can call this one with different counts
without printing anything, a useful property for [tests](./37-swift-package-manager-and-testing.md).

| Program | Where to put the starting code |
|---|---|
| One source file | At the top level as above |
| Several files in one executable | Put top-level executable statements in `main.swift`. |
| A type with `@main` | Provide a `static func main()`, optionally `async` or `throws`. |

Choose one entry point. For a single file with `@main`, use a
filename like `Tool.swift` and add `-parse-as-library` to the
`swiftc` command so the file can declare its own entry point.

`Tool.swift`

```swift
@main
struct Tool {
    static func main() {
        let arguments = CommandLine.arguments.dropFirst()
        print(arguments.joined(separator: " ")) // => Field notes
    }
}
```

```sh
swiftc -language-mode 6 -parse-as-library Tool.swift -o tool
./tool Field notes
```

The first argument is the executable's name. Dropping it leaves
the two words supplied by the caller. A [package](./37-swift-package-manager-and-testing.md) can keep
this code separate from a library shared with other programs.

<details>
<summary><strong>Under the hood</strong> · Where did <code>print</code> come from?</summary>

The compiler implicitly imports the Swift standard library. It
provides `Int`, `String` and `print`. Other [modules](./36-modules-and-access-control.md)
need an import. For example, `import Foundation` makes a JSON
decoder available. This program needs only the standard library.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

[Contents](./README.md#contents) · [2. Variables, constants and type inference](./2-variables-constants-and-type-inference.md) →
