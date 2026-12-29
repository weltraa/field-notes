# Swift quick reference

Start with [a small program](./1-program-structure.md) or jump straight to a question.
We use [Swift 6.4.4](https://forums.swift.org/t/announcing-swift-6-4-4/91745)
in [Swift 6 language mode](https://www.swift.org/documentation/concurrency/)
throughout. Most examples need only the standard library.

[Contents](#contents) · [Run the examples](#trying-the-examples) · [API design](#api-design) · [Performance](#performance) · [Further reading](#further-reading)

## Contents

### Language fundamentals

| Chapter | Quick lookup |
|---|---|
| 1. [Program structure](./1-program-structure.md) | [First program](./1-program-structure.md#a-first-program) · [Syntax](./1-program-structure.md#reading-the-syntax) · [Entry points](./1-program-structure.md#where-execution-starts) |
| 2. [Variables, constants and type inference](./2-variables-constants-and-type-inference.md) | [`let` and `var`](./2-variables-constants-and-type-inference.md#constants-and-variables) · [Literals and annotations](./2-variables-constants-and-type-inference.md#what-the-compiler-infers) · [Aliases and distinct types](./2-variables-constants-and-type-inference.md#what-type-safety-buys-us) |
| 3. [Numbers and conversions](./3-numbers-and-conversions.md) | [Widths and limits](./3-numbers-and-conversions.md#choosing-a-number) · [Overflow](./3-numbers-and-conversions.md#arithmetic-and-overflow) · [Precision and rounding](./3-numbers-and-conversions.md#floating-point) |
| 4. [Operators and expressions](./4-operators-and-expressions.md) | [Operators](./4-operators-and-expressions.md#common-operators) · [Short-circuiting](./4-operators-and-expressions.md#making-a-choice) · [Ranges](./4-operators-and-expressions.md#ranges-and-precedence) |
| 5. [Control flow](./5-control-flow.md) | [`if` and `guard`](./5-control-flow.md#choosing-a-branch) · [`switch`](./5-control-flow.md#selecting-a-case) · [Loops and `stride`](./5-control-flow.md#loops-and-early-exits) |
| 6. [Optionals](./6-optionals.md) | [`if let` and `guard let`](./6-optionals.md#optional-binding) · [`?.` and `?[ ]`](./6-optionals.md#optional-chaining) · [`??` and defaults](./6-optionals.md#nil-coalescing) · [`map` and `flatMap`](./6-optionals.md#transforming-a-value) |

### Text, collections and functions

| Chapter | Quick lookup |
|---|---|
| 7. [Strings and Unicode](./7-strings-and-unicode.md) | [Literals and interpolation](./7-strings-and-unicode.md#writing-text) · [Unicode](./7-strings-and-unicode.md#characters-and-encodings) · [`String.Index` and `Substring`](./7-strings-and-unicode.md#indices-and-substrings) · [`split` and regex](./7-strings-and-unicode.md#splitting-and-matching) |
| 8. [Arrays and slices](./8-arrays-and-slices.md) | [`Array`](./8-arrays-and-slices.md#creating-and-changing-an-array) · [Bounds and offsets](./8-arrays-and-slices.md#indices-and-bounds) · [`ArraySlice`](./8-arrays-and-slices.md#working-with-a-slice) |
| 9. [Sets and dictionaries](./9-sets-and-dictionaries.md) | [Set operations](./9-sets-and-dictionaries.md#working-with-sets) · [Dictionary updates](./9-sets-and-dictionaries.md#looking-up-a-key) · [`Hashable` and duplicates](./9-sets-and-dictionaries.md#keys-and-collisions) |
| 10. [Functions and tuples](./10-functions-and-tuples.md) | [Labels and defaults](./10-functions-and-tuples.md#declaring-and-calling-a-function) · [Tuples](./10-functions-and-tuples.md#returning-several-values) · [Function types](./10-functions-and-tuples.md#passing-a-function) · [`inout`](./10-functions-and-tuples.md#updating-an-argument) |
| 11. [Closures](./11-closures.md) | [Syntax](./11-closures.md#reading-a-closure) · [Capture lists](./11-closures.md#capturing-a-variable) · [`@escaping`](./11-closures.md#saving-a-callback) |
| 12. [Functional programming](./12-functional-programming.md) | [`map`, `filter` and `reduce`](./12-functional-programming.md#choosing-a-transformation) · [`reduce(into:)`](./12-functional-programming.md#building-a-result) · [Lazy evaluation](./12-functional-programming.md#delaying-the-work) |

### Modeling data

| Chapter | Quick lookup |
|---|---|
| 13. [Enumerations](./13-enumerations.md) | [Payloads](./13-enumerations.md#cases-and-associated-values) · [`rawValue` and `CaseIterable`](./13-enumerations.md#raw-values-and-iteration) · [`indirect`](./13-enumerations.md#recursive-cases) |
| 14. [Pattern matching](./14-pattern-matching.md) | [Tuples and `where`](./14-pattern-matching.md#matching-several-conditions) · [`if case` and `guard case`](./14-pattern-matching.md#selecting-one-case) · [`for case`](./14-pattern-matching.md#filtering-a-loop) |
| 15. [Structures and classes](./15-structures-and-classes.md) | [`struct`](./15-structures-and-classes.md#copying-a-value) · [`class` and identity](./15-structures-and-classes.md#sharing-an-instance) · [Nested references](./15-structures-and-classes.md#references-inside-a-value) |
| 16. [Properties and methods](./16-properties-and-methods.md) | [Storage and accessors](./16-properties-and-methods.md#stored-and-computed-properties) · [`get`, `set` and `didSet`](./16-properties-and-methods.md#setters-and-observers) · [`lazy` and `static`](./16-properties-and-methods.md#lazy-and-type-properties) |
| 17. [Initialization](./17-initialization.md) | [Memberwise `init`](./17-initialization.md#defaults-and-memberwise-initialization) · [`init?` and `throws`](./17-initialization.md#rejecting-invalid-input) · [Designated and convenience](./17-initialization.md#class-initialization) |
| 18. [Subscripts and key paths](./18-subscripts-and-key-paths.md) | [Read and write](./18-subscripts-and-key-paths.md#designing-a-subscript) · [`KeyPath`](./18-subscripts-and-key-paths.md#selecting-a-property) · [`WritableKeyPath`](./18-subscripts-and-key-paths.md#writing-through-a-path) |
| 19. [Property wrappers](./19-property-wrappers.md) | [`@propertyWrapper`](./19-property-wrappers.md#wrapping-a-property) · [`$property`](./19-property-wrappers.md#projecting-another-value) · [Alternatives](./19-property-wrappers.md#choosing-where-the-rule-belongs) |
| 20. [Inheritance and type casting](./20-inheritance-and-type-casting.md) | [`override` and `super`](./20-inheritance-and-type-casting.md#overriding-behavior) · [`is`, `as?` and `as!`](./20-inheritance-and-type-casting.md#checking-a-type) · [`Any` and `AnyObject`](./20-inheritance-and-type-casting.md#mixing-types) |

### Abstraction and error handling

| Chapter | Quick lookup |
|---|---|
| 21. [Protocols and extensions](./21-protocols-and-extensions.md) | [Conformance](./21-protocols-and-extensions.md#requirements-and-extensions) · [Requirements and dispatch](./21-protocols-and-extensions.md#which-implementation-runs) · [Equality and hashing](./21-protocols-and-extensions.md#standard-library-protocols) |
| 22. [Generics and constraints](./22-generics-and-constraints.md) | [Type parameters](./22-generics-and-constraints.md#a-generic-type) · [`where` and `==`](./22-generics-and-constraints.md#constraining-a-function) · [Conditional conformance](./22-generics-and-constraints.md#conditional-extensions) |
| 23. [Associated types](./23-associated-types.md) | [`associatedtype`](./23-associated-types.md#letting-the-conformer-choose) · [Same-type constraints](./23-associated-types.md#connecting-two-conformances) · [`Collection<Int>`](./23-associated-types.md#primary-associated-types) |
| 24. [Opaque types and existentials](./24-opaque-types-and-existentials.md) | [`T`, `some` and `any`](./24-opaque-types-and-existentials.md#who-chooses-the-type) · [Opaque results](./24-opaque-types-and-existentials.md#hiding-a-result-type) · [Existentials](./24-opaque-types-and-existentials.md#storing-different-types) |
| 25. [Sequences and collections](./25-sequences-and-collections.md) | [Traversal guarantees](./25-sequences-and-collections.md#choosing-a-protocol) · [`makeIterator` and `next`](./25-sequences-and-collections.md#writing-an-iterator) · [Indices](./25-sequences-and-collections.md#building-a-collection) |
| 26. [Error handling and Result](./26-error-handling-and-result.md) | [`try` and typed throws](./26-error-handling-and-result.md#throwing-and-catching) · [`defer`](./26-error-handling-and-result.md#cleaning-up-on-exit) · [`Result`](./26-error-handling-and-result.md#storing-a-result) |

### Memory and ownership

| Chapter | Quick lookup |
|---|---|
| 27. [Automatic reference counting](./27-automatic-reference-counting.md) | [`weak` and `deinit`](./27-automatic-reference-counting.md#strong-and-weak-references) · [`unowned`](./27-automatic-reference-counting.md#choosing-the-lifetime) · [Capture cycles](./27-automatic-reference-counting.md#closures-that-capture-their-owner) |
| 28. [Copy-on-write](./28-copy-on-write.md) | [Copies and writes](./28-copy-on-write.md#observing-independent-values) · [Uniqueness checks](./28-copy-on-write.md#building-a-value-around-shared-storage) · [Capacity and snapshots](./28-copy-on-write.md#keeping-copies-inexpensive) |
| 29. [Memory safety and exclusive access](./29-memory-safety-and-exclusive-access.md) | [`inout`](./29-memory-safety-and-exclusive-access.md#reading-and-writing-an-argument) · [Overlapping writes](./29-memory-safety-and-exclusive-access.md#swapping-elements) · [Static and runtime checks](./29-memory-safety-and-exclusive-access.md#separate-stored-properties) |
| 30. [Ownership and noncopyable types](./30-ownership-and-noncopyable-types.md) | [Parameter conventions](./30-ownership-and-noncopyable-types.md#borrowing-and-consuming) · [`~Copyable`](./30-ownership-and-noncopyable-types.md#a-single-owner) · [`copy` and `consume`](./30-ownership-and-noncopyable-types.md#making-a-transfer-explicit) |
| 31. [Buffers and spans](./31-buffers-and-spans.md) | [`InlineArray` and `Span`](./31-buffers-and-spans.md#fixed-and-borrowed-storage) · [`UniqueArray` and `Iterable`](./31-buffers-and-spans.md#storing-noncopyable-elements) · [Buffer pointers](./31-buffers-and-spans.md#a-pointer-boundary) |

### Concurrency

| Chapter | Quick lookup |
|---|---|
| 32. [Async and await](./32-async-and-await.md) | [`async` and `await`](./32-async-and-await.md#calling-an-asynchronous-function) · [Isolation and executors](./32-async-and-await.md#where-the-work-runs) · [`await` in `defer`](./32-async-and-await.md#finishing-asynchronous-work) |
| 33. [Structured concurrency](./33-structured-concurrency.md) | [`async let`](./33-structured-concurrency.md#a-fixed-number-of-tasks) · [Task groups](./33-structured-concurrency.md#a-variable-number-of-tasks) · [Cancellation](./33-structured-concurrency.md#cancellation-and-scope-exit) |
| 34. [Actors and Sendable](./34-actors-and-sendable.md) | [Actors](./34-actors-and-sendable.md#isolating-state) · [Reentrancy and `@MainActor`](./34-actors-and-sendable.md#reentrancy-and-isolation) · [`Sendable` and `sending`](./34-actors-and-sendable.md#sending-values) |
| 35. [Asynchronous sequences](./35-asynchronous-sequences.md) | [`for await`](./35-asynchronous-sequences.md#pulling-the-next-value) · [`AsyncStream`](./35-asynchronous-sequences.md#buffering-a-producer) · [Checked continuations](./35-asynchronous-sequences.md#adapting-a-single-callback) |

### Modules, tools and design

| Chapter | Quick lookup |
|---|---|
| 36. [Modules and access control](./36-modules-and-access-control.md) | [Imports and selectors](./36-modules-and-access-control.md#importing-a-module) · [`private` through `open`](./36-modules-and-access-control.md#access-levels) · [Compatibility](./36-modules-and-access-control.md#evolving-a-library) |
| 37. [Swift Package Manager and testing](./37-swift-package-manager-and-testing.md) | [`Package.swift`](./37-swift-package-manager-and-testing.md#setting-up-a-package) · [`swift build` and `swift run`](./37-swift-package-manager-and-testing.md#a-library-and-a-client) · [Swift Testing](./37-swift-package-manager-and-testing.md#testing-the-contract) |
| 38. [Macros](./38-macros.md) | [`#stringify`](./38-macros.md#running-a-macro) · [Declaration and implementation](./38-macros.md#following-an-expansion) · [Freestanding and attached macros](./38-macros.md#choosing-a-role) |
| 39. [API design](./39-api-design.md) | [Naming and labels](./39-api-design.md#reading-a-call) · [Mutating pairs](./39-api-design.md#naming-a-pair-of-operations) · [Preconditions and tests](./39-api-design.md#documenting-the-contract) |
| 40. [Performance](./40-performance.md) | [Array or set](./40-performance.md#comparing-two-implementations) · [Allocations and dispatch](./40-performance.md#finding-the-expensive-step) · [Benchmark checklist](./40-performance.md#measuring-a-change) |

## Trying the examples

1. [Install Swift](https://www.swift.org/install/) and check the
   toolchain with `swiftc --version`.
2. Save each Swift block in a fresh file with the name shown above
   it. Use the compiler flags and sample arguments shown for
   [`Tool.swift`](./1-program-structure.md#where-execution-starts). Each program stands
   on its own except the packages in
   [chapter 37](./37-swift-package-manager-and-testing.md) and [chapter 38](./38-macros.md). Follow the file paths
   and commands in those chapters.
3. Compile and run the file. For example, in a Unix shell, try the
   first program.

```sh
swiftc -language-mode 6 Pages.swift -o pages
./pages # => 3 pages
```

The toolchain version and [language mode](https://docs.swift.org/latest/documentation/diagnostics/error-in-future-swift-version/)
answer different questions. The toolchain supplies the compiler,
library and tools. `-language-mode 6` selects the language rules,
including complete concurrency checking. `-swift-version 6` is
another spelling of the same option. The [package manifest](./37-swift-package-manager-and-testing.md#setting-up-a-package)
uses `swift-tools-version: 6.4` and `swiftLanguageModes: [.v6]`.

- Compare the output with `// =>`. To see a diagnostic, uncomment
  one line marked `// Error.` at a time. Restore the comment before
  running the complete program again.
- `swiftc -language-mode 6 -typecheck Pages.swift` checks the
  first file without linking it. Use a full build to catch errors
  diagnosed later, including some [ownership checks](./30-ownership-and-noncopyable-types.md).
- Open **Under the hood** for a closer look at a result, the cost
  of an operation or the limits of an implementation assumption.
- We compiled and ran the standalone examples on Linux with and
  without `-O`. We also built the SwiftPM examples and ran their
  tests. The [macro package](./38-macros.md) uses SwiftSyntax. Its first
  build needs a connection to fetch dependencies.
- These are command-line programs. [Foundation](./36-modules-and-access-control.md#importing-a-module)
  supplies a few cross-platform facilities. On Windows, see the
  [first program](./1-program-structure.md#a-first-program) for executable names and paths.

## API design

Follow a value from the call site to a tested library.

| Question | Where to look |
|---|---|
| Can I tell what a call does? | [Labels and defaults](./10-functions-and-tuples.md#declaring-and-calling-a-function) · [Naming a mutating pair](./39-api-design.md#naming-a-pair-of-operations) |
| Can a caller construct an invalid value? | [Distinct units](./2-variables-constants-and-type-inference.md#what-type-safety-buys-us) · [Case-specific data](./13-enumerations.md#cases-and-associated-values) · [Failable initialization](./17-initialization.md#rejecting-invalid-input) |
| What should happen if an input is missing? | [Defaults](./6-optionals.md#nil-coalescing) · [Typed errors](./26-error-handling-and-result.md#throwing-and-catching) · [Stored results](./26-error-handling-and-result.md#storing-a-result) |
| Which details should the interface hide? | [Protocol requirements](./21-protocols-and-extensions.md#which-implementation-runs) · [Same-type constraints](./23-associated-types.md#connecting-two-conformances) · [`some` and `any`](./24-opaque-types-and-existentials.md#who-chooses-the-type) |
| Who owns the value and who can change it? | [Reference identity](./15-structures-and-classes.md#sharing-an-instance) · [Ownership conventions](./30-ownership-and-noncopyable-types.md#borrowing-and-consuming) · [Actor isolation](./34-actors-and-sendable.md#isolating-state) |
| Can other modules rely on this behavior? | [Visibility](./36-modules-and-access-control.md#access-levels) · [Compatibility](./36-modules-and-access-control.md#evolving-a-library) · [Test a public contract](./37-swift-package-manager-and-testing.md#testing-the-contract) |

## Performance

Use these questions to investigate a cost before changing the code.

| Question | Where to look |
|---|---|
| How much input do we visit? | [String traversal](./7-strings-and-unicode.md#indices-and-substrings) · [Lazy evaluation](./12-functional-programming.md#delaying-the-work) · [Collection guarantees](./25-sequences-and-collections.md#choosing-a-protocol) |
| When do we copy the elements? | [Slices](./8-arrays-and-slices.md#working-with-a-slice) · [First write](./28-copy-on-write.md#observing-independent-values) · [Unique storage](./31-buffers-and-spans.md#storing-noncopyable-elements) |
| What keeps memory alive? | [Captures](./11-closures.md#capturing-a-variable) · [ARC](./27-automatic-reference-counting.md#strong-and-weak-references) · [Borrowed buffers](./31-buffers-and-spans.md#fixed-and-borrowed-storage) |
| Can the compiler see which method to call? | [Overrides](./20-inheritance-and-type-casting.md#overriding-behavior) · [Generic specialization](./22-generics-and-constraints.md#conditional-extensions) · [Existentials](./24-opaque-types-and-existentials.md#storing-different-types) |
| Where does concurrent work wait? | [Executors](./32-async-and-await.md#where-the-work-runs) · [Task groups](./33-structured-concurrency.md#a-variable-number-of-tasks) · [Stream buffers](./35-asynchronous-sequences.md#buffering-a-producer) |
| Did a change help? | [Time a lookup](./40-performance.md#comparing-two-implementations) · [Inspect SIL](./40-performance.md#finding-the-expensive-step) · [Measurement checklist](./40-performance.md#measuring-a-change) |

## Further reading

- [The Swift Programming Language](https://docs.swift.org/latest/documentation/the-swift-programming-language/) covers syntax, semantics and the language reference.
- The [Swift standard library](https://developer.apple.com/documentation/swift) documents types, operations and their complexity.
- The [Swift API Design Guidelines](https://www.swift.org/documentation/api-design-guidelines/) explain naming, conventions and documentation at the point of use.
- [Swift Evolution](https://www.swift.org/swift-evolution/) tracks proposals and implementation status. The [Swift 6.4 release overview](https://www.swift.org/blog/swift-6.4-released/) highlights shipped features.
- [Swift Package Manager](https://docs.swift.org/main/documentation/packagemanagerdocs/) covers manifests, targets and commands.
- [Swift Testing](https://docs.swift.org/latest/documentation/testing/) documents tests, expectations and traits.
- [Macros](https://docs.swift.org/latest/documentation/the-swift-programming-language/macros/) walks through declarations, expansion and compiler plugins.
