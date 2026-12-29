<a id="readme-top"></a>

## Macros

A function can receive the result of `6 * 7`. What if we also
want the text the caller wrote? A **macro** gets syntax during
compilation and can expand it into more Swift code.

### Running a macro

In a new directory, ask [SwiftPM](./37-swift-package-manager-and-testing.md) for its macro template.
The first build needs access to the SwiftSyntax dependency.
Keep the generated targets, macro and tests. Replace just the
client file below.

```sh
mkdir Explain
cd Explain
swift package init --type macro --name Explain
```

`Sources/ExplainClient/main.swift`

```swift
import Explain

var scores = [3, 8]
let (value, source) = #stringify(scores.removeLast())
print(source, value) // => scores.removeLast() 8
print(scores) // => [3]
```

```sh
swift run ExplainClient
swift test # => Both generated expansion tests pass on the host.
```

The generated SwiftPM manifest may warn about deprecated deployment
targets on Apple platforms. Those warnings come from the template
and don't change the client's output.

The first line of output contains the original expression and its
result. The remaining array tells us that the client removed just
one score. Repeating a caller's expression in generated code can
accidentally repeat its side effects.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Following an expansion

Open the three source files generated for `Explain`.

| File under `Sources/` | What to look for |
|---|---|
| `Explain/Explain.swift` | A public `macro stringify<T>` declaration with a result of type `(T, String)` |
| `ExplainMacros/ExplainMacro.swift` | An `ExpressionMacro` implementation and the plugin that registers it |
| `ExplainClient/main.swift` | A call that imports the declaration and uses the expansion |

1. `@freestanding(expression)` says the expansion belongs where
   an expression can appear. `#externalMacro` identifies the plugin
   module and implementation type.
2. The compiler checks the argument against the declaration.
   The plugin gets a syntax node for `scores.removeLast()`.
3. The implementation builds tuple syntax containing that expression
   and a string literal representing its source. The compiler
   checks the expanded result in the caller's context.

<details>
<summary><strong>Under the hood</strong> · Which parts run in the finished executable?</summary>

The plugin runs on the build host. Conceptually the client now has
`(scores.removeLast(), "scores.removeLast()")`. The call to
`removeLast()` runs when the executable evaluates the tuple. The
client doesn't need a runtime SwiftSyntax parser.

Building the plugin, expanding invocations and checking generated
code take build time. Generated declarations can increase binary
size. When cross-compiling, test the expansion on the host and the
expanded code on the target.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing a role

| Role | Typical use |
|---|---|
| `@freestanding(expression)` | Compute an expression such as [`#expect`](./37-swift-package-manager-and-testing.md#testing-the-contract) with source context. |
| `@freestanding(declaration)` | Introduce declarations at the invocation site. |
| `@attached(peer)` | Add declarations beside an annotated declaration. |
| `@attached(member)` | Add members to a type. |
| `@attached(accessor)` | Generate property accessors. |
| `@attached(extension)` | Add an extension, possibly with a conformance. |

An attached macro uses `@Name` on a declaration. Attributes such
as `@escaping` are built into the language, so an at sign alone
doesn't identify a macro.

Start with a [function](./10-functions-and-tuples.md) for ordinary values, a
[property wrapper](./19-property-wrappers.md) for storage policy and a
[generic](./22-generics-and-constraints.md) for relationships between types. Use a macro when
the operation needs source syntax or must generate declarations.
Test expansion, diagnostics for invalid input and the behavior of
the resulting code separately.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [37. Swift Package Manager and testing](./37-swift-package-manager-and-testing.md) · [Contents](./README.md#contents) · [39. API design](./39-api-design.md) →
