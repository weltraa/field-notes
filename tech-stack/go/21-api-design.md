<a id="readme-top"></a>

## API design

Start with the call we'd like to write. In
`packing.Boxes(13)`, the [package name](./20-packages-and-modules.md) already tells us
the subject. `packing.PackingBoxes` would make the reader say
it twice. The harder questions concern what a caller may keep,
change or rely on later.

### Designing the first call

Suppose we keep a list of drinks in the order they arrive.
The kitchen wants to review the list without disturbing it.

`queue.go`

```go
package main

import (
	"fmt"
	"slices"
)

// Queue holds drink orders in arrival order.
// The zero value is an empty queue.
// A Queue must not be copied after first use.
type Queue struct {
	items []string
}

// Add appends a drink to the end of q.
func (q *Queue) Add(drink string) {
	q.items = append(q.items, drink)
}

// Orders returns a snapshot in arrival order.
// It returns nil for a queue that has never held an order.
func (q *Queue) Orders() []string {
	return slices.Clone(q.items)
}

func main() {
	var q Queue
	q.Add("tea")
	copyOfOrders := q.Orders()
	copyOfOrders[0] = "milk"
	fmt.Println(copyOfOrders, q.Orders()) // => [milk] [tea]
}
```

A caller can use the zero value. If every instance needs a
valid destination, use a constructor such as `New(w io.Writer)`.
Return a concrete type when callers will use its methods. Put
the constructor in the package so it reads naturally as
`printer.New(w)`.

The snapshot costs O(n) time and space for the string values.
Strings are immutable, so sharing their bytes is safe. A slice
of mutable records might need a deeper copy. The queue supports
one caller at a time. To allow overlapping calls, protect both
`Add` and the copy in `Orders` with [the same lock](./30-synchronization.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing a parameter

| What does the operation need? | A useful starting point |
|---|---|
| A small value such as a price | Pass it by value. Use a [defined type](./2-types-and-zero-values.md) if units matter. |
| One operation on an existing object | Ask for the smallest useful [interface](./15-interfaces-and-method-sets.md), often one already in the standard library. |
| A policy such as which orders to accept | Take a [function](./7-closures-and-defer.md#passing-a-rule). Document when and how often we call it. |
| Several related optional settings | A struct with named fields and useful defaults. Say what zero means. |
| One algorithm relating input and output types | Consider a [type parameter](./16-generics-and-constraints.md). |
| Cancellation of ongoing work | Put [context.Context](./28-context-and-cancellation.md) first and pass it on. |

**Where does a new interface belong?** If the kitchen only
calls `Orders() []string`, the kitchen can describe that method
in its own package. A printer that never reads the queue needn't
know about it. Start with a real caller before introducing an
interface just for tests.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### What can a caller keep?

Compare three ways of reading the queue.

| API | Cost and contract |
|---|---|
| `Orders() []string` as above | Caller owns a copy. Later appends can't change it. |
| A borrowed slice | Constant-time view. Document what invalidates it and whether callers may edit it. Limiting [capacity](./9-slices.md) doesn't protect elements. |
| An [iterator](./17-iterators-and-algorithms.md) | The caller can stop early. Specify whether it sees a snapshot or live changes. |

The same question arises for input. `io.Writer.Write` promises
to finish using the supplied bytes during the call. A writer
that queues them for later must make a copy. Document who closes
a file, who stops a worker and whether methods may overlap.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Changing a published API

- Keep existing function signatures intact. A new function can
  take extra parameters. Adding a method to a public interface
  can break every external implementation.
- Keep fields private when callers could violate an invariant.
  Adding a slice field can break comparisons and map keys even
  if the field is private.
- Preserve documented [error matches](./18-errors-and-wrapping.md#adding-context),
  ordering, zero values and ownership rules. Code can still
  compile after a change that breaks a caller's assumptions.
- Write [doc comments](https://go.dev/doc/comment) as sentences
  starting with the exported name. Check the result with `go doc`.
  Turn a small client into an [example test](./33-testing-and-fuzzing.md#executable-examples)
  to keep its output current.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [20. Packages and modules](./20-packages-and-modules.md) · [Contents](./README.md#contents) · [22. Standard library](./22-standard-library.md) →
