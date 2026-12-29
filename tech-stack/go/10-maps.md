<a id="readme-top"></a>

## Maps

A **map** associates a key with a value. A tea shop can look
up the number of cups sold by name. We also need to tell a
drink with no sales from one we've never stocked.

### Looking up a key

`sales.go`

```go
package main

import "fmt"

func main() {
	sold := map[string]int{"tea": 2, "milk": 0}
	sold["tea"]++
	sold["coffee"] += 4
	for _, name := range []string{"tea", "milk", "water"} {
		n, ok := sold[name]
		fmt.Println(name, n, ok)
		// => tea 3 true
		// => milk 0 true
		// => water 0 false
	}
	delete(sold, "milk")
	fmt.Println(len(sold)) // => 2
}
```

A missing key gives us the value type's zero value. That makes
`sold["coffee"] += 4` useful on the very first sale. Use the
second result, often called **comma ok**, when zero is also a
valid entry.

| Operation | Effect |
|---|---|
| `var m map[string]int` | Start with a nil map. Reads, `len`, `range`, `delete` and `clear` work. Writes panic. |
| `m = make(map[string]int, 50)` | Make a writable map with an initial size hint. It can grow beyond 50. |
| `m[k] = v` | Insert or replace an entry. |
| `delete(m, k)` | Remove the key if present. |
| `clear(m)` | Remove all entries. Other names for the map see the change. |
| `m = nil` | Drop this reference. Other references still work. |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing a key and updating a value

A key must support equality. Strings, integers, pointers and
comparable arrays and structs work. Slices, maps and functions
don't. With an interface key, a [dynamic type](./15-interfaces-and-method-sets.md) that can't
be compared causes a panic. Avoid floating-point NaN as a key.
It fails even a comparison with itself.

`bins.go`

```go
package main

import "fmt"

type Bin struct {
	Cups int
}

func main() {
	bins := make(map[string]Bin)
	b := bins["front"]
	b.Cups++
	bins["front"] = b
	fmt.Println(bins["front"].Cups) // => 1
}
```

A map element isn't addressable. We can't write
`bins["front"].Cups++` or take `&bins["front"]`. Read, modify
and store the value as above. A `map[string]*Bin` lets us edit
a shared bin in place, at the cost of an indirection and a
possible nil pointer. For membership alone, consider a set
with type `map[string]struct{}`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Visiting keys in order

`menu.go`

```go
package main

import (
	"fmt"
	"maps"
	"slices"
)

func main() {
	price := map[string]int{"tea": 250, "coffee": 300}
	old := maps.Clone(price)
	price["tea"] = 275
	for _, name := range slices.Sorted(maps.Keys(price)) {
		fmt.Println(name, old[name], price[name])
		// => coffee 300 300
		// => tea 250 275
	}
}
```

`for k, v := range price` has unspecified order. A key deleted
before we reach it won't appear. A newly inserted key may or
may not appear. Sorting the keys uses O(n) extra space and
O(n log n) comparisons. Skip that work when order doesn't matter.

Maps have a length and no `cap` operation. Compare a map
directly with `nil` or compare entries with `maps.Equal` for
comparable values. Assignment shares a map. `maps.Clone` copies
entries shallowly.
Concurrent reads are fine once the map is safely published and
stays unchanged. Coordinate any overlapping write with [a lock](./30-synchronization.md)
or give one goroutine responsibility for the map.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Lookup and storage costs

Expect constant time on average for a lookup with a fixed-size
key. Hashing or comparing long keys can add work proportional
to their size. Collisions and growth can make an operation more
expensive. The language specifies no time bound.

<details>
<summary><strong>Under the hood</strong> · How does the runtime find an entry?</summary>

The [standard implementation](https://go.dev/blog/swisstable)
uses Swiss tables. A small map can fit in one group of eight
slots. A control byte per slot marks empty or deleted slots or
holds a short piece of a key's hash.

For larger maps, hash bits select a table through a directory.
A probe examines a group, checks the matching control bytes and
compares candidate keys in full. A miss can lead to another
group. An empty slot ends the search. A deleted slot may have
to keep the search going.

Growing or splitting a table can move entries. The runtime
trades spare slots and metadata for fewer key comparisons.
Neither the group size nor the amount of memory retained after
`clear` is a language guarantee.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [9. Slices](./9-slices.md) · [Contents](./README.md#contents) · [11. Strings, bytes and runes](./11-strings-bytes-and-runes.md) →
