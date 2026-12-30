<a id='top'></a>

## Slices

A **slice** describes a contiguous part of an array. Its **length** counts
the visible elements. Its **capacity** counts how many elements it could
expose from its starting position without changing arrays.

### Length and capacity

`nums[1:3]` starts at index `1` and stops before index `3`. The slice
shares its elements with `nums`.

```go
package main

import "fmt"

func main() {
	nums := [5]int{2, 4, 6, 8, 10}
	s := nums[1:3]
	fmt.Println(s, len(s), cap(s)) // => [4 6] 2 4
	s[0]++
	fmt.Println(nums)       // => [2 5 6 8 10]
	fmt.Println(s[:cap(s)]) // => [5 6 8 10]
}
```

The slice starts one element into the array. Before the increment, the
two visible elements and the two spare positions look like this.

```text
index       0   1   2   3   4
nums       [2   4   6   8  10]
s               ^---^            len = 2
                ^-----------^    cap = 4
```

| Expression | Length | Capacity | Use |
|---|---|---|---|
| `var s []int` | 0 | 0 | Start with a nil slice. |
| `[]int{2, 4}` | 2 | 2 | Supply initial elements. |
| `make([]int, 3)` | 3 | 3 | Fill three positions by index. |
| `make([]int, 0, 3)` | 0 | 3 | Reserve space for three appends. |

An index must satisfy `0 <= i && i < len(s)`. Reslicing with `s[low:high]`
allows `0 <= low <= high <= cap(s)`. Omitting `high` uses `len(s)`.
Appending to `make([]int, 3)` adds a fourth element after three zeros.

The standard runtime stores a pointer, a length and a capacity in a slice
descriptor. Assignment copies this descriptor in constant time. A function
can update shared elements, but changing its local slice length leaves the
caller's length unchanged.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Growing into shared space

Save the result of `append`, usually with `s = append(s, x)`. The result
can use the same backing array or a new one.

```go
package main

import "fmt"

func main() {
	nums := []int{2, 4, 6}
	pair := nums[:2]
	more := append(pair, 8)
	fmt.Println(pair, more, nums) // => [2 4] [2 4 8] [2 4 8]

	limited := nums[:2:2]
	other := append(limited, 9)
	other[0] = 7
	fmt.Println(other, nums) // => [7 4 9] [2 4 8]
}
```

- `pair` has length two and capacity three. The first append reuses
  the array and overwrites `nums[2]`. The length of `pair` stays two.
- A full slice expression `s[low:high:max]` <sup>Go 1.2</sup> sets
  capacity to `max-low` and requires `0 <= low <= high <= max <= cap(s)`.
  Here `limited` still shares two elements with `nums`, but appending a
  third needs a new array. The second append copies those two elements
  before adding `9`.

The standard `slices` package <sup>Go 1.21</sup> provides `slices.Clip(s)`,
equivalent to `s[:len(s):len(s)]`. Use `s = slices.Grow(s, extra)` to
reserve space for a known number of additional elements.

Growing an array can cost O(n) for `n` elements. Repeated single-element
appends normally cost O(1) each **amortized**, averaging the work of
copying over the full sequence. The growth factor is implementation-specific.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Copying elements

`copy(dst, src)` handles overlap and returns the number of elements
copied, the smaller of the two lengths. It never grows `dst`.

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

`slices.Clone` copies the elements into independent storage. The copy is
shallow, so nested slices still share their own arrays. `slices.Delete`
removes the range `[1, 3)` here, shifts the tail left and returns the
shorter slice. It zeroes the vacated slots <sup>Go 1.22</sup>. Discard
old views that assume the previous order.

A slice can be compared directly only with `nil`. For comparable elements,
`slices.Equal(a, b)` compares the contents and treats nil and empty slices
as equal. Supply a custom comparison with `slices.EqualFunc`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Keeping a small part

Two bytes of a large buffer can keep the entire allocation alive. Clone
the small slice to keep it independently. Limiting capacity alone leaves
the array shared. For text, see [`strings.Clone`][clone].

[clone]: ./11-strings-bytes-and-runes.md#building-and-keeping-text

`s = s[:0]` keeps storage for reuse. For a slice of pointers, `clear(s)`
<sup>Go 1.21</sup> before shortening it removes references from the visible
slots. Every alias sees those updates.

Two [goroutines](./25-goroutines.md) appending into overlapping space can
race even with separate slice variables. Use independent storage or
[synchronize](./30-synchronization.md) access to the shared elements.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [08. Arrays](./08-arrays.md) ·
[Contents](./README.md#contents) ·
[10. Maps](./10-maps.md) →
