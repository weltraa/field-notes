<a id="readme-top"></a>

## Functions and variadic arguments

A function gives a calculation a name. The **parameters** name
the inputs inside the function. The **arguments** are the values
we supply when we call it.

### Reading a signature

How many full boxes can we ship and how many cups stay on the
shelf? A single division gives us the two counts.

`split.go`

```go
package main

import "fmt"

func split(cups, size int) (full, left int) {
	return cups / size, cups % size
}

func main() {
	full, left := split(13, 6)
	fmt.Println(full, left) // => 2 1
	_, spare := split(20, 6)
	fmt.Println(spare) // => 2
}
```

`cups, size int` declares two `int` parameters. The caller must
supply a nonnegative count and a positive size. If the inputs
come from outside the program, [check them](./18-errors-and-wrapping.md) first.

| Result list | What the caller gets |
|---|---|
| Omitted | The call performs work and returns no values. |
| `int` | One integer. |
| `(full, left int)` | Two integers. Their names explain the order. |
| `(int, bool)` | Often a value and a flag indicating whether it was found. |
| `(int, error)` | A result and information about a possible failure. |

Named results start at their [zero values](./2-types-and-zero-values.md). A bare `return`
returns their current values. Prefer spelling out the values
when the reader would have to search for the last assignment.
Calls match by position. Go has no function overloading or
default parameter values.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Passing a value

`discount.go`

```go
package main

import "fmt"

func discount(price, cents int) int {
	price -= cents
	return price
}

func main() {
	tea := 250
	sale := discount(tea, 25)
	fmt.Println(tea, sale) // => 250 225
}
```

Every argument is passed **by value**. Assigning to `price` only
changes that parameter. For a large [array](./8-arrays.md) this can mean
copying every element. A copied [pointer](./12-pointers.md) still leads to
the same variable. A copied [slice](./9-slices.md) still refers to the same
array. The compiler can remove copies when the result is unchanged.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Accepting any number of arguments

`total.go`

```go
package main

import "fmt"

func total(prices ...int) int {
	sum := 0
	for _, price := range prices {
		sum += price
	}
	return sum
}

func main() {
	order := []int{250, 30}
	fmt.Println(total())            // => 0
	fmt.Println(total(250, 30, 10)) // => 290
	fmt.Println(total(order...))    // => 280
}
```

Only the last parameter can be **variadic**. Inside `total`,
`prices` has type `[]int`. With no arguments we get a nil slice.
Individual arguments give us a new slice with those elements.
The sum takes one pass and needs one running total.

<details>
<summary><strong>Under the hood</strong> · Does the call copy the order?</summary>

`order...` passes the slice as the final argument. No new
backing array is required. A write to `prices[0]` would change
`order[0]`. Passing separate values such as `order[0], order[1]`
copies those values instead. Neither spelling promises a heap
allocation.

We can't mix extra individual prices and `order...` for the
same parameter. Build the combined slice first. Also, `[]int`
can't expand into `...any`. Each element would have to become
an [interface value](./15-interfaces-and-method-sets.md).

</details>

Use `...int` when callers commonly supply individual prices.
If the operation always consumes a collection, a `[]int`
parameter makes the ordinary call shorter.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [5. Control flow](./5-control-flow.md) · [Contents](./README.md#contents) · [7. Closures and defer](./7-closures-and-defer.md) →
