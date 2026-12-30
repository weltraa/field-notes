<a id='top'></a>

## Iterators and algorithms

Choose an algorithm by the result you need. Sorting orders the entire
input. A search can often stop at the first match. An **iterator**
produces values as a loop needs them.

### Searching a slice

The `slices` package <sup>Go 1.21</sup> provides generic operations on
slices. `Sort` reorders the input. Clone it first to keep the original
order.

```go
package main

import (
	"fmt"
	"slices"
)

func main() {
	nums := []int{6, 2, 4, 4}
	sorted := slices.Clone(nums)
	slices.Sort(sorted)
	fmt.Println(sorted, nums) // => [2 4 4 6] [6 2 4 4]

	fmt.Println(slices.BinarySearch(sorted, 4)) // => 1 true
	fmt.Println(slices.BinarySearch(sorted, 5)) // => 3 false
}
```

`BinarySearch` requires sorted input. It returns the first matching
index or the insertion position if the target is absent. Inserting `5`
at index `3` would preserve order.

| Function in `slices` | Work for `n` elements |
|---|---|
| `Index(s, x)` | Up to `n` comparisons. Returns `-1` on a miss. |
| `Sort(s)` | O(n log n) worst-case comparisons in the standard library. |
| `BinarySearch(s, x)` | O(log n) comparisons once sorted. |
| `Insert(s, i, x)` | Shift the tail and possibly allocate a new array. |
| `Compact(s)` | Scan once to merge consecutive equal elements. |

Keep the returned slice from `Insert` or `Compact`. To group equal values
before compacting, sort first. A single lookup often costs less with a
scan. For many exact lookups, consider a [map](./10-maps.md).

For records, use `slices.SortFunc` with a comparison such as
`cmp.Compare(a.ID, b.ID)` <sup>Go 1.21</sup>. Subtracting two IDs can
overflow. Use `slices.SortStableFunc` to preserve the relative order of
records that compare equal.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Yielding values on demand

A `range` loop can consume an iterator function <sup>Go 1.23</sup>.
`iter.Seq[T]` names a function that takes a callback, `yield`. Each call
to `yield` runs the loop body with the supplied value.

```go
package main

import (
	"fmt"
	"iter"
)

func above(nums []int, limit int) iter.Seq[int] {
	return func(yield func(int) bool) {
		for _, n := range nums {
			if n > limit && !yield(n) {
				return
			}
		}
	}
}

func main() {
	nums := []int{4, 8, 9}
	for n := range above(nums, 6) {
		fmt.Println(n) // => 8
		break
	}
}
```

`break` makes `yield(8)` return false. The producer must stop yielding.
Calling `yield` again would panic. The loop never examines `9`.

`above` creates a [closure](./07-closures-and-defer.md) over the slice
and the limit. The search runs in the calling goroutine without a
channel or intermediate collection. The closure can retain the underlying
array and sees changes to its elements. Clone the slice for a snapshot.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Choosing a sequence

`iter.Seq2[K, V]` yields pairs. A loop can receive both values with
`for k, v := range seq`. The iterator helpers in `slices` and `maps`
<sup>Go 1.23</sup> let a loop traverse existing collections.

| Starting point | What the loop gets |
|---|---|
| `slices.Values(s)` | One element at a time. |
| `slices.Backward(s)` | Original index and value in reverse order. |
| `maps.All(m)` | Key and value pairs in unspecified order. |
| `strings.SplitSeq(s, ",")` <sup>Go 1.24</sup> | Fields, even empty ones. |
| `strings.FieldsSeq(s)` <sup>Go 1.24</sup> | Words separated by whitespace. |

`slices.Collect(seq)` saves values for repeated use. `slices.Sorted(seq)`
also sorts them. Check whether the sequence can restart. For example,
`strings.SplitSeq` is single-use.

To step through sequences manually, `next, stop := iter.Pull(seq)` gives
a `next` function returning `(value, ok)`. Arrange `defer stop()` right
away to release the iterator on early return. Avoid calling `next` and
`stop` concurrently.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [16. Generics and constraints](./16-generics-and-constraints.md) ·
[Contents](./README.md#contents) ·
[18. Errors and wrapping](./18-errors-and-wrapping.md) →
