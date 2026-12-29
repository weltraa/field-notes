<a id="readme-top"></a>

## Slices

A **slice** describes part of an array. Two slices can have
different lengths and still let us change the same element.
To predict what a call to `append` will do, first find the
slice's starting point and its remaining capacity.

### Length and capacity

`window.go`

```go
package main

import "fmt"

func main() {
	day := [5]int{2, 4, 6, 8, 10}
	noon := day[1:3]
	fmt.Println(noon, len(noon), cap(noon)) // => [4 6] 2 4
	noon[0]++
	fmt.Println(day)              // => [2 5 6 8 10]
	fmt.Println(noon[:cap(noon)]) // => [5 6 8 10]
}
```

`day[1:3]` starts at index `1` and stops **before** index `3`.
Length counts the visible elements. Capacity counts how many
we can reach from the start of this slice by extending it.

| Expression | Length | Capacity | Use |
|---|---|---|---|
| `var s []int` | 0 | 0 | A nil slice ready for `append`. |
| `[]int{2, 4}` | 2 | 2 | We know the first values. |
| `make([]int, 3)` | 3 | 3 | Fill three positions by index. |
| `make([]int, 0, 3)` | 0 | 3 | Append up to three values without growing. |
| `day[1:3:3]` | 2 | 2 | Limit growth into the rest of the array. |

**Why did my result start with zeros?** `make([]int, 3)`
already contains three elements. Appending adds a fourth.
With `make([]int, 0, 3)` we can append or extend the slice
before indexing. An index must be less than `len(s)`. A
two-index slice expression `s[low:high]` can reach all the
way to `cap(s)` when we supply `high` explicitly.

<details>
<summary><strong>Under the hood</strong> · What gets copied when we pass a slice?</summary>

The standard runtime represents a slice with a pointer to its
first element, a length and a capacity. Picture `noon` before
the increment.

```text
index       0   1   2   3   4
day        [2   4   6   8  10]
noon            ^---^            len = 2
                ^-----------^    cap = 4
```

Assigning the slice copies this small description in constant
time. The elements stay where they are. A function can modify
them, but changing its local length won't update the caller's
length. Go guarantees the sharing. Code needn't depend on the
size or layout of the description.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Growing into shared space

`sides.go`

```go
package main

import "fmt"

func main() {
	tray := []int{2, 4, 6}
	pair := tray[:2]
	more := append(pair, 8)
	fmt.Println(pair, more, tray) // => [2 4] [2 4 8] [2 4 8]

	limited := tray[:2:2]
	other := append(limited, 9)
	other[0] = 7
	fmt.Println(other, tray) // => [7 4 9] [2 4 8]
}
```

- With room, `append` reuses the array. The first call overwrites
  the third element of `tray`. The length of `pair` stays two.
- Without room, it allocates another array and copies the existing
  elements. Save the result, usually with `s = append(s, x)`.
- `s[low:high:max]` sets capacity to `max-low`. It still shares
  the visible elements. `slices.Clip(s)` sets capacity to length.

One append can cost O(n) when it moves `n` elements. Repeated
single-element appends normally cost O(1) each **amortized**,
averaging the copies over the whole sequence. The growth factor
is an implementation choice. Use `s = slices.Grow(s, extra)`
to reserve room for a known number of additional elements.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Copying elements

`samples.go`

```go
package main

import (
	"fmt"
	"slices"
)

func main() {
	s := []int{1, 2, 3, 4}
	saved := slices.Clone(s[:2])
	n := copy(s[1:], s)
	fmt.Println(n, s, saved) // => 3 [1 1 2 3] [1 2]
	s = slices.Delete(s, 1, 3)
	fmt.Println(s) // => [1 3]
}
```

`copy(dst, src)` handles overlap and returns the smaller length.
It never grows `dst`. `slices.Clone` gives us a shallow copy in
new storage for the copied elements. Nested slices still share
their own arrays. `slices.Delete` shifts the tail, zeroes the
vacated slots and returns the shorter slice. Discard old views
that assume the previous order.

Slices support comparison with `nil`. To compare two slices
of comparable elements use `slices.Equal(a, b)`. It considers a
nil slice and an empty slice equal. For other element types,
supply the rule with `slices.EqualFunc`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Keeping a small part

A two-byte slice can keep a large input buffer alive. Clone the
two bytes if we need them long after parsing. Reducing capacity
alone doesn't release the buffer. For text, see [strings.Clone](./11-strings-bytes-and-runes.md#building-and-keeping-text).

`s = s[:0]` keeps storage for reuse. For a slice of pointers,
`clear(s)` **before** shortening it releases the references in
the visible slots. It also clears those slots for every alias.
If two [goroutines](./25-goroutines.md) append to overlapping space, separate
slice variables won't protect the shared elements.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [8. Arrays](./8-arrays.md) · [Contents](./README.md#contents) · [10. Maps](./10-maps.md) →
