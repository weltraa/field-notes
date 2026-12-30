<a id='top'></a>

## API design

An API defines what callers can rely on. Read a call with its package
qualifier. In [`pages.Count(23)`](./20-packages-and-modules.md), the
package names the subject and the function names the operation.

### Designing the first call

Make the zero value useful when possible. Document the order of results,
whether callers may keep them and whether calls may overlap.

```go
package main

import (
	"fmt"
	"slices"
)

// Log records entries in insertion order. Its zero value is ready to use.
// A Log must not be copied after first use or used concurrently.
type Log struct {
	entries []string
}

// Add appends an entry to l.
func (l *Log) Add(s string) {
	l.entries = append(l.entries, s)
}

// Entries returns a snapshot in insertion order, or nil for an empty log.
func (l *Log) Entries() []string {
	return slices.Clone(l.entries)
}

func main() {
	var log Log
	log.Add("start")
	snapshot := log.Entries()
	snapshot[0] = "end"
	fmt.Println(snapshot, log.Entries()) // => [end] [start]
}
```

If every instance needs a valid destination, a constructor such as
`printer.New(w)` can require an `io.Writer`. Return a concrete type when
callers need its methods. To support concurrent calls on `Log`, protect
both the append and the copy with [the same lock](./30-synchronization.md).

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Choosing a parameter

| Need | Starting point |
|---|---|
| A small value with units | A defined type passed by value |
| One operation on an object | A small interface such as `io.Reader` |
| A rule supplied by the caller | A function with a documented call policy |
| Related settings | A struct with named fields and documented defaults |
| A relation between input and result types | A type parameter |
| Cancellation | A `context.Context` as the first parameter |

Define an [interface](./15-interfaces-and-method-sets.md) where it is
consumed. A caller that only reads the log can require `Entries() []string`
without depending on `Add`. A [callback](./07-closures-and-defer.md) can
suffice for one decision. Use [generics](./16-generics-and-constraints.md)
when the same algorithm should preserve a caller's type.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### What can a caller keep?

| Result | Contract |
|---|---|
| Snapshot | The caller owns a copy and can change it independently. |
| Borrowed slice | State what invalidates it and who may edit it. |
| Iterator | Specify whether traversal sees live changes or a snapshot. |

`slices.Clone` <sup>Go 1.21</sup> takes O(n) time and space for the string
values. Strings are immutable, so sharing their bytes is safe. A slice
of mutable records may require a deeper copy. Limiting a borrowed
[slice's capacity](./09-slices.md) still permits editing its elements.
An [iterator](./17-iterators-and-algorithms.md) lets the caller stop early.

Ownership matters for inputs too. `io.Writer.Write` cannot retain the
supplied slice. A writer that queues bytes for later must copy them.
Document who closes a file, stops a worker or cancels a request.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Changing a published API

- Keep existing signatures intact. Introduce a new function for extra
  parameters. Adding a method to an interface can break implementations.
- Keep fields private when callers could violate an invariant. Adding
  even a private slice field can make a struct unusable as a map key.
- Preserve [error matches](./18-errors-and-wrapping.md#adding-context),
  ordering, zero values and ownership rules. A change can break a
  caller's assumptions even when the program still compiles.
- Start [doc comments](https://go.dev/doc/comment) with the exported name.
  Check them with `go doc`. Turn a small client into an [example test][test]
  to keep the documented behavior current.

[test]: ./33-testing-and-fuzzing.md#executable-examples

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [20. Packages and modules](./20-packages-and-modules.md) ·
[Contents](./README.md#contents) ·
[22. Standard library](./22-standard-library.md) →
