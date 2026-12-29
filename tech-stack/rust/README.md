# Rust quick reference

Start with [a small program](./1-program-structure.md) or look up a particular operation
below. The examples use [Rust 1.101.0](https://blog.rust-lang.org/2026/12/24/Rust-1.101.0/)
and the [2024 edition](https://doc.rust-lang.org/stable/edition-guide/rust-2024/index.html).
We use stable Rust and the standard library throughout.

[Contents](#contents) · [Run the examples](#trying-the-examples) · [Ownership](#following-a-value) · [API design](#api-design) · [Performance](#performance) · [References](#further-reading)

## Contents

### Language fundamentals

| Chapter | Quick lookup |
|---|---|
| 1. [Program structure](./1-program-structure.md) | [First program](./1-program-structure.md#a-first-program) · [Syntax](./1-program-structure.md#reading-the-syntax) · [Assertions](./1-program-structure.md#checking-a-calculation) |
| 2. [Compilation and Cargo](./2-compilation-and-cargo.md) | [`cargo new`](./2-compilation-and-cargo.md#starting-a-package) · [Commands](./2-compilation-and-cargo.md#choosing-a-command) · [Editions](./2-compilation-and-cargo.md#versions-and-editions) · [Build profiles](./2-compilation-and-cargo.md#building-for-speed) |
| 3. [Data types and limits](./3-data-types-and-limits.md) | [Integers](./3-data-types-and-limits.md#integers-and-widths) · [`f32` and `f64`](./3-data-types-and-limits.md#floating-point) · [`bool` and `char`](./3-data-types-and-limits.md#booleans-and-characters) |
| 4. [Variables and constants](./4-variables-and-constants.md) | [`let` and `mut`](./4-variables-and-constants.md#binding-a-value) · [Shadowing](./4-variables-and-constants.md#reusing-a-name) · [`const` and `static`](./4-variables-and-constants.md#naming-a-constant) |
| 5. [Operators and conversions](./5-operators-and-conversions.md) | [Arithmetic](./5-operators-and-conversions.md#arithmetic-and-comparisons) · [Overflow](./5-operators-and-conversions.md#choosing-an-overflow-policy) · [`From`, `TryFrom` and `as`](./5-operators-and-conversions.md#converting-numbers) |
| 6. [Control flow](./6-control-flow.md) | [`if` and `match`](./6-control-flow.md#choosing-a-branch) · [Ranges and loops](./6-control-flow.md#choosing-a-loop) · [`break` and labels](./6-control-flow.md#leaving-a-loop) |
| 7. [Functions](./7-functions.md) | [Parameters](./7-functions.md#reading-a-signature) · [Blocks and returns](./7-functions.md#returning-a-value) · [By value or by reference](./7-functions.md#choosing-a-parameter) |

### Memory and ownership

| Chapter | Quick lookup |
|---|---|
| 8. [Stack, heap and memory layout](./8-stack-heap-and-memory-layout.md) | [Stack and heap](./8-stack-heap-and-memory-layout.md#following-the-storage) · [`size_of` and capacity](./8-stack-heap-and-memory-layout.md#measuring-a-value) · [Layout](./8-stack-heap-and-memory-layout.md#alignment-and-padding) · [Byte order](./8-stack-heap-and-memory-layout.md#choosing-a-byte-order) |
| 9. [Ownership and move semantics](./9-ownership-and-move-semantics.md) | [Moves](./9-ownership-and-move-semantics.md#following-a-move) · [`Copy` and `Clone`](./9-ownership-and-move-semantics.md#keeping-two-values) · [Partial moves](./9-ownership-and-move-semantics.md#moving-part-of-a-value) |
| 10. [References and borrowing](./10-references-and-borrowing.md) | [`&T` and `&mut T`](./10-references-and-borrowing.md#shared-and-exclusive-access) · [Borrow duration](./10-references-and-borrowing.md#finding-the-last-use) · [Reborrowing](./10-references-and-borrowing.md#passing-a-mutable-reference-again) · [`split_at_mut`](./10-references-and-borrowing.md#borrowing-separate-parts) |
| 11. [Lifetimes](./11-lifetimes.md) | [Elision](./11-lifetimes.md#returning-a-borrowed-value) · [Named lifetimes](./11-lifetimes.md#choosing-between-inputs) · [Borrowed structs](./11-lifetimes.md#storing-a-reference) · [`'static`](./11-lifetimes.md#reading-lifetime-bounds) |
| 12. [Drop and resource management](./12-drop-and-resource-management.md) | [`Drop`](./12-drop-and-resource-management.md#watching-cleanup) · [`drop` and guards](./12-drop-and-resource-management.md#releasing-something-early) · [`take` and `replace`](./12-drop-and-resource-management.md#taking-a-field) |

### Data, patterns and collections

| Chapter | Quick lookup |
|---|---|
| 13. [Tuples, arrays and slices](./13-tuples-arrays-and-slices.md) | [Tuples and arrays](./13-tuples-arrays-and-slices.md#grouping-values) · [Slices and indexing](./13-tuples-arrays-and-slices.md#borrowing-a-range) · [Windows and chunks](./13-tuples-arrays-and-slices.md#splitting-a-slice) |
| 14. [Strings and UTF-8](./14-strings-and-utf-8.md) | [Bytes and characters](./14-strings-and-utf-8.md#counting-text) · [`String` and `&str`](./14-strings-and-utf-8.md#choosing-who-owns-the-bytes) · [Appending and formatting](./14-strings-and-utf-8.md#building-a-string) |
| 15. [Structs and methods](./15-structs-and-methods.md) | [Fields and updates](./15-structs-and-methods.md#defining-a-record) · [`impl` and `self`](./15-structs-and-methods.md#adding-methods) · [Tuple and unit structs](./15-structs-and-methods.md#giving-a-value-a-distinct-type) |
| 16. [Enums and pattern matching](./16-enums-and-pattern-matching.md) | [Variants](./16-enums-and-pattern-matching.md#giving-each-case-its-data) · [Ranges, guards and bindings](./16-enums-and-pattern-matching.md#reading-a-pattern) · [`if let` and `let else`](./16-enums-and-pattern-matching.md#handling-one-case) |
| 17. [Option](./17-option.md) | [`Some` and `None`](./17-option.md#asking-for-a-value) · [`map`, `and_then` and `?`](./17-option.md#combining-optional-steps) · [Defaults](./17-option.md#borrowing-before-a-fallback) |
| 18. [Result and error handling](./18-result-and-error-handling.md) | [`?` and conversions](./18-result-and-error-handling.md#propagating-an-error) · [Custom errors](./18-result-and-error-handling.md#describing-a-failure) · [`transpose`](./18-result-and-error-handling.md#keeping-absence-separate) · [Panics](./18-result-and-error-handling.md#choosing-when-to-panic) |
| 19. [Vectors and queues](./19-vectors-and-queues.md) | [`Vec`](./19-vectors-and-queues.md#length-and-capacity) · [Removal and sorting](./19-vectors-and-queues.md#removing-elements) · [`VecDeque`](./19-vectors-and-queues.md#serving-a-queue) |
| 20. [Maps, sets and heaps](./20-maps-sets-and-heaps.md) | [Lookup costs](./20-maps-sets-and-heaps.md#choosing-by-key) · [`entry`](./20-maps-sets-and-heaps.md#counting-with-one-lookup) · [Sets and ranges](./20-maps-sets-and-heaps.md#reporting-distinct-values) · [`BinaryHeap`](./20-maps-sets-and-heaps.md#taking-the-next-job) |

### Generic and functional programming

| Chapter | Quick lookup |
|---|---|
| 21. [Generics](./21-generics.md) | [Type parameters](./21-generics.md#inferring-a-type) · [Generic structs](./21-generics.md#implementing-a-generic-type) · [Const generics](./21-generics.md#making-the-length-a-parameter) |
| 22. [Traits and bounds](./22-traits-and-bounds.md) | [`trait` and `impl`](./22-traits-and-bounds.md#describing-behavior) · [Bounds and `where`](./22-traits-and-bounds.md#requiring-operations) · [Associated types](./22-traits-and-bounds.md#choosing-an-associated-type) · [Coherence](./22-traits-and-bounds.md#where-an-implementation-belongs) |
| 23. [Standard traits and conversions](./23-standard-traits-and-conversions.md) | [Common traits](./23-standard-traits-and-conversions.md#choosing-a-trait) · [`From` and `TryFrom`](./23-standard-traits-and-conversions.md#converting-an-owned-value) · [`FromStr` and `Display`](./23-standard-traits-and-conversions.md#reading-and-printing-a-value) · [`AsRef` and `Borrow`](./23-standard-traits-and-conversions.md#offering-a-borrowed-view) |
| 24. [Trait objects and dispatch](./24-trait-objects-and-dispatch.md) | [Generics, `impl` and `dyn`](./24-trait-objects-and-dispatch.md#choosing-a-form) · [Trait objects](./24-trait-objects-and-dispatch.md#calling-different-implementations) · [Dyn compatibility](./24-trait-objects-and-dispatch.md#checking-a-trait) · [Object lifetimes](./24-trait-objects-and-dispatch.md#keeping-a-borrowed-implementation) |
| 25. [Closures and function pointers](./25-closures-and-function-pointers.md) | [`fn` pointers](./25-closures-and-function-pointers.md#passing-a-function) · [`move`](./25-closures-and-function-pointers.md#capturing-a-value) · [`Fn`, `FnMut` and `FnOnce`](./25-closures-and-function-pointers.md#choosing-a-call-trait) |
| 26. [Iterators and functional programming](./26-iterators-and-functional-programming.md) | [Borrow or consume](./26-iterators-and-functional-programming.md#choosing-what-to-yield) · [Adapters and consumers](./26-iterators-and-functional-programming.md#building-a-lazy-pipeline) · [Returning an iterator](./26-iterators-and-functional-programming.md#returning-an-iterator) · [`collect` and `try_fold`](./26-iterators-and-functional-programming.md#stopping-on-failure) · [`Iterator::next`](./26-iterators-and-functional-programming.md#writing-an-iterator) |

### Shared ownership and interior mutability

| Chapter | Quick lookup |
|---|---|
| 27. [Smart pointers](./27-smart-pointers.md) | [Pointer costs](./27-smart-pointers.md#choosing-an-owner) · [`Box`](./27-smart-pointers.md#giving-a-recursive-type-a-size) · [`Rc`, `Arc` and `Weak`](./27-smart-pointers.md#sharing-a-snapshot) · [`Cow`](./27-smart-pointers.md#copying-only-on-a-change) |
| 28. [Interior mutability](./28-interior-mutability.md) | [Cells and locks](./28-interior-mutability.md#choosing-a-cell) · [`Cell`](./28-interior-mutability.md#updating-a-count) · [`RefCell`](./28-interior-mutability.md#checking-borrows-at-runtime) · [`OnceLock` and `LazyLock`](./28-interior-mutability.md#initializing-on-demand) |

### Crates, tools and I/O

| Chapter | Quick lookup |
|---|---|
| 29. [Modules and crates](./29-modules-and-crates.md) | [`mod` and `use`](./29-modules-and-crates.md#reading-a-module-tree) · [Visibility](./29-modules-and-crates.md#limiting-access) · [Library and binary](./29-modules-and-crates.md#separating-the-files) |
| 30. [Dependencies, features and workspaces](./30-dependencies-features-and-workspaces.md) | [Versions and lockfiles](./30-dependencies-features-and-workspaces.md#reading-a-dependency) · [Workspace layout](./30-dependencies-features-and-workspaces.md#building-two-packages) · [Features and `cfg`](./30-dependencies-features-and-workspaces.md#making-an-option-additive) |
| 31. [Input, output and files](./31-input-output-and-files.md) | [I/O traits](./31-input-output-and-files.md#choosing-a-stream) · [Reusing a buffer](./31-input-output-and-files.md#reading-line-by-line) · [Paths and files](./31-input-output-and-files.md#working-with-files) · [Output](./31-input-output-and-files.md#formatting-a-line) |
| 32. [Testing and documentation](./32-testing-and-documentation.md) | [Unit tests](./32-testing-and-documentation.md#testing-the-boundary-cases) · [Integration tests](./32-testing-and-documentation.md#testing-as-a-caller) · [Rustdoc](./32-testing-and-documentation.md#writing-examples-that-run) · [Test isolation](./32-testing-and-documentation.md#diagnosing-a-failure) |
| 33. [Macros](./33-macros.md) | [Macro forms](./33-macros.md#choosing-between-a-function-and-a-macro) · [`macro_rules!`](./33-macros.md#repeating-a-pattern) · [Procedural macros](./33-macros.md#expanding-tokens-in-another-crate) |

### Concurrency and asynchronous code

| Chapter | Quick lookup |
|---|---|
| 34. [Threads and channels](./34-threads-and-channels.md) | [`spawn` and `join`](./34-threads-and-channels.md#starting-a-worker) · [Scoped threads](./34-threads-and-channels.md#borrowing-from-the-caller) · [Channels](./34-threads-and-channels.md#sending-a-value) |
| 35. [Shared state, Send and Sync](./35-shared-state-send-and-sync.md) | [`Send` and `Sync`](./35-shared-state-send-and-sync.md#reading-the-thread-bounds) · [`Arc<Mutex<T>>`](./35-shared-state-send-and-sync.md#protecting-an-invariant) · [Atomics](./35-shared-state-send-and-sync.md#counting-events) · [Memory ordering](./35-shared-state-send-and-sync.md#choosing-an-ordering) |
| 36. [Futures and async/await](./36-futures-and-async-await.md) | [`async` and `await`](./36-futures-and-async-await.md#calling-an-async-function) · [Polling and waking](./36-futures-and-async-await.md#waking-a-waiting-task) · [`Pin` and captures](./36-futures-and-async-await.md#keeping-state-across-a-wait) · [Scheduling and cancellation](./36-futures-and-async-await.md#choosing-how-to-wait) |

### Safety, interfaces and performance

| Chapter | Quick lookup |
|---|---|
| 37. [Unsafe Rust](./37-unsafe-rust.md) | [`unsafe` boundaries](./37-unsafe-rust.md#locating-the-obligation) · [Pointers and bounds](./37-unsafe-rust.md#checking-a-raw-read) · [`from_raw_parts`](./37-unsafe-rust.md#borrowing-a-different-view) · [Soundness](./37-unsafe-rust.md#reviewing-a-safe-wrapper) |
| 38. [Foreign function interfaces](./38-foreign-function-interfaces.md) | [`unsafe extern` and `CStr`](./38-foreign-function-interfaces.md#calling-c-from-rust) · [Exported functions](./38-foreign-function-interfaces.md#calling-rust-from-c) · [`repr(C)` and ownership](./38-foreign-function-interfaces.md#agreeing-on-layout) · [Errors and unwinding](./38-foreign-function-interfaces.md#keeping-failures-inside-the-boundary) |
| 39. [Designing idiomatic APIs](./39-designing-idiomatic-apis.md) | [Naming and ownership](./39-designing-idiomatic-apis.md#starting-at-the-call-site) · [Invariants](./39-designing-idiomatic-apis.md#validating-at-construction) · [Options and builders](./39-designing-idiomatic-apis.md#making-choices-explicit) · [Compatibility](./39-designing-idiomatic-apis.md#changing-a-public-api) |
| 40. [Zero-cost abstractions and performance](./40-zero-cost-abstractions-and-performance.md) | [Zero-cost abstractions](./40-zero-cost-abstractions-and-performance.md#comparing-a-loop-and-an-iterator) · [Allocation costs](./40-zero-cost-abstractions-and-performance.md#spending-memory-deliberately) · [Measurement](./40-zero-cost-abstractions-and-performance.md#timing-the-right-work) · [Code generation](./40-zero-cost-abstractions-and-performance.md#trading-build-time-for-runtime) |

## Trying the examples

With a [Rust toolchain](https://rust-lang.org/tools/install/) and a
shell, save a Rust block under the filename shown above it. For
example, try the first program.

```sh
rustc --version
rustc --edition=2024 bags.rs
./bags
```

- Compare the output with the `// =>` comments. Assertions check
  results without printing anything on success.
- Most programs are independent. For [Cargo](./2-compilation-and-cargo.md), [library and binary targets](./29-modules-and-crates.md#separating-the-files),
  [workspaces](./30-dependencies-features-and-workspaces.md#building-two-packages), [tests](./32-testing-and-documentation.md) and
  [procedural macros](./33-macros.md#expanding-tokens-in-another-crate),
  follow the filenames and commands together in a fresh directory.
- Run [`source.rs`](./31-input-output-and-files.md#working-with-files) next to its own source.
  The [C examples](./38-foreign-function-interfaces.md) use a C library and the second one also
  needs a C compiler. The link commands target x86-64 Linux.
  The [timing example](./40-zero-cost-abstractions-and-performance.md#timing-the-right-work) also prints
  a duration that varies from run to run.
- Open **Under the hood** for the reason behind a result, a
  memory cost or a detail that can change across implementations.

We checked the examples with the Rust 1.101.0 toolchain on
x86-64 Linux, including Clippy and rustfmt. Inside a Cargo
project, try the following commands.

```sh
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

## Following a value

1. [Locate the bytes](./8-stack-heap-and-memory-layout.md#following-the-storage). Which part of a
   `String` moves when we pass it to the printer?
2. [Keep or transfer the label](./9-ownership-and-move-semantics.md#keeping-two-values). Decide
   whether the printer needs a copy, a view or the original.
3. [Find the last use](./10-references-and-borrowing.md#finding-the-last-use). Check when the
   clerk can edit the label again.
4. [Return a view](./11-lifetimes.md#storing-a-reference). See why a name can
   outlive a record while still borrowing its input.
5. [Release a resource](./12-drop-and-resource-management.md#releasing-something-early). Compare
   the end of a borrow with the end of a lock guard's lifetime.
6. [Share a snapshot](./27-smart-pointers.md#sharing-a-snapshot). Keep an old menu
   alive just long enough to finish printing.

## API design

Follow a value from the caller's first question to the next
release of the library. The rule names come from the
[Rust API Guidelines checklist](https://rust-lang.github.io/api-guidelines/checklist.html).

| Question | Examples | Guideline |
|---|---|---|
| What does this operation consume? | [Parameters](./7-functions.md#choosing-a-parameter) · [Conversion names](./39-designing-idiomatic-apis.md#starting-at-the-call-site) | `C-CONV` |
| Can I construct a bad value? | [Newtypes](./15-structs-and-methods.md#giving-a-value-a-distinct-type) · [Blank labels](./39-designing-idiomatic-apis.md#validating-at-construction) | `C-CTOR` · `C-STRUCT-PRIVATE` |
| Can I borrow what I already have? | [Slices](./13-tuples-arrays-and-slices.md#borrowing-a-range) · [Borrowed keys](./23-standard-traits-and-conversions.md#offering-a-borrowed-view) | `C-CONV-TRAITS` |
| Can I recover from a failed order? | [Error types](./18-result-and-error-handling.md#describing-a-failure) · [Optional input](./18-result-and-error-handling.md#keeping-absence-separate) | `C-GOOD-ERR` |
| Can I extend the library? | [Traits](./22-traits-and-bounds.md#describing-behavior) · [Implementation choices](./24-trait-objects-and-dispatch.md#choosing-a-form) · [Compatibility](./39-designing-idiomatic-apis.md#changing-a-public-api) | `C-SEALED` |
| Can I check the contract? | [Doctests](./32-testing-and-documentation.md#writing-examples-that-run) · [Safety conditions](./37-unsafe-rust.md#reviewing-a-safe-wrapper) | `C-FAILURE` |

## Performance

| Question | Where to look |
|---|---|
| How much storage belongs to this value? | [Inline and heap storage](./8-stack-heap-and-memory-layout.md#measuring-a-value) · [Vector capacity](./19-vectors-and-queues.md#length-and-capacity) |
| Can we avoid a copy? | [String views](./14-strings-and-utf-8.md#choosing-who-owns-the-bytes) · [Clone on write](./27-smart-pointers.md#copying-only-on-a-change) |
| Can we stop sooner? | [Lazy adapters](./26-iterators-and-functional-programming.md#building-a-lazy-pipeline) · [Fallible folds](./26-iterators-and-functional-programming.md#stopping-on-failure) |
| Are we using the right collection? | [Queues](./19-vectors-and-queues.md#serving-a-queue) · [Key lookups](./20-maps-sets-and-heaps.md#choosing-by-key) · [Priority](./20-maps-sets-and-heaps.md#taking-the-next-job) |
| What does this abstraction cost? | [Monomorphization](./21-generics.md#making-the-length-a-parameter) · [Dynamic dispatch](./24-trait-objects-and-dispatch.md#calling-different-implementations) · [Loops and iterators](./40-zero-cost-abstractions-and-performance.md#comparing-a-loop-and-an-iterator) |
| Where are the workers waiting? | [Bounded channels](./34-threads-and-channels.md#sending-a-value) · [Lock scope](./35-shared-state-send-and-sync.md#protecting-an-invariant) · [Async scheduling](./36-futures-and-async-await.md#choosing-how-to-wait) |
| Did the change help? | [Profiles](./2-compilation-and-cargo.md#building-for-speed) · [Measurement](./40-zero-cost-abstractions-and-performance.md#timing-the-right-work) · [Code generation](./40-zero-cost-abstractions-and-performance.md#trading-build-time-for-runtime) |

## Further reading

- [The Rust Programming Language](https://doc.rust-lang.org/stable/book/) introduces the language with longer examples.
- [The Rust Reference](https://doc.rust-lang.org/stable/reference/) describes language rules. The [standard library](https://doc.rust-lang.org/stable/std/) documents individual types, methods and guarantees.
- [The Cargo Book](https://doc.rust-lang.org/stable/cargo/) covers manifests, dependencies and builds. [The Edition Guide](https://doc.rust-lang.org/stable/edition-guide/) explains edition changes.
- [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/) covers public interfaces. [The rustdoc book](https://doc.rust-lang.org/stable/rustdoc/) explains how to document them.
- [Clippy](https://doc.rust-lang.org/stable/clippy/) explains lint groups and usage. [rustfmt](https://github.com/rust-lang/rustfmt) implements the [Rust Style Guide](https://doc.rust-lang.org/stable/style-guide/).
- [The Rustonomicon](https://doc.rust-lang.org/stable/nomicon/) discusses unsafe abstractions. Check the relevant [pointer contracts](https://doc.rust-lang.org/stable/std/ptr/) before using raw memory.
- [Rust release notes](https://doc.rust-lang.org/stable/releases.html) list changes by compiler version.
