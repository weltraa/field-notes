# Go quick reference

Start with [a small program](./1-program-structure.md) or look up an operation below.
The examples use [Go 1.27.5](https://go.dev/dl/#go1.27.5)
and the standard library. No experimental features are needed.

[Contents](#contents) · [Run the examples](#trying-the-examples) · [API design](#api-design) · [Performance](#performance) · [Further reading](#further-reading)

## Contents

### Language fundamentals

| Chapter | Quick lookup |
|---|---|
| 1. [Program structure](./1-program-structure.md) | [First program](./1-program-structure.md#a-first-program) · [Run and build](./1-program-structure.md#running-a-file) · [Source files](./1-program-structure.md#reading-a-source-file) · [Formatting](./1-program-structure.md#blocks-and-line-breaks) |
| 2. [Types and zero values](./2-types-and-zero-values.md) | [Basic types](./2-types-and-zero-values.md#choosing-a-basic-type) · [Zero values](./2-types-and-zero-values.md#starting-at-zero) · [Nil](./2-types-and-zero-values.md#which-values-start-at-nil) · [Definitions and aliases](./2-types-and-zero-values.md#giving-a-type-a-name) |
| 3. [Variables, constants and iota](./3-variables-constants-and-iota.md) | [Declarations](./3-variables-constants-and-iota.md#declaring-and-assigning-variables) · [Scope](./3-variables-constants-and-iota.md#reusing-a-name) · [Constants](./3-variables-constants-and-iota.md#typed-and-untyped-constants) · [`iota`](./3-variables-constants-and-iota.md#numbering-choices-and-flags) |
| 4. [Operators and conversions](./4-operators-and-conversions.md) | [Arithmetic](./4-operators-and-conversions.md#division-and-remainders) · [Precedence](./4-operators-and-conversions.md#reading-an-expression) · [Conversions](./4-operators-and-conversions.md#checking-a-conversion) · [Bits](./4-operators-and-conversions.md#working-with-bits) |
| 5. [Control flow](./5-control-flow.md) | [`if`](./5-control-flow.md#keeping-a-name-inside-a-branch) · [`switch`](./5-control-flow.md#choosing-a-case) · [`for` and `range`](./5-control-flow.md#choosing-a-loop) · [Early exits](./5-control-flow.md#leaving-a-loop) |
| 6. [Functions and variadic arguments](./6-functions-and-variadic-arguments.md) | [Signatures](./6-functions-and-variadic-arguments.md#reading-a-signature) · [Copies](./6-functions-and-variadic-arguments.md#passing-a-value) · [Variadic calls](./6-functions-and-variadic-arguments.md#accepting-any-number-of-arguments) |
| 7. [Closures and defer](./7-closures-and-defer.md) | [Callbacks](./7-closures-and-defer.md#passing-a-rule) · [Closures](./7-closures-and-defer.md#keeping-state-between-calls) · [`defer`](./7-closures-and-defer.md#scheduling-a-call-on-return) |

### Collections, text and pointers

| Chapter | Quick lookup |
|---|---|
| 8. [Arrays](./8-arrays.md) | [Length and indices](./8-arrays.md#declaring-an-array) · [Copies](./8-arrays.md#copying-and-comparing-arrays) · [Grids](./8-arrays.md#rows-and-columns) |
| 9. [Slices](./9-slices.md) | [Length and capacity](./9-slices.md#length-and-capacity) · [`append`](./9-slices.md#growing-into-shared-space) · [`copy` and `Clone`](./9-slices.md#copying-elements) · [Retention](./9-slices.md#keeping-a-small-part) |
| 10. [Maps](./10-maps.md) | [Lookup](./10-maps.md#looking-up-a-key) · [Keys](./10-maps.md#choosing-a-key-and-updating-a-value) · [Iteration](./10-maps.md#visiting-keys-in-order) · [Cost](./10-maps.md#lookup-and-storage-costs) |
| 11. [Strings, bytes and runes](./11-strings-bytes-and-runes.md) | [Bytes and runes](./11-strings-bytes-and-runes.md#counting-bytes-and-runes) · [UTF-8](./11-strings-bytes-and-runes.md#handling-invalid-utf-8) · [Literals](./11-strings-bytes-and-runes.md#writing-text-and-bytes) · [Building strings](./11-strings-bytes-and-runes.md#building-and-keeping-text) |
| 12. [Pointers](./12-pointers.md) | [Addresses](./12-pointers.md#taking-and-following-an-address) · [`new` and `make`](./12-pointers.md#allocating-a-variable) · [Addressability](./12-pointers.md#what-has-an-address) |

### Structs, interfaces and generic code

| Chapter | Quick lookup |
|---|---|
| 13. [Structs and embedding](./13-structs-and-embedding.md) | [Fields and copies](./13-structs-and-embedding.md#defining-and-copying-a-struct) · [Composition](./13-structs-and-embedding.md#named-fields-and-embedding) · [Promotion](./13-structs-and-embedding.md#which-name-wins) |
| 14. [Methods and receivers](./14-methods-and-receivers.md) | [Value receivers](./14-methods-and-receivers.md#returning-a-new-value) · [Pointer receivers](./14-methods-and-receivers.md#updating-the-original) · [Receiver choice](./14-methods-and-receivers.md#choosing-a-receiver) · [Saved methods](./14-methods-and-receivers.md#method-values-and-expressions) |
| 15. [Interfaces and method sets](./15-interfaces-and-method-sets.md) | [Interfaces](./15-interfaces-and-method-sets.md#asking-for-one-operation) · [Method sets](./15-interfaces-and-method-sets.md#method-sets) · [Typed `nil`](./15-interfaces-and-method-sets.md#nil-interfaces) · [Assertions](./15-interfaces-and-method-sets.md#type-assertions-and-switches) |
| 16. [Generics and constraints](./16-generics-and-constraints.md) | [Inference](./16-generics-and-constraints.md#inferring-a-type-argument) · [Type sets](./16-generics-and-constraints.md#choosing-a-constraint) · [Generic methods](./16-generics-and-constraints.md#type-parameters-on-methods) · [Trade-offs](./16-generics-and-constraints.md#when-to-write-a-generic-function) |
| 17. [Iterators and algorithms](./17-iterators-and-algorithms.md) | [Search and sort](./17-iterators-and-algorithms.md#searching-a-slice) · [Iterators](./17-iterators-and-algorithms.md#yielding-values-on-demand) · [Sequences](./17-iterators-and-algorithms.md#choosing-a-sequence) |

### Errors, packages and the standard library

| Chapter | Quick lookup |
|---|---|
| 18. [Errors and wrapping](./18-errors-and-wrapping.md) | [Returns](./18-errors-and-wrapping.md#returning-an-error) · [Wrapping](./18-errors-and-wrapping.md#adding-context) · [Multiple errors](./18-errors-and-wrapping.md#keeping-more-than-one-failure) |
| 19. [Panic and recover](./19-panic-and-recover.md) | [Unwinding](./19-panic-and-recover.md#following-a-panic) · [`recover`](./19-panic-and-recover.md#where-recovery-works) · [Exit paths](./19-panic-and-recover.md#leaving-a-program) |
| 20. [Packages and modules](./20-packages-and-modules.md) | [Module layout](./20-packages-and-modules.md#starting-a-module) · [Imports](./20-packages-and-modules.md#packages-and-imports) · [Initialization](./20-packages-and-modules.md#before-main-runs) · [Dependencies](./20-packages-and-modules.md#managing-dependencies) |
| 21. [API design](./21-api-design.md) | [Contracts](./21-api-design.md#designing-the-first-call) · [Parameters](./21-api-design.md#choosing-a-parameter) · [Ownership](./21-api-design.md#what-can-a-caller-keep) · [Compatibility](./21-api-design.md#changing-a-published-api) |
| 22. [Standard library](./22-standard-library.md) | [Package index](./22-standard-library.md#finding-a-package) · [Command line](./22-standard-library.md#reading-command-line-arguments) · [Formatting](./22-standard-library.md#choosing-a-format) · [Time](./22-standard-library.md#instants-and-durations) |
| 23. [Files and streams](./23-files-and-streams.md) | [Readers](./23-files-and-streams.md#choosing-how-much-to-read) · [Lines](./23-files-and-streams.md#reading-one-line-at-a-time) · [Files](./23-files-and-streams.md#opening-and-closing-files) · [Writers](./23-files-and-streams.md#writing-and-flushing) |
| 24. [JSON and HTTP](./24-json-and-http.md) | [Encoding](./24-json-and-http.md#mapping-fields-to-json) · [Handlers](./24-json-and-http.md#checking-an-http-request) · [Clients](./24-json-and-http.md#sending-a-request) |

### Concurrency

| Chapter | Quick lookup |
|---|---|
| 25. [Goroutines](./25-goroutines.md) | [`go`](./25-goroutines.md#starting-a-goroutine) · [`WaitGroup`](./25-goroutines.md#waiting-for-several-tasks) · [Lifetime](./25-goroutines.md#when-does-a-worker-stop) |
| 26. [Channels](./26-channels.md) | [Send and receive](./26-channels.md#sending-an-order) · [Buffering](./26-channels.md#making-room-for-a-burst) · [Closing](./26-channels.md#nil-and-closed-channels) |
| 27. [Select and timers](./27-select-and-timers.md) | [Readiness](./27-select-and-timers.md#choosing-a-ready-case) · [`default`](./27-select-and-timers.md#trying-without-waiting) · [Timers](./27-select-and-timers.md#setting-a-time-limit) |
| 28. [Context and cancellation](./28-context-and-cancellation.md) | [Propagation](./28-context-and-cancellation.md#passing-a-context) · [Deadlines](./28-context-and-cancellation.md#waiting-for-an-order) · [Causes](./28-context-and-cancellation.md#explaining-cancellation) · [Values](./28-context-and-cancellation.md#request-scoped-data) |
| 29. [Concurrent pipelines](./29-concurrent-pipelines.md) | [Stages](./29-concurrent-pipelines.md#following-one-order) · [Worker pool](./29-concurrent-pipelines.md#bounding-the-work) · [Cancellation](./29-concurrent-pipelines.md#stopping-partway-through) · [Throughput](./29-concurrent-pipelines.md#choosing-a-limit) |
| 30. [Synchronization](./30-synchronization.md) | [`Mutex`](./30-synchronization.md#protecting-a-rule) · [Lock scope](./30-synchronization.md#how-much-belongs-under-a-lock) · [`Once`](./30-synchronization.md#doing-the-work-once) · [`Cond`](./30-synchronization.md#waiting-for-a-condition) |
| 31. [Atomics and the memory model](./31-atomics-and-the-memory-model.md) | [Ordering](./31-atomics-and-the-memory-model.md#publishing-a-result) · [Synchronization](./31-atomics-and-the-memory-model.md#which-operations-establish-order) · [Atomics](./31-atomics-and-the-memory-model.md#counting-completed-orders) · [Snapshots](./31-atomics-and-the-memory-model.md#publishing-several-fields) |

### Memory, testing and performance

| Chapter | Quick lookup |
|---|---|
| 32. [Stack, heap and garbage collection](./32-stack-heap-and-garbage-collection.md) | [Lifetime](./32-stack-heap-and-garbage-collection.md#stack-and-heap) · [Escape analysis](./32-stack-heap-and-garbage-collection.md#escape-analysis) · [Collection](./32-stack-heap-and-garbage-collection.md#following-live-data) · [GC settings](./32-stack-heap-and-garbage-collection.md#trading-memory-for-cpu-time) |
| 33. [Testing and fuzzing](./33-testing-and-fuzzing.md) | [Table tests](./33-testing-and-fuzzing.md#checking-several-cases) · [Examples](./33-testing-and-fuzzing.md#executable-examples) · [Fuzzing](./33-testing-and-fuzzing.md#checking-a-property) · [Timeouts](./33-testing-and-fuzzing.md#testing-a-deadline) · [Race detector](./33-testing-and-fuzzing.md#looking-for-races) |
| 34. [Benchmarks and allocations](./34-benchmarks-and-allocations.md) | [Baseline](./34-benchmarks-and-allocations.md#checking-the-result-first) · [`b.Loop`](./34-benchmarks-and-allocations.md#timing-the-operation) · [Allocations](./34-benchmarks-and-allocations.md#reading-the-columns) · [Comparison](./34-benchmarks-and-allocations.md#comparing-two-runs) |
| 35. [Profiling and tracing](./35-profiling-and-tracing.md) | [CPU](./35-profiling-and-tracing.md#finding-expensive-calls) · [Heap](./35-profiling-and-tracing.md#allocated-and-retained-bytes) · [Traces](./35-profiling-and-tracing.md#following-a-waiting-goroutine) · [Contention](./35-profiling-and-tracing.md#choosing-another-profile) |

## Trying the examples

Save a Go block under the filename shown above it. Most files
are independent programs. After [installing Go](https://go.dev/doc/install),
try the first one from a shell.

```sh
go version
gofmt -d packing.go
go vet packing.go
go run packing.go
```

- Compare standard output with the `// =>` comments. A line
  with several values shows one call to `fmt.Println`.
  `gofmt -d` shows formatting differences. `gofmt -w` applies them.
- Keep independent programs in separate directories when using
  `go test ./...` or `go run .`. Two `main` functions in one
  package would give us a duplicate declaration.
- [Chapter 20](./20-packages-and-modules.md#starting-a-module) builds a command and a
  library together. [Chapter 33](./33-testing-and-fuzzing.md) adds tests to that library
  and has one separate timeout test. Files ending in `_test.go`
  run with `go test`. The special `// Output:` comment in an
  example test lets Go check the answer.
- [Chapter 34](./34-benchmarks-and-allocations.md#checking-the-result-first) starts a second
  module. Keep it for the [profiles and trace](./35-profiling-and-tracing.md).
- For a standalone concurrent program try `go run -race packers.go`.
  For a module, use `go test -race ./...` on a supported platform.
  We checked the examples with Go 1.27.5 on Linux/amd64.

Open **Under the hood** for the reason behind a result or a
closer look at a cost. The language defines what an assignment
copies, for instance. The compiler decides whether it needs to
perform that copy. Layouts, growth policies and measurements
refer to the standard implementation unless stated otherwise.

## API design

Follow an order from the first function signature to a change
we can ship to existing callers.

| Question | Where to look |
|---|---|
| What does the caller supply and get back? | [Parameters and results](./6-functions-and-variadic-arguments.md#reading-a-signature) · [Units and aliases](./2-types-and-zero-values.md#giving-a-type-a-name) · [Useful zero values](./21-api-design.md#designing-the-first-call) |
| Can we keep the input or edit the result? | [Slices that share storage](./9-slices.md#growing-into-shared-space) · [Snapshots](./21-api-design.md#what-can-a-caller-keep) · [Borrowed bytes](./23-files-and-streams.md#reading-one-line-at-a-time) |
| How do we let the caller choose a behavior? | [A callback](./7-closures-and-defer.md#passing-a-rule) · [A small interface](./15-interfaces-and-method-sets.md#asking-for-one-operation) · [A generic algorithm](./16-generics-and-constraints.md#when-to-write-a-generic-function) |
| Which failures can callers recognize? | [Typed nil](./15-interfaces-and-method-sets.md#nil-interfaces) · [Wrapping](./18-errors-and-wrapping.md#adding-context) · [Cancellation causes](./28-context-and-cancellation.md#explaining-cancellation) |
| May two callers use the same value? | [Receiver choice](./14-methods-and-receivers.md#choosing-a-receiver) · [One locked operation](./30-synchronization.md#protecting-a-rule) · [Immutable snapshots](./31-atomics-and-the-memory-model.md#publishing-several-fields) |
| How do we keep existing clients working? | [Exports](./20-packages-and-modules.md#packages-and-imports) · [Compatibility](./21-api-design.md#changing-a-published-api) · [Executable documentation](./33-testing-and-fuzzing.md#executable-examples) |

## Performance

Start with a reproducible measurement. Follow the links for the
cost we suspect, then rerun the same measurement.

| Question | Where to look |
|---|---|
| How much does one call cost? | [Benchmark setup](./34-benchmarks-and-allocations.md#timing-the-operation) · [Time, bytes and allocations](./34-benchmarks-and-allocations.md#reading-the-columns) |
| What gets copied? | [Arrays](./8-arrays.md#copying-and-comparing-arrays) · [Slice capacity](./9-slices.md#length-and-capacity) · [Struct fields](./13-structs-and-embedding.md#defining-and-copying-a-struct) · [Interfaces](./15-interfaces-and-method-sets.md#nil-interfaces) |
| Can we do less work? | [Hash lookups](./10-maps.md#lookup-and-storage-costs) · [Searching and sorting](./17-iterators-and-algorithms.md#searching-a-slice) · [Stopping early](./17-iterators-and-algorithms.md#yielding-values-on-demand) |
| What keeps the data alive? | [Substrings](./11-strings-bytes-and-runes.md#building-and-keeping-text) · [Escape analysis](./32-stack-heap-and-garbage-collection.md#escape-analysis) · [GC targets](./32-stack-heap-and-garbage-collection.md#trading-memory-for-cpu-time) |
| What makes workers wait? | [Buffering](./26-channels.md#making-room-for-a-burst) · [Worker limits](./29-concurrent-pipelines.md#choosing-a-limit) · [Lock scope](./30-synchronization.md#how-much-belongs-under-a-lock) |
| Did we find the cause? | [CPU samples](./35-profiling-and-tracing.md#finding-expensive-calls) · [Live and allocated bytes](./35-profiling-and-tracing.md#allocated-and-retained-bytes) · [Scheduling and contention](./35-profiling-and-tracing.md#following-a-waiting-goroutine) |

## Further reading

- The [Go specification](https://go.dev/ref/spec) defines the language. The [memory model](https://go.dev/ref/mem) explains the ordering guarantees between goroutines.
- [Official downloads](https://go.dev/dl/), the [release history](https://go.dev/doc/devel/release) and [Go 1.27 release notes](https://go.dev/doc/go1.27) identify the stable toolchain and its changes.
- [Effective Go](https://go.dev/doc/effective_go), [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments) and [Go Doc Comments](https://go.dev/doc/comment) cover naming, formatting, interfaces and documentation.
- [Go Proverbs](https://go-proverbs.github.io/) collects Rob Pike's observations on simplicity, errors and concurrency.
- The [standard library](https://pkg.go.dev/std), [module reference](https://go.dev/ref/mod) and [go command](https://pkg.go.dev/cmd/go) document packages and builds.
- The [testing package](https://pkg.go.dev/testing), [fuzzing guide](https://go.dev/doc/security/fuzz/) and [race detector](https://go.dev/doc/articles/race_detector) explain the checks used in the examples.
- The [garbage collector guide](https://go.dev/doc/gc-guide) and [diagnostics guide](https://go.dev/doc/diagnostics) cover memory costs, profiles and traces.
