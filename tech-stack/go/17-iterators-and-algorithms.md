<a id="readme-top"></a>

## Iterators and algorithms

Sometimes we want all the orders sorted by size. Sometimes we
just want the first one that needs another box. The amount of
work depends on when we can stop reading.

### Searching a slice

`search.go`

```go
package main

import (
	"fmt"
	"slices"
)

func main() {
	sales := []int{6, 2, 4, 4}
	sorted := slices.Clone(sales)
	slices.Sort(sorted)
	fmt.Println(sorted, sales)                  // => [2 4 4 6] [6 2 4 4]
	fmt.Println(slices.BinarySearch(sorted, 4)) // => 1 true
	fmt.Println(slices.BinarySearch(sorted, 5)) // => 3 false
}
```

`BinarySearch` returns the first matching index or the position
where the target belongs. Inserting `5` just before `6` would
keep this slice sorted. Searching unsorted input breaks the
function's precondition.

| Operation | What to expect for `n` elements |
|---|---|
| `slices.Index(s, x)` | Up to `n` comparisons. Returns `-1` on a miss. |
| `slices.Sort(s)` | O(n log n) worst-case comparisons in the standard implementation. Reorders the input. |
| `slices.BinarySearch(s, x)` | O(log n) comparisons once sorted. |
| `slices.Insert(s, i, x)` | Shift the tail. A new array may also be needed. Keep the result. |
| `slices.Compact(s)` | One pass over consecutive equal elements. Sort first if all duplicates should meet. |

For a single search, a scan often costs less than sorting first.
For many exact lookups consider a [map](./10-maps.md). For records use
`slices.SortFunc` with a comparison such as `cmp.Compare(a.ID, b.ID)`.
Subtraction can overflow. Use `slices.SortStableFunc` to keep
the relative order of equal records.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Yielding values on demand

An **iterator** lets a loop request values without collecting a
slice first. We'll give the loop only orders larger than a box.

`large.go`

```go
package main

import (
	"fmt"
	"iter"
)

func large(orders []int, size int) iter.Seq[int] {
	return func(yield func(int) bool) {
		for _, n := range orders {
			if n > size && !yield(n) {
				return
			}
		}
	}
}

func main() {
	orders := []int{4, 8, 9}
	for n := range large(orders, 6) {
		fmt.Println(n) // => 8
		break
	}
}
```

`iter.Seq[int]` names a function that accepts a callback.
The producer calls `yield(8)` to run the loop body. `break`
makes `yield` return false. The producer must stop. Calling
`yield` again would panic. This loop never examines `9`.

<details>
<summary><strong>Under the hood</strong> · Where does the work happen?</summary>

Constructing `large(orders, 6)` saves a [closure](./7-closures-and-defer.md) over the
slice and the threshold. Iterating runs the search in the
calling goroutine. No channel, background worker or intermediate
list of matches is required.

The closure can keep the original array alive. It sees changes
to its elements. Clone the data first if callers need a snapshot.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing a sequence

| Starting point | What the loop gets |
|---|---|
| `slices.Values(s)` | One element at a time. |
| `slices.Backward(s)` | Original index and value in reverse order. |
| `maps.All(m)` | An `iter.Seq2` of key and value pairs in unspecified order. |
| `strings.SplitSeq(line, ",")` | Successive fields, including empty ones. |
| `strings.FieldsSeq(line)` | Words separated by runs of whitespace. |

Use `slices.Collect(seq)` to save values for repeated use or
`slices.Sorted(seq)` to collect and sort. Check whether a
sequence can be restarted. `strings.SplitSeq` is single-use.

When we need to step through two sequences together,
`next, stop := iter.Pull(seq)` gives us a function returning
`(value, ok)`. Arrange `defer stop()` immediately so early
returns release the iterator. Keep the calls to `next` and
`stop` in one goroutine.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [16. Generics and constraints](./16-generics-and-constraints.md) · [Contents](./README.md#contents) · [18. Errors and wrapping](./18-errors-and-wrapping.md) →
