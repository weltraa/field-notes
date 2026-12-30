<a id='top'></a>

## Maps

A **map** associates each distinct key with one value. In `map[K]V`,
`K` is the key type and `V` is the value type.

### Looking up a key

A missing key yields the zero value of `V`. Use the second result,
often called **comma ok**, to distinguish an absent key from a stored
zero. Reading a missing entry leaves the map unchanged.

```go
package main

import "fmt"

func main() {
	counts := map[string]int{"x": 2, "y": 0}
	counts["x"]++
	counts["z"] += 4

	for _, key := range []string{"x", "y", "w"} {
		n, ok := counts[key]
		fmt.Println(key, n, ok)
		// => x 3 true
		// => y 0 true
		// => w 0 false
	}
	delete(counts, "y")
	fmt.Println(len(counts)) // => 2
}
```

| Operation | Effect |
|---|---|
| `var m map[string]int` | Declare a nil map. |
| `m = make(map[string]int, 50)` | Create a map with a size hint of 50. |
| `m[k] = v` | Insert or replace an entry. |
| `delete(m, k)` | Remove the key if present. |
| `clear(m)` <sup>Go 1.21</sup> | Remove all entries from the map. |
| `m = nil` | Drop this reference. Other references still work. |

On a nil map, reads, `len`, `range`, `delete` and `clear` work as on an
empty map. Assigning an entry panics. The hint estimates the initial
number of entries without limiting growth. Maps have no `cap` operation.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Choosing a key and updating a value

Keys must be comparable. Strings, integers, pointers and comparable
arrays and structs qualify. Slices, maps and functions do not. Using an
interface key with an incomparable dynamic value panics. Avoid NaN keys
because NaN differs from itself. For a set, use `map[string]struct{}`.

A map element is not addressable. To modify a struct field, read the
value, update the copy and store it back.

```go
package main

import "fmt"

type Stats struct {
	Hits int
}

func main() {
	stats := make(map[string]Stats)
	s := stats["index"]
	s.Hits++
	stats["index"] = s
	fmt.Println(stats["index"].Hits) // => 1
}
```

Storing `*Stats` instead lets callers modify a shared object directly.
That adds an indirection and requires checking for a nil pointer.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Visiting keys in order

Map iteration order is unspecified. An entry deleted before the loop
reaches it is skipped. A new entry may or may not appear. For predictable
output, collect and sort the keys.

```go
package main

import (
	"fmt"
	"maps"
	"slices"
)

func main() {
	m := map[string]int{"b": 2, "a": 1}
	old := maps.Clone(m)
	m["a"] = 3
	for _, key := range slices.Sorted(maps.Keys(m)) {
		fmt.Println(key, old[key], m[key])
		// => a 1 3
		// => b 2 2
	}
}
```

Assignment shares a map. `maps.Clone` <sup>Go 1.21</sup> copies entries
shallowly. References inside those entries still share their targets.
Compare a map directly with `nil` or use `maps.Equal` <sup>Go 1.21</sup>
to compare entries with comparable values.

`maps.Keys` and `slices.Sorted` <sup>Go 1.23</sup> together use O(n) extra
space and O(n log n) comparisons. Skip sorting when order is irrelevant.
Concurrent readers can share a safely published, unchanged map. For a
mutable map, coordinate access with a [lock](./30-synchronization.md)
or give one goroutine exclusive access.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Lookup and storage costs

Expect constant time on average for fixed-size keys. Hashing and comparing
long keys can take time proportional to their length. The language gives
no time bound.

The [standard runtime](https://go.dev/blog/swisstable) uses Swiss tables
<sup>Go 1.24</sup>. A small map can fit in one group of eight slots.
Larger maps use hash bits to select a table. A control byte per slot
records an empty slot, a deletion or a short hash fragment.

A lookup checks candidate keys in full. If none match, an empty slot
ends the search. A deleted slot can require probing another group.
Growth can move entries. Group size and storage retained after `clear`
are implementation details.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [09. Slices](./09-slices.md) ·
[Contents](./README.md#contents) ·
[11. Strings, bytes and runes](./11-strings-bytes-and-runes.md) →
