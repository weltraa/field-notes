<a id='top'></a>

## Arrays

An **array** holds a fixed number of elements of one type. Its length
is part of its type, so `[4]int` and `[5]int` are distinct. Use a
[slice](./09-slices.md) when the length can vary at run time.

### Declaring an array

The length must be a nonnegative constant representable as an `int`.
An array literal can specify indices explicitly. Omitted elements get
their [zero values](./02-types-and-zero-values.md).

```go
package main

import "fmt"

func main() {
	var nums [4]int
	nums[0] = 8
	nums[len(nums)-1] = 4
	fmt.Println(len(nums), nums) // => 4 [8 0 0 4]

	data := [...]int{1: 3, 7, 5: 2}
	fmt.Println(len(data), data) // => 6 [0 3 7 0 0 2]
}
```

In a literal, `...` infers the length from the highest index plus one.
The unkeyed `7` follows index `1`, so it goes at index `2`.

Indices start at zero and must be less than the length. A constant
index outside those bounds is a compile-time error. An invalid index
computed at run time causes a panic.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Copying and comparing arrays

Assigning an array or passing it to a function copies its elements.
Changing an element in the copy leaves the original element untouched.

```go
package main

import "fmt"

func reversed(pair [2]int) [2]int {
	pair[0], pair[1] = pair[1], pair[0]
	return pair
}

func main() {
	before := [2]int{4, 6}
	after := reversed(before)
	fmt.Println(before, after)   // => [4 6] [6 4]
	fmt.Println(before == after) // => false
}
```

This is a **shallow copy**. In an array of pointers, both copies would
still point to the same objects. A full copy takes O(n) time for `n`
fixed-size elements. The compiler can sometimes eliminate a copy.

An array is comparable when its element type is comparable. The `==`
operator compares corresponding elements in index order and stops at
the first difference. A `[2]int` makes a useful [map key](./10-maps.md)
for a pair of coordinates.

A two-variable `range` over an array value reads from a copy. To see
updates during the loop, range over `&before` or use
`for i := range before` and read `before[i]` directly.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Sharing elements with a slice

Pass `&before` to a function taking `*[2]int` to update the original pair.
Go allows direct indexing through a pointer to an array. Pass `before[:]`
to a function taking `[]int` to share the elements without fixing the
length in the parameter type.

For a slice input, choose whether the first two elements should become a
snapshot or remain shared.

```go
package main

import "fmt"

func main() {
	nums := []int{4, 6, 2}
	pair := [2]int(nums)
	view := (*[2]int)(nums)
	view[0]--
	fmt.Println(pair, nums) // => [4 6] [3 6 2]
}
```

- `[2]int(nums)` <sup>Go 1.20</sup> copies the first two elements.
- `(*[2]int)(nums)` <sup>Go 1.17</sup> returns a [pointer](./12-pointers.md)
  to those elements in the same array.

Both conversions panic if `len(nums) < 2`, even with spare capacity.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Rows and columns

Each element of a `[2][3]int` is a complete `[3]int` row.

```go
package main

import "fmt"

func main() {
	grid := [2][3]int{{1, 2, 3}, {4, 5, 6}}
	for i := range grid {
		grid[i][0] *= 2
	}
	fmt.Println(len(grid), len(grid[0])) // => 2 3
	fmt.Println(grid)                    // => [[2 2 3] [8 5 6]]
}
```

The standard implementation stores the six integers in row order.
Walking across a row visits adjacent integers. `row := grid[0]` copies
three integers. `row := grid[0][:]` lets the caller edit the original row.

Use `[][]int` for rows of different lengths. Allocating the outer slice
alone gives nil rows. For a rectangular grid sized at run time, a single
`[]int` can store cells at `row*width + col`. Check both coordinates and
[check for overflow][overflow] before multiplying the dimensions.

[overflow]: ./04-operators-and-conversions.md#checking-a-conversion

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [07. Closures and defer](./07-closures-and-defer.md) ·
[Contents](./README.md#contents) ·
[09. Slices](./09-slices.md) →
