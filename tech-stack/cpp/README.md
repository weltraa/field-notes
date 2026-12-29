# C++23 quick reference

Start with [a small program](./1-program-structure.md) or jump to a
specific question. The guide uses **C++23** throughout. The examples
use the standard library and keep each calculation close to the code
that explains it.

[Contents](#contents) · [Run the examples](#trying-the-examples) · [30 guidelines](#the-30-guidelines-in-practice) · [API design](#api-design) · [Functional programming](#functional-programming) · [Performance](#performance)

## Contents

### Language fundamentals

| Chapter | Quick lookup |
|---|---|
| 1. [Program structure](./1-program-structure.md) | [First program](./1-program-structure.md#a-first-program) · [Syntax](./1-program-structure.md#reading-the-syntax) · [Pure functions](./1-program-structure.md#keeping-calculation-separate-from-output) |
| 2. [Compilation and linking](./2-compilation-and-linking.md) | [Build steps](./2-compilation-and-linking.md#following-a-build) · [Diagnostics](./2-compilation-and-linking.md#diagnosing-a-build-failure) · [Definitions and ABI](./2-compilation-and-linking.md#what-has-to-agree-across-files) · [Compatibility](./2-compilation-and-linking.md#changing-a-published-interface) · [Optimization](./2-compilation-and-linking.md#build-time-and-runtime) |
| 3. [Fundamental types and limits](./3-fundamental-types-and-limits.md) | [Integers](./3-fundamental-types-and-limits.md#integers-and-characters) · [Widths](./3-fundamental-types-and-limits.md#choosing-a-width) · [Floating point](./3-fundamental-types-and-limits.md#floating-point-and-numeric-limits) |
| 4. [Variables and initialization](./4-variables-and-initialization.md) | [Local variables](./4-variables-and-initialization.md#giving-an-object-a-value) · [Initialization forms](./4-variables-and-initialization.md#reading-the-syntax) · [Braces](./4-variables-and-initialization.md#braces-and-constructors) |
| 5. [Constants and compile-time evaluation](./5-constants-and-compile-time-evaluation.md) | [`constexpr` and `constinit`](./5-constants-and-compile-time-evaluation.md#choosing-a-specifier) · [`static_assert`](./5-constants-and-compile-time-evaluation.md#checking-a-calculation) · [`if consteval`](./5-constants-and-compile-time-evaluation.md#choosing-a-path-with-if-consteval) |
| 6. [Type deduction](./6-type-deduction.md) | [`auto` and references](./6-type-deduction.md#values-and-references) · [Initializers](./6-type-deduction.md#what-the-initializer-tells-us) · [`decltype(auto)`](./6-type-deduction.md#decltype-and-return-types) |
| 7. [Operators and expressions](./7-operators-and-expressions.md) | [Arithmetic](./7-operators-and-expressions.md#arithmetic-and-assignment) · [Comparisons](./7-operators-and-expressions.md#comparisons-and-short-circuiting) · [Bits](./7-operators-and-expressions.md#bit-operations) · [Precedence](./7-operators-and-expressions.md#grouping-and-evaluation-order) |
| 8. [Type conversions and casting](./8-type-conversions-and-casting.md) | [Casts](./8-type-conversions-and-casting.md#choosing-where-to-convert) · [Mixed signs](./8-type-conversions-and-casting.md#promotions-and-mixed-signs) · [`in_range`](./8-type-conversions-and-casting.md#checking-a-narrower-type) · [Named casts](./8-type-conversions-and-casting.md#choosing-a-named-cast) |
| 9. [Control flow](./9-control-flow.md) | [`if`](./9-control-flow.md#limiting-a-name-to-a-branch) · [`switch`](./9-control-flow.md#choosing-a-switch) · [Loops](./9-control-flow.md#loop-choices-and-early-exits) · [`if constexpr`](./9-control-flow.md#compile-time-branches) |
| 10. [Functions and overloading](./10-functions-and-overloading.md) | [Returning a record](./10-functions-and-overloading.md#a-function-with-two-results) · [Parameters](./10-functions-and-overloading.md#declaring-a-function) · [Overloads](./10-functions-and-overloading.md#default-arguments-and-overloads) |
| 11. [Scope, linkage and storage duration](./11-scope-linkage-and-storage-duration.md) | [Scope](./11-scope-linkage-and-storage-duration.md#scope) · [Linkage](./11-scope-linkage-and-storage-duration.md#linkage) · [Lifetime](./11-scope-linkage-and-storage-duration.md#storage-duration) · [`static`](./11-scope-linkage-and-storage-duration.md#local-state-and-static) |
| 12. [Namespaces](./12-namespaces.md) | [Qualification](./12-namespaces.md#qualified-names) · [`using`](./12-namespaces.md#bringing-names-into-scope) · [ADL](./12-namespaces.md#argument-dependent-lookup) · [Private helpers](./12-namespaces.md#keeping-helpers-local-to-a-file) |

### Types, classes and ownership

| Chapter | Quick lookup |
|---|---|
| 13. [References and pointers](./13-references-and-pointers.md) | [Parameters](./13-references-and-pointers.md#choosing-a-parameter) · [Addresses](./13-references-and-pointers.md#taking-an-address-and-following-it) · [`const`](./13-references-and-pointers.md#reading-const-in-a-declaration) · [Borrowing](./13-references-and-pointers.md#keeping-a-borrow-valid) |
| 14. [Arrays and spans](./14-arrays-and-spans.md) | [Ownership](./14-arrays-and-spans.md#choosing-the-owner) · [`span`](./14-arrays-and-spans.md#passing-a-view) · [Slices](./14-arrays-and-spans.md#indexing-and-slicing) · [Lifetime](./14-arrays-and-spans.md#views-and-lifetimes) |
| 15. [Strings and string views](./15-strings-and-string-views.md) | [Text types](./15-strings-and-string-views.md#choosing-a-text-type) · [Substrings](./15-strings-and-string-views.md#reading-part-of-a-string) · [Dangling views](./15-strings-and-string-views.md#keeping-a-view-valid) · [Building text](./15-strings-and-string-views.md#building-a-string) |
| 16. [Enumerations and type aliases](./16-enumerations-and-type-aliases.md) | [`enum class`](./16-enumerations-and-type-aliases.md#naming-the-choices) · [`to_underlying`](./16-enumerations-and-type-aliases.md#reading-and-writing-numeric-codes) · [`using`](./16-enumerations-and-type-aliases.md#giving-a-type-another-name) |
| 17. [Structures and classes](./17-structures-and-classes.md) | [Members](./17-structures-and-classes.md#returning-a-record) · [Aggregates](./17-structures-and-classes.md#initializing-an-aggregate) · [Access](./17-structures-and-classes.md#choosing-between-struct-and-class) · [Copies](./17-structures-and-classes.md#copying-records) |
| 18. [Constructors and destructors](./18-constructors-and-destructors.md) | [Starting state](./18-constructors-and-destructors.md#choosing-a-starting-state) · [Member order](./18-constructors-and-destructors.md#initialization-order) · [Cleanup](./18-constructors-and-destructors.md#destruction-and-cleanup) · [Rule of zero](./18-constructors-and-destructors.md#the-rule-of-zero) |
| 19. [Encapsulation and access control](./19-encapsulation-and-access-control.md) | [Invariants](./19-encapsulation-and-access-control.md#protecting-a-rule) · [Contract tests](./19-encapsulation-and-access-control.md#testing-the-public-contract) · [`private` and `friend`](./19-encapsulation-and-access-control.md#choosing-who-has-access) · [Queries](./19-encapsulation-and-access-control.md#separating-queries-from-updates) |
| 20. [Inheritance and polymorphism](./20-inheritance-and-polymorphism.md) | [Virtual calls](./20-inheritance-and-polymorphism.md#a-common-interface) · [Substitution](./20-inheritance-and-polymorphism.md#adding-a-delivery-method) · [Slicing](./20-inheritance-and-polymorphism.md#preserving-the-actual-type) · [Destructors](./20-inheritance-and-polymorphism.md#destruction-through-a-base) · [Trade-offs](./20-inheritance-and-polymorphism.md#choosing-a-design) |
| 21. [Operator overloading](./21-operator-overloading.md) | [Values](./21-operator-overloading.md#combining-values) · [`+` and `+=`](./21-operator-overloading.md#one-implementation-of-addition) · [Ordering](./21-operator-overloading.md#equality-and-ordering) · [Rules](./21-operator-overloading.md#limits-on-operators) |
| 22. [Value categories and move semantics](./22-value-categories-and-move-semantics.md) | [Categories](./22-value-categories-and-move-semantics.md#three-everyday-categories) · [`move`](./22-value-categories-and-move-semantics.md#keeping-or-giving-up-a-value) · [Elision](./22-value-categories-and-move-semantics.md#returning-a-result) · [Forwarding](./22-value-categories-and-move-semantics.md#moving-and-forwarding) |
| 23. [Memory management and RAII](./23-memory-management-and-raii.md) | [Storage](./23-memory-management-and-raii.md#choosing-storage) · [Resource wrappers](./23-memory-management-and-raii.md#wrapping-a-resource) · [C handles](./23-memory-management-and-raii.md#owning-a-c-handle) · [Cleanup](./23-memory-management-and-raii.md#cleanup-paths) · [Ownership](./23-memory-management-and-raii.md#keeping-ownership-clear) |
| 24. [Smart pointers and ownership](./24-smart-pointers-and-ownership.md) | [Owners](./24-smart-pointers-and-ownership.md#choosing-a-pointer) · [`unique_ptr`](./24-smart-pointers-and-ownership.md#transferring-sole-ownership) · [Factories](./24-smart-pointers-and-ownership.md#choosing-an-implementation-at-runtime) · [`shared_ptr`](./24-smart-pointers-and-ownership.md#sharing-a-read-only-snapshot) · [Sharing costs](./24-smart-pointers-and-ownership.md#the-cost-of-sharing) |

### Generic and functional programming

| Chapter | Quick lookup |
|---|---|
| 25. [Templates and generic programming](./25-templates-and-generic-programming.md) | [Generic code](./25-templates-and-generic-programming.md#finding-a-range-of-values) · [Parameters](./25-templates-and-generic-programming.md#reading-template-parameters) · [Deduction](./25-templates-and-generic-programming.md#class-templates-and-deduction) · [Instantiation](./25-templates-and-generic-programming.md#instantiation-and-cost) |
| 26. [Concepts and constraints](./26-concepts-and-constraints.md) | [Standard concepts](./26-concepts-and-constraints.md#starting-with-a-standard-concept) · [Operations](./26-concepts-and-constraints.md#describing-an-operation) · [`requires`](./26-concepts-and-constraints.md#two-meanings-of-requires) · [Refinement](./26-concepts-and-constraints.md#refining-a-concept) |
| 27. [Type traits and metaprogramming](./27-type-traits-and-metaprogramming.md) | [Traits](./27-type-traits-and-metaprogramming.md#asking-about-a-type) · [Dispatch](./27-type-traits-and-metaprogramming.md#selecting-an-implementation) · [Trade-offs](./27-type-traits-and-metaprogramming.md#choosing-the-simplest-tool) |
| 28. [Lambdas and function objects](./28-lambdas-and-function-objects.md) | [Predicates](./28-lambdas-and-function-objects.md#building-a-predicate) · [Captures](./28-lambdas-and-function-objects.md#choosing-a-capture) · [Callable types](./28-lambdas-and-function-objects.md#choosing-a-callable) · [Observers](./28-lambdas-and-function-objects.md#notifying-an-observer) |
| 29. [Sequence containers](./29-sequence-containers.md) | [Sequences](./29-sequence-containers.md#choosing-a-sequence) · [`reserve`](./29-sequence-containers.md#size-and-capacity) · [Invalidation](./29-sequence-containers.md#which-handles-survive-an-edit) |
| 30. [Associative and unordered containers](./30-associative-and-unordered-containers.md) | [Keys](./30-associative-and-unordered-containers.md#choosing-by-key) · [Counting](./30-associative-and-unordered-containers.md#counting-orders) · [Lookup](./30-associative-and-unordered-containers.md#reading-and-updating-a-map) · [Flat maps](./30-associative-and-unordered-containers.md#flat-containers) |
| 31. [Container adaptors](./31-container-adaptors.md) | [Stack and queue](./31-container-adaptors.md#choosing-the-next-item) · [Priority](./31-container-adaptors.md#serving-the-earliest-deadline) · [Complexity](./31-container-adaptors.md#what-each-operation-costs) |
| 32. [Iterators](./32-iterators.md) | [Half-open ranges](./32-iterators.md#reading-a-half-open-range) · [Search](./32-iterators.md#finding-an-element) · [Traversal](./32-iterators.md#moving-through-different-sequences) · [Invalidation](./32-iterators.md#keeping-positions-valid) |
| 33. [Algorithms](./33-algorithms.md) | [Choosing an algorithm](./33-algorithms.md#choosing-by-result) · [Projections](./33-algorithms.md#comparing-by-a-field) · [Sorting](./33-algorithms.md#ordering-and-searching) |
| 34. [Ranges and views](./34-ranges-and-views.md) | [Pipelines](./34-ranges-and-views.md#building-a-pipeline) · [Lazy evaluation](./34-ranges-and-views.md#when-does-the-work-happen) · [Lifetime](./34-ranges-and-views.md#ownership-and-lifetime) · [Adaptors](./34-ranges-and-views.md#more-ways-to-combine-ranges) |
| 35. [Pairs, tuples and structured bindings](./35-pairs-tuples-and-structured-bindings.md) | [Result types](./35-pairs-tuples-and-structured-bindings.md#choosing-a-result-type) · [Records](./35-pairs-tuples-and-structured-bindings.md#returning-a-named-result) · [Binding](./35-pairs-tuples-and-structured-bindings.md#binding-by-value-or-reference) · [`apply`](./35-pairs-tuples-and-structured-bindings.md#unpacking-arguments) |
| 36. [Optional, variant and any](./36-optional-variant-and-any.md) | [`optional`](./36-optional-variant-and-any.md#a-value-that-might-be-missing) · [Chaining](./36-optional-variant-and-any.md#combining-optional-operations) · [`variant`](./36-optional-variant-and-any.md#a-choice-between-known-types) · [`any`](./36-optional-variant-and-any.md#an-open-set-of-types) |

### Errors, I/O and tools

| Chapter | Quick lookup |
|---|---|
| 37. [Error handling, exceptions and expected](./37-error-handling-exceptions-and-expected.md) | [Failures](./37-error-handling-exceptions-and-expected.md#choosing-how-to-report-a-problem) · [`from_chars`](./37-error-handling-exceptions-and-expected.md#parsing-and-validating) · [`expected`](./37-error-handling-exceptions-and-expected.md#combining-results) · [Exceptions](./37-error-handling-exceptions-and-expected.md#exceptions-and-cleanup) |
| 38. [Input, output and formatting](./38-input-output-and-formatting.md) | [`print`](./38-input-output-and-formatting.md#choosing-an-output-function) · [Formats](./38-input-output-and-formatting.md#reading-a-format-string) · [Reading](./38-input-output-and-formatting.md#reading-words-and-lines) · [Buffering](./38-input-output-and-formatting.md#stream-state-and-cost) |
| 39. [Files and filesystem](./39-files-and-filesystem.md) | [Paths](./39-files-and-filesystem.md#working-with-paths) · [Streams](./39-files-and-filesystem.md#reading-a-file-one-line-at-a-time) · [Creation modes](./39-files-and-filesystem.md#writing-without-losing-data) · [Directory queries](./39-files-and-filesystem.md#directory-queries-and-errors) |
| 40. [Preprocessor, headers and modules](./40-preprocessor-headers-and-modules.md) | [Feature tests](./40-preprocessor-headers-and-modules.md#when-to-use-the-preprocessor) · [Headers](./40-preprocessor-headers-and-modules.md#sharing-a-header) · [Pimpl](./40-preprocessor-headers-and-modules.md#hiding-an-implementation) · [`import`](./40-preprocessor-headers-and-modules.md#exporting-a-named-module) · [Build cost](./40-preprocessor-headers-and-modules.md#what-changes-at-build-time) |
| 41. [Numerics and random numbers](./41-numerics-and-random-numbers.md) | [Math](./41-numerics-and-random-numbers.md#numeric-tools) · [Folds](./41-numerics-and-random-numbers.md#choosing-the-accumulator) · [Distributions](./41-numerics-and-random-numbers.md#drawing-random-values) |
| 42. [Time and chrono](./42-time-and-chrono.md) | [Durations](./42-time-and-chrono.md#durations-and-units) · [Clocks](./42-time-and-chrono.md#choosing-a-clock) · [Dates](./42-time-and-chrono.md#calendar-dates) · [Time zones](./42-time-and-chrono.md#local-time-and-time-zones) |

### Concurrency and performance

| Chapter | Quick lookup |
|---|---|
| 43. [Concurrency and multithreading](./43-concurrency-and-multithreading.md) | [Tools](./43-concurrency-and-multithreading.md#choosing-a-tool) · [Futures](./43-concurrency-and-multithreading.md#independent-work-and-one-result) · [`jthread`](./43-concurrency-and-multithreading.md#worker-lifetime-and-cancellation) · [Locks](./43-concurrency-and-multithreading.md#sharing-mutable-state) |
| 44. [Atomics and the memory model](./44-atomics-and-memory-model.md) | [Counters](./44-atomics-and-memory-model.md#a-counter-with-one-job) · [Memory order](./44-atomics-and-memory-model.md#choosing-a-memory-order) · [Publication](./44-atomics-and-memory-model.md#publishing-a-result) · [Contention](./44-atomics-and-memory-model.md#updating-under-contention) |
| 45. [Coroutines and generators](./45-coroutines-and-generators.md) | [`co_yield`](./45-coroutines-and-generators.md#yielding-a-sequence) · [Keywords](./45-coroutines-and-generators.md#reading-the-coroutine-keywords) · [Lifetime](./45-coroutines-and-generators.md#lifetimes-across-a-pause) · [Trade-offs](./45-coroutines-and-generators.md#choosing-a-producer) |
| 46. [Undefined behavior and portability](./46-undefined-behavior-and-portability.md) | [Guarantees](./46-undefined-behavior-and-portability.md#what-does-the-language-promise) · [Bounds](./46-undefined-behavior-and-portability.md#checking-a-boundary-without-overflowing) · [Sanitizers](./46-undefined-behavior-and-portability.md#a-checklist-before-optimizing) · [Measuring work](./46-undefined-behavior-and-portability.md#measuring-a-useful-change) |

## Trying the examples

Save a C++ block under the filename shown above it. For example,
with GCC and a shell, try the first program.

```sh
g++ -std=c++23 -Wall -Wextra -pedantic-errors packing.cpp -o packing
./packing
```

- We checked the examples with GCC 14.2 and its matching libstdc++.
  A compiler and its library can support different parts of C++23.
  In particular, check for `<print>`, `<expected>` and `<generator>`.
- This build lacked the headers for [`std::mdspan`](./14-arrays-and-spans.md#indexing-and-slicing)
  and [`std::flat_map` and `std::flat_set`](./30-associative-and-unordered-containers.md#flat-containers).
  We cover their layouts and costs in the text.
- Most programs need just one source file. The [C++ client of a C library](./23-memory-management-and-raii.md#owning-a-c-handle)
  uses `bin.h` and `bin.c` from the C guide. [Chapter 40](./40-preprocessor-headers-and-modules.md)
  has three separate builds for a header, a hidden implementation
  and a named module. Each has its own commands.
- Run [`source_lines.cpp`](./39-files-and-filesystem.md#reading-a-file-one-line-at-a-time) next to its own source.
  Add `-pthread` to the GCC commands for chapters 43 and 44.
- Compare the output with the `// =>` comments. A `static_assert`
  checks a property during translation and produces no output on success.
- Open **Under the hood** for a short explanation of a surprising
  result, a lifetime rule or a performance cost.

## The 30 guidelines in practice

*Beautiful C++* by J. Guy Davidson and Kate Gregory is the primary
style reference. The table follows the book's numbering and links
each guideline to a decision in a C++23 example.

<details>
<summary><strong>Find a guideline</strong> · From a rule in the book to an example</summary>

| Book | Rule | What to look for | Example |
|---|---|---|---|
| 1.1 | `P.2` | Keep the program in standard C++23. Identify tool-specific options separately. | [1. First program](./1-program-structure.md#a-first-program) |
| 1.2 | `F.51` | Give a parameter a default when the omitted value is part of the contract. | [10. Overloads](./10-functions-and-overloading.md#default-arguments-and-overloads) |
| 1.3 | `C.45` | Put the natural starting value next to each data member. | [18. Starting state](./18-constructors-and-destructors.md#choosing-a-starting-state) |
| 1.4 | `C.131` | Let callers reserve seats through an operation that prevents overbooking. | [19. Invariants](./19-encapsulation-and-access-control.md#protecting-a-rule) |
| 1.5 | `ES.10` | Give each variable its own declaration so its type is unambiguous. | [4. Local variables](./4-variables-and-initialization.md#giving-an-object-a-value) |
| 1.6 | `NR.2` | Return early when the answer is already known. Local owners still clean up. | [9. Loops](./9-control-flow.md#loop-choices-and-early-exits) |
| 2.1 | `P.11` | Hide the parser's pointer and error checks behind a function with a typed result. | [37. `from_chars`](./37-error-handling-exceptions-and-expected.md#parsing-and-validating) |
| 2.2 | `I.23` | Group inputs that describe one thing, such as dimensions. | [10. Parameters](./10-functions-and-overloading.md#declaring-a-function) |
| 2.3 | `I.26` | For a cross-compiler binary interface, agree on a small C-compatible boundary. | [2. Definitions and ABI](./2-compilation-and-linking.md#what-has-to-agree-across-files) |
| 2.4 | `C.47` | List initializers in the order the members actually start their lifetimes. | [18. Member order](./18-constructors-and-destructors.md#initialization-order) |
| 2.5 | `CP.3` | Let workers read the same data and return separate answers. | [43. Futures](./43-concurrency-and-multithreading.md#independent-work-and-one-result) |
| 2.6 | `T.120` | Reach for type computation when an ordinary function can't express the decision. | [27. Trade-offs](./27-type-traits-and-metaprogramming.md#choosing-the-simplest-tool) |
| 3.1 | `I.11` | Borrow with references and pointers. Make ownership transfer visible in the type. | [24. Owners](./24-smart-pointers-and-ownership.md#choosing-a-pointer) |
| 3.2 | `I.3` | Give each desk its own counter so two desks can issue tickets independently. | [11. `static`](./11-scope-linkage-and-storage-duration.md#local-state-and-static) |
| 3.3 | `C.90` | Preserve class invariants by using the type's copy and initialization operations. | [17. Copies](./17-structures-and-classes.md#copying-records) |
| 3.4 | `ES.50` | Accept read-only input without forcing callers to discard `const`. | [8. Named casts](./8-type-conversions-and-casting.md#choosing-a-named-cast) |
| 3.5 | `E.28` | Carry the error with the result so another call cannot overwrite it. | [37. `expected`](./37-error-handling-exceptions-and-expected.md#combining-results) |
| 3.6 | `SF.7` | Keep a header from changing name lookup throughout the caller's file. | [40. Headers](./40-preprocessor-headers-and-modules.md#sharing-a-header) |
| 4.1 | `F.21` | Give related return values names in a record. | [10. Returning a record](./10-functions-and-overloading.md#a-function-with-two-results) |
| 4.2 | `Enum.3` | Keep state names in a scoped enumeration and convert codes at the boundary. | [16. `enum class`](./16-enumerations-and-type-aliases.md#naming-the-choices) |
| 4.3 | `ES.5` | Declare a lookup result in the branch that needs it. | [9. `if`](./9-control-flow.md#limiting-a-name-to-a-branch) |
| 4.4 | `Con.5` | Let one calculation serve both compile-time checks and runtime input. | [5. `static_assert`](./5-constants-and-compile-time-evaluation.md#checking-a-calculation) |
| 4.5 | `T.1` | Describe one operation over several types without duplicating the algorithm. | [25. Generic code](./25-templates-and-generic-programming.md#finding-a-range-of-values) |
| 4.6 | `T.10` | Express the operations a generic function requires from its arguments. | [26. Operations](./26-concepts-and-constraints.md#describing-an-operation) |
| 5.1 | `P.4` | Check a number before narrowing it and give failure its own representation. | [8. `in_range`](./8-type-conversions-and-casting.md#checking-a-narrower-type) |
| 5.2 | `P.10` | Return a new cell when transposing coordinates so the original remains available. | [17. Members](./17-structures-and-classes.md#returning-a-record) |
| 5.3 | `I.30` | Confine a raw file handle and its release convention to one owning type. | [23. Resource wrappers](./23-memory-management-and-raii.md#wrapping-a-resource) |
| 5.4 | `ES.22` | Introduce a local variable once you have its initial value. | [4. Local variables](./4-variables-and-initialization.md#giving-an-object-a-value) |
| 5.5 | `Per.7` | Use a named algorithm and a projection so the comparison stays visible to the optimizer. | [33. Projections](./33-algorithms.md#comparing-by-a-field) |
| 5.6 | `E.6` | Attach cleanup to lifetime so all exit paths release the resource. | [23. Cleanup](./23-memory-management-and-raii.md#cleanup-paths) |

</details>

## API design

These examples adapt Martin Reddy's *API Design for C++*, 2nd ed.,
to C++23. Pick a question from the caller's point of view.

| Question | Examples | Book chapters |
|---|---|---|
| Can I tell what the call promises? | [Return types](./6-type-deduction.md#decltype-and-return-types) · [Defaults](./10-functions-and-overloading.md#default-arguments-and-overloads) · [Stored text](./15-strings-and-string-views.md#keeping-a-view-valid) | 2, 4, 6–7 |
| Can the library change without breaking my program? | [Compatibility](./2-compilation-and-linking.md#changing-a-published-interface) · [Field order](./17-structures-and-classes.md#initializing-an-aggregate) · [Comparisons](./21-operator-overloading.md#equality-and-ordering) · [Pimpl](./40-preprocessor-headers-and-modules.md#hiding-an-implementation) | 3, 6, 8, 10 |
| Who chooses and owns the implementation? | [Wrapping a C handle](./23-memory-management-and-raii.md#owning-a-c-handle) · [Factories](./24-smart-pointers-and-ownership.md#choosing-an-implementation-at-runtime) | 3, 5–7 |
| How do I add a new behavior? | [Substitution](./20-inheritance-and-polymorphism.md#adding-a-delivery-method) · [Adapters](./26-concepts-and-constraints.md#describing-an-operation) · [Observers](./28-lambdas-and-function-objects.md#notifying-an-observer) | 3–5, 15 |
| Can I call it safely from another thread? | [A single queue operation](./43-concurrency-and-multithreading.md#sharing-mutable-state) · [Observer lifetime](./28-lambdas-and-function-objects.md#notifying-an-observer) | 9 |
| How do I verify the contract? | [Failed reservations](./19-encapsulation-and-access-control.md#testing-the-public-contract) · [Exception guarantees](./37-error-handling-exceptions-and-expected.md#exceptions-and-cleanup) · [Deadlines](./42-time-and-chrono.md#choosing-a-clock) | 4, 11–12 |
| How much work does the interface cost? | [Template instantiation](./25-templates-and-generic-programming.md#instantiation-and-cost) · [Comparing two implementations](./46-undefined-behavior-and-portability.md#measuring-a-useful-change) | 6, 8, 12 |

## Functional programming

These examples adapt ideas from Ivan Čukić's *Functional Programming
in C++* to the C++23 standard library.

1. [Separate calculation from output](./1-program-structure.md#keeping-calculation-separate-from-output). Test the result
   on a few boundary inputs without setting up a terminal or a file.
2. [Turn a budget into a predicate](./28-lambdas-and-function-objects.md#building-a-predicate). Capture the
   threshold once and pass the resulting rule to an algorithm.
3. [Compose a lazy pipeline](./34-ranges-and-views.md#building-a-pipeline). Select and transform
   prices, then decide whether to store the results.
4. [Keep failure in the result](./37-error-handling-exceptions-and-expected.md#combining-results). Use `and_then` for
   another step that may fail and `transform` for a plain calculation.
5. [Split a calculation between workers](./43-concurrency-and-multithreading.md#independent-work-and-one-result). Share
   immutable input and combine the returned values.

## Performance

| Question | Where to look |
|---|---|
| Do we need a copy, a borrow or a transfer? | [Type deduction](./6-type-deduction.md#values-and-references) · [Moves](./22-value-categories-and-move-semantics.md#keeping-or-giving-up-a-value) · [Shared ownership](./24-smart-pointers-and-ownership.md#the-cost-of-sharing) |
| Can we avoid an allocation? | [Substrings](./15-strings-and-string-views.md#reading-part-of-a-string) · [Vector capacity](./29-sequence-containers.md#size-and-capacity) · [Lazy views](./34-ranges-and-views.md#when-does-the-work-happen) |
| How much work does the result require? | [Searching and sorting](./33-algorithms.md#ordering-and-searching) · [Key lookups](./30-associative-and-unordered-containers.md#choosing-by-key) · [Generators](./45-coroutines-and-generators.md#choosing-a-producer) |
| Where can workers slow each other down? | [Lock scope](./43-concurrency-and-multithreading.md#sharing-mutable-state) · [Cache contention](./44-atomics-and-memory-model.md#updating-under-contention) |
| Did the change help? | [Choosing a clock](./42-time-and-chrono.md#choosing-a-clock) · [Optimized builds](./2-compilation-and-linking.md#build-time-and-runtime) · [Measurement checklist](./46-undefined-behavior-and-portability.md#measuring-a-useful-change) |

## Further reading

- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) gives the rationale behind the rule identifiers.
- [C++23 working draft N4950](https://timsong-cpp.github.io/cppwp/n4950/) describes the language and standard library requirements.
- [C++23 library and language features](https://en.cppreference.com/w/cpp/23.html) links to individual facilities and implementation support.
- [GCC 14 module options](https://gcc.gnu.org/onlinedocs/gcc-14.2.0/gcc/C_002b_002b-Modules.html) explains the build commands used in chapter 40.
