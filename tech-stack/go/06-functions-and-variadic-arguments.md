<a id='top'></a>

## Functions and variadic arguments

A function's **parameters** declare the inputs it accepts. The caller
supplies **arguments** for those parameters. A call can return several
results.

### Reading a signature

A function's **signature** gives its parameters and results. Here
`split` divides a total into whole units and a remainder. The first
call converts 125 seconds into minutes and remaining seconds.

```go
package main

import "fmt"

func split(total, unit int) (whole, rest int) {
	return total / unit, total % unit
}

func main() {
	minutes, seconds := split(125, 60)
	fmt.Println(minutes, seconds) // => 2 5

	_, remainder := split(90, 60)
	fmt.Println(remainder) // => 30
}
```

`total, unit int` declares two integer parameters. The caller supplies
a nonnegative total and a positive unit. [Check inputs][errors] from
outside the program before dividing. Use `_` for an unwanted result.

[errors]: ./18-errors-and-wrapping.md

| Result list | What the caller receives |
|---|---|
| Omitted | No values |
| `int` | One integer |
| `(whole, rest int)` | Two integers, with names explaining their order |
| `(int, bool)` | Often a value and a flag indicating success |
| `(int, error)` | A result and information about a possible failure |

Named results start at their [zero values](./02-types-and-zero-values.md).
A bare `return` returns their current values. Prefer explicit values when
the reader would have to search for the last assignment. Calls match by
position. Go has no function overloading or default argument values.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Passing a value

Go passes every argument **by value**. Assigning a new value to a
parameter changes only that local variable.

```go
package main

import "fmt"

func increment(n int) int {
	n++
	return n
}

func main() {
	n := 4
	next := increment(n)
	fmt.Println(n, next) // => 4 5
}
```

Passing an [array](./08-arrays.md) copies its elements. A copied
[pointer](./12-pointers.md) still points to the same variable. A copied
[slice](./09-slices.md) shares its backing array, so an element update
can reach the caller. The compiler can omit copies when doing so preserves
the program's behavior.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Accepting any number of arguments

Only the final parameter can be **variadic**. A parameter declared as
`nums ...int` accepts zero or more integers. Inside the function,
`nums` has type `[]int`.

```go
package main

import "fmt"

func sum(nums ...int) int {
	total := 0
	for _, n := range nums {
		total += n
	}
	return total
}

func main() {
	nums := []int{2, 4}
	fmt.Println(sum())        // => 0
	fmt.Println(sum(2, 4, 8)) // => 14
	fmt.Println(sum(nums...)) // => 6
}
```

- `sum()` receives a nil slice and the loop runs zero times.
- `sum(2, 4, 8)` receives a new slice containing the three values.
  Passing `sum(nums[0], nums[1])` also copies the individual values.
- `sum(nums...)` passes the slice directly. An assignment to `nums[0]`
  inside `sum` would also change the caller's first element.

The sum makes one pass using one running total. A new slice does not
necessarily require a [heap allocation][heap]. Prefer a `[]int` parameter
when callers already have a collection.

Individual values and an expanded slice cannot supply the same variadic
parameter in one call. Build a combined slice first. A `[]int` also cannot
expand into `...any`. Each element would need to become an
[interface value](./15-interfaces-and-method-sets.md). The name `any`
<sup>Go 1.18</sup> is an alias for `interface{}`.

[heap]: ./32-stack-heap-and-garbage-collection.md

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [05. Control flow](./05-control-flow.md) ·
[Contents](./README.md#contents) ·
[07. Closures and defer](./07-closures-and-defer.md) →
