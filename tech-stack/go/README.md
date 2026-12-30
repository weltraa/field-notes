<a id='top'></a>

<br />
<div align='center'>
  <img src='../../assets/logos/Go.svg' alt='Go' width='120'>

  <h1>Go 1.27.5</h1>
</div>

> “Go — a statically typed, compiled language often described as C for
> the 21st century.”
>
> — Jeff Delaney, [*Go in 100 Seconds*][video]

[video]: https://youtu.be/446E-r0rXHI

<details>
  <summary>Table of Contents</summary>
  <a id='contents'></a>
  <p><strong>Language fundamentals</strong></p>
  <ol>
    <li>
      <a href='./01-program-structure.md'>Program structure</a>
    </li>
    <li>
      <a href='./02-types-and-zero-values.md'>Types and zero values</a>
    </li>
    <li>
      <a href='./03-variables-constants-and-iota.md'>
        Variables, constants and iota
      </a>
    </li>
    <li>
      <a href='./04-operators-and-conversions.md'>Operators and conversions</a>
    </li>
    <li>
      <a href='./05-control-flow.md'>Control flow</a>
    </li>
    <li>
      <a href='./06-functions-and-variadic-arguments.md'>
        Functions and variadic arguments
      </a>
    </li>
    <li>
      <a href='./07-closures-and-defer.md'>Closures and defer</a>
    </li>
  </ol>
  <p><strong>Collections, text and pointers</strong></p>
  <ol start='8'>
    <li>
      <a href='./08-arrays.md'>Arrays</a>
    </li>
    <li>
      <a href='./09-slices.md'>Slices</a>
    </li>
    <li>
      <a href='./10-maps.md'>Maps</a>
    </li>
    <li>
      <a href='./11-strings-bytes-and-runes.md'>Strings, bytes and runes</a>
    </li>
    <li>
      <a href='./12-pointers.md'>Pointers</a>
    </li>
  </ol>
  <p><strong>Structs, interfaces and generic code</strong></p>
  <ol start='13'>
    <li>
      <a href='./13-structs-and-embedding.md'>Structs and embedding</a>
    </li>
    <li>
      <a href='./14-methods-and-receivers.md'>Methods and receivers</a>
    </li>
    <li>
      <a href='./15-interfaces-and-method-sets.md'>
        Interfaces and method sets
      </a>
    </li>
    <li>
      <a href='./16-generics-and-constraints.md'>Generics and constraints</a>
    </li>
    <li>
      <a href='./17-iterators-and-algorithms.md'>Iterators and algorithms</a>
    </li>
  </ol>
  <p><strong>Errors, packages and the standard library</strong></p>
  <ol start='18'>
    <li>
      <a href='./18-errors-and-wrapping.md'>Errors and wrapping</a>
    </li>
    <li>
      <a href='./19-panic-and-recover.md'>Panic and recover</a>
    </li>
    <li>
      <a href='./20-packages-and-modules.md'>Packages and modules</a>
    </li>
    <li>
      <a href='./21-api-design.md'>API design</a>
    </li>
    <li>
      <a href='./22-standard-library.md'>Standard library</a>
    </li>
    <li>
      <a href='./23-files-and-streams.md'>Files and streams</a>
    </li>
    <li>
      <a href='./24-json-and-http.md'>JSON and HTTP</a>
    </li>
  </ol>
  <p><strong>Concurrency</strong></p>
  <ol start='25'>
    <li>
      <a href='./25-goroutines.md'>Goroutines</a>
    </li>
    <li>
      <a href='./26-channels.md'>Channels</a>
    </li>
    <li>
      <a href='./27-select-and-timers.md'>Select and timers</a>
    </li>
    <li>
      <a href='./28-context-and-cancellation.md'>Context and cancellation</a>
    </li>
    <li>
      <a href='./29-concurrent-pipelines.md'>Concurrent pipelines</a>
    </li>
    <li>
      <a href='./30-synchronization.md'>Synchronization</a>
    </li>
    <li>
      <a href='./31-atomics-and-the-memory-model.md'>
        Atomics and the memory model
      </a>
    </li>
  </ol>
  <p><strong>Memory, testing and performance</strong></p>
  <ol start='32'>
    <li>
      <a href='./32-stack-heap-and-garbage-collection.md'>
        Stack, heap and garbage collection
      </a>
    </li>
    <li>
      <a href='./33-testing-and-fuzzing.md'>Testing and fuzzing</a>
    </li>
    <li>
      <a href='./34-benchmarks-and-allocations.md'>
        Benchmarks and allocations
      </a>
    </li>
    <li>
      <a href='./35-profiling-and-tracing.md'>Profiling and tracing</a>
    </li>
  </ol>
  <p align='right'>(<a href='#top'>back to top</a>)</p>
</details>

[Running the examples](#running-the-examples) · [API design](#api-design) ·
[Performance](#performance) · [Further reading](#further-reading)

## Running the examples

The examples use [Go 1.27.5](https://go.dev/dl/#go1.27.5) and the standard
library. Superscripts mark the release that introduced a feature or
guarantee. Implementation details and measurements refer to the standard
Go toolchain on Linux/amd64.

Save the [first program](./01-program-structure.md) as `main.go`. Keep
independent programs in separate directories so each package has one
`main` function.

```sh
go version
gofmt -d main.go
go vet main.go
go run main.go
```

`gofmt -d` shows formatting differences. Use `gofmt -w` to apply them.
Compare standard output with the `// =>` comments. For a standalone
concurrent program, use `go run -race main.go` on a [supported system][race].

Two projects span multiple chapters.

- Create the [`report` module](./20-packages-and-modules.md) before
  adding its [tests](./33-testing-and-fuzzing.md). Run `go test ./...`
  from the module root. The deadline test runs separately.
- Keep the [`labels` benchmarks](./34-benchmarks-and-allocations.md)
  for the [profiles and trace](./35-profiling-and-tracing.md).

[race]: https://go.dev/doc/articles/race_detector

<p align='right'>(<a href='#top'>back to top</a>)</p>

## API design

- **What does the call promise?** Start with [parameters and results][params],
  [units and aliases][units] and [useful zero values][zero].
- **Who owns the data?** Check [shared storage][slices],
  [snapshots][snapshots] and [borrowed bytes][bytes].
- **How can callers supply behavior?** Choose a [callback][callback],
  a [small interface][interface] or a [generic algorithm][generic].
- **Which failures can callers recognize?** Review [typed nil][nil],
  [error wrapping][wrap] and [cancellation causes][cause].
- **Can calls overlap?** Check [receivers][receiver], [lock scope][lock]
  and [immutable snapshots][immutable].
- **What could break existing clients?** Review [exports][exports],
  [compatibility][compatibility] and [executable examples][example].

[params]: ./06-functions-and-variadic-arguments.md#reading-a-signature
[units]: ./02-types-and-zero-values.md#giving-a-type-a-name
[zero]: ./21-api-design.md#designing-the-first-call
[slices]: ./09-slices.md#growing-into-shared-space
[snapshots]: ./21-api-design.md#what-can-a-caller-keep
[bytes]: ./23-files-and-streams.md#reading-one-line-at-a-time
[callback]: ./07-closures-and-defer.md#passing-a-rule
[interface]: ./15-interfaces-and-method-sets.md#asking-for-one-operation
[generic]: ./16-generics-and-constraints.md#when-to-write-a-generic-function
[nil]: ./15-interfaces-and-method-sets.md#nil-interfaces
[wrap]: ./18-errors-and-wrapping.md#adding-context
[cause]: ./28-context-and-cancellation.md#explaining-cancellation
[receiver]: ./14-methods-and-receivers.md#choosing-a-receiver
[lock]: ./30-synchronization.md#protecting-a-rule
[immutable]: ./31-atomics-and-the-memory-model.md#publishing-several-fields
[exports]: ./20-packages-and-modules.md#packages-and-imports
[compatibility]: ./21-api-design.md#changing-a-published-api
[example]: ./33-testing-and-fuzzing.md#executable-examples

<p align='right'>(<a href='#top'>back to top</a>)</p>

## Performance

- **How much does one call cost?** Set up a [benchmark][bench] and read
  the [time and allocation columns][columns].
- **What gets copied?** Compare [arrays][arrays], [slices][capacity],
  [struct fields][fields] and [interfaces][interfaces].
- **Can we do less work?** Consider [hash lookups][hash], [search and
  sort][algorithms] and [stopping iteration early][iter].
- **What keeps data alive?** Inspect [substrings][text],
  [escaping values][escape] and [garbage collection targets][gc].
- **What makes workers wait?** Examine [buffers][buffer],
  [worker limits][workers] and [critical sections][scope].
- **What explains a measurement?** Follow [CPU samples][cpu],
  [allocated and live bytes][memory] or [goroutine scheduling][trace].

[bench]: ./34-benchmarks-and-allocations.md#timing-the-operation
[columns]: ./34-benchmarks-and-allocations.md#reading-the-columns
[arrays]: ./08-arrays.md#copying-and-comparing-arrays
[capacity]: ./09-slices.md#length-and-capacity
[fields]: ./13-structs-and-embedding.md#defining-and-copying-a-struct
[interfaces]: ./15-interfaces-and-method-sets.md#nil-interfaces
[hash]: ./10-maps.md#lookup-and-storage-costs
[algorithms]: ./17-iterators-and-algorithms.md#searching-a-slice
[iter]: ./17-iterators-and-algorithms.md#yielding-values-on-demand
[text]: ./11-strings-bytes-and-runes.md#building-and-keeping-text
[escape]: ./32-stack-heap-and-garbage-collection.md#escape-analysis
[gc]: ./32-stack-heap-and-garbage-collection.md#trading-memory-for-cpu-time
[buffer]: ./26-channels.md#making-room-for-a-burst
[workers]: ./29-concurrent-pipelines.md#choosing-a-limit
[scope]: ./30-synchronization.md#how-much-belongs-under-a-lock
[cpu]: ./35-profiling-and-tracing.md#finding-expensive-calls
[memory]: ./35-profiling-and-tracing.md#allocated-and-retained-bytes
[trace]: ./35-profiling-and-tracing.md#following-a-waiting-goroutine

<p align='right'>(<a href='#top'>back to top</a>)</p>

## Further reading

- [Go specification](https://go.dev/ref/spec)
- [Go memory model](https://go.dev/ref/mem)
- [Go 1.27 release notes](https://go.dev/doc/go1.27)
- [Release history](https://go.dev/doc/devel/release)
- [Effective Go](https://go.dev/doc/effective_go)
- [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments)
- [Go Doc Comments](https://go.dev/doc/comment)
- [Go Proverbs](https://go-proverbs.github.io/) by Rob Pike

[Go logo](https://go.dev/blog/go-brand) © The Go Authors.
Go and the Go logo are [trademarks of Google](https://go.dev/brand).

<p align='right'>(<a href='#top'>back to top</a>)</p>
