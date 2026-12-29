<a id="readme-top"></a>

## Arrays

An **array** holds a fixed number of elements of one type.
A shop that opens seven days a week can keep its daily totals
in a `[7]int`. The seven is part of the type.

### Declaring an array

`week.go`

```go
package main

import "fmt"

func main() {
	var week [7]int
	week[0] = 8
	week[6] = 4
	fmt.Println(len(week), week) // => 7 [8 0 0 0 0 0 4]

	specials := [...]int{1: 3, 5: 2}
	fmt.Println(len(specials), specials) // => 6 [0 3 0 0 0 2]
}
```

The length must be a nonnegative constant representable as an
`int`. In a literal, `...` lets the compiler use the highest
index plus one. Omitted elements get the [zero value](./2-types-and-zero-values.md).
An unkeyed entry after `1: 3` would go at index `2`.

- The first element is `week[0]` and the last is `week[len(week)-1]`.
- A constant index outside the array is a compile-time error.
  A bad index computed at run time panics.
- `[7]int` and `[6]int` are different types. Use a [slice](./9-slices.md)
  when the caller chooses the length at run time.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Copying and comparing arrays

`stock.go`

```go
package main

import "fmt"

func sell(pair [2]int) [2]int {
	if pair[0] > 0 {
		pair[0]--
	}
	return pair
}

func main() {
	before := [2]int{4, 6}
	after := sell(before)
	fmt.Println(before, after)   // => [4 6] [3 6]
	fmt.Println(before == after) // => false
}
```

Passing the array gives `sell` its own two integers. Assigning
an array copies its elements too. This is a **shallow copy**.
In an array of pointers the copied pointers would still lead
to the same objects.

An array supports `==` if its element type supports comparison.
Go compares corresponding elements in index order and stops at
the first difference. A `[2]int` makes a useful [map key](./10-maps.md)
for a pair of coordinates.

**What if the input arrives as a slice?** Suppose the first
two counts belong to the front counter. We can take a snapshot
or work on that pair in place.

`prefix.go`

```go
package main

import "fmt"

func main() {
	counts := []int{4, 6, 2}
	pair := [2]int(counts)
	view := (*[2]int)(counts)
	view[0]--
	fmt.Println(pair, counts) // => [4 6] [3 6 2]
}
```

The array conversion copies the first two counts. Converting to
a [pointer](./12-pointers.md) shares them. Both conversions panic if
`len(counts) < 2`, even with enough spare capacity.

<details>
<summary><strong>Under the hood</strong> · How much work does a copy take?</summary>

For `n` elements of fixed size, a full copy moves `n` elements.
The compiler can avoid materializing a temporary. To let `sell`
in `stock.go` change the original pair, give its parameter type
`*[2]int` and pass `&before`. We can index that pointer directly.
For a function taking any number of counts, `before[:]` shares
the elements through a slice.

A two-variable `range` over an array value can copy the array
before the loop. To see updates as we go, iterate over `&before`
or use `for i := range before` and read `before[i]`.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Rows and columns

`trays.go`

```go
package main

import "fmt"

func main() {
	trays := [2][3]int{{1, 2, 3}, {4, 5, 6}}
	for i := range trays {
		trays[i][0] *= 2
	}
	fmt.Println(len(trays), len(trays[0])) // => 2 3
	fmt.Println(trays)                     // => [[2 2 3] [8 5 6]]
}
```

Each element of `trays` is a complete `[3]int` row. In the
standard implementation the six integers sit in row order.
Walking across a row visits adjacent integers. Copying
`row := trays[0]` copies three integers. Slicing with
`row := trays[0][:]` lets us edit the original row.

Use `[][]int` for rows of different lengths. Allocating the
outer slice alone gives us nil rows. For a rectangular grid
whose dimensions arrive at run time, a single `[]int` can hold
the cells at `row*width + col`. Check both coordinates and the
size calculation [before multiplying](./4-operators-and-conversions.md#checking-a-conversion).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [7. Closures and defer](./7-closures-and-defer.md) · [Contents](./README.md#contents) · [9. Slices](./9-slices.md) →
