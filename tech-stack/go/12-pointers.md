<a id="readme-top"></a>

## Pointers

Suppose two counters need to update the same stock of cups.
A **pointer** gives us a way to find the original variable.
Copying a pointer gives us another way to find that same stock.

### Taking and following an address

`sell.go`

```go
package main

import "fmt"

func sell(stock *int) bool {
	if stock == nil || *stock <= 0 {
		return false
	}
	(*stock)--
	return true
}

func main() {
	cups := 2
	p := &cups
	fmt.Println(sell(p))   // => true
	fmt.Println(cups, *p)  // => 1 1
	fmt.Println(sell(nil)) // => false
}
```

| Expression | What it means |
|---|---|
| `var p *int` | Declare a pointer to an integer. Its initial value is `nil`. |
| `&cups` | Take the address of `cups`. |
| `*p` | Follow, or **dereference**, the pointer to access the integer. |
| `*p = 3` | Store `3` in that integer. |
| `p = nil` | Drop this pointer's reference to the integer. |
| `&p` | Take the address of the pointer variable. Its type is `**int`. |

Go passes a [copy](./6-functions-and-variadic-arguments.md#passing-a-value) of `p` to `sell`.
Reassigning `stock` would leave `p` alone. The guard prevents
a nil dereference, which would panic. Document whether nil is a
valid input. A plain integer parameter and a returned count
often suffice for a calculation.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Allocating a variable

`limits.go`

```go
package main

import "fmt"

func main() {
	limit := 6
	current := &limit
	saved := new(limit)
	empty := new(int)
	limit++
	fmt.Println(*current, *saved, *empty) // => 7 6 0
	fmt.Println(current == saved)         // => false
}
```

`&limit` points to the existing variable. `new(limit)` creates
a separate variable initialized from its value. This is still a
shallow copy. `new(int)` starts at zero. `new(0)` is handy for
an optional setting where zero and absent have different meanings.

| Expression | Type | Starting state |
|---|---|---|
| `new([]int)` | `*[]int` | Pointer to a nil slice. |
| `make([]int, 2)` | `[]int` | Slice with two zero elements. |
| `new(map[string]int)` | `*map[string]int` | Pointer to a nil map. |
| `make(map[string]int)` | `map[string]int` | Writable empty map. |

Use `make` to initialize a slice, map or channel. We seldom
need a pointer to one. To change a caller's slice length, we
usually [return the updated slice](./9-slices.md#growing-into-shared-space).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### What has an address?

We can take the address of a variable, an addressable struct's
field or a slice element. A composite literal such as
`&Point{X: 3}` is also allowed. A constant, a [map entry](./10-maps.md)
and a function's ordinary result are examples we can't address
directly. Go provides no arithmetic on typed pointers.

A pointer to `s[0]` stays valid after an append. If the slice
moves to a new array, that pointer still refers to the **old**
element. Use an index and the current slice if we need to follow
the new one.

<details>
<summary><strong>Under the hood</strong> · Can we return a pointer to a local variable?</summary>

Yes. The variable stays alive as long as the program can use it.
The compiler's [escape analysis](./32-stack-heap-and-garbage-collection.md#escape-analysis) helps decide
where to store it. Seeing `&` or `new` alone tells us little about
heap allocations.

Pointers compare equal if they point to the same variable or
both are nil. Distinct zero-size variables are a special case.
Pointers to them may compare equal. Don't use their addresses
as unique identifiers.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [11. Strings, bytes and runes](./11-strings-bytes-and-runes.md) · [Contents](./README.md#contents) · [13. Structs and embedding](./13-structs-and-embedding.md) →
