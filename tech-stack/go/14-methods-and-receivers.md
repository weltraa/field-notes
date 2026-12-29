<a id="readme-top"></a>

## Methods and receivers

A **method** is a function with a **receiver**. In `p.Label()`,
`p` supplies the receiver. Its type determines which methods we
can call. Whether the method gets a value or a pointer determines
what it can change.

### Returning a new value

`price.go`

```go
package main

import "fmt"

type Cents int

func (c Cents) Discount(amount Cents) Cents {
	return max(0, c-amount)
}

func main() {
	regular := Cents(250)
	sale := regular.Discount(30)
	fmt.Println(regular, sale) // => 250 220
}
```

`(c Cents)` declares a value receiver. It gets a copy, just like
a function parameter. For small values such as prices and points,
returning the result keeps both versions available. Here we
expect a nonnegative price and discount.

The receiver base type must be defined in the method's package.
It can't itself be a pointer or interface type. To add behavior
to `int`, define a type like `Cents`. An [alias](./2-types-and-zero-values.md#giving-a-type-a-name)
for `int` won't give us a new type.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Updating the original

`shelf.go`

```go
package main

import "fmt"

type Shelf struct {
	cups int
}

func (s *Shelf) Take(n int) bool {
	if n <= 0 || n > s.cups {
		return false
	}
	s.cups -= n
	return true
}

func main() {
	s := Shelf{cups: 6}
	fmt.Println(s.Take(4)) // => true
	fmt.Println(s.Take(3)) // => false
	fmt.Println(s.cups)    // => 2
}
```

`s.cups` inside `Take` means `(*s).cups`. At the call site the
variable `s` is addressable. Go can read `s.Take(4)` as
`(&s).Take(4)`. That convenience doesn't add `Take` to the
[method set](./15-interfaces-and-method-sets.md#method-sets) of `Shelf`.

**Why doesn't this work on a map entry?** For a
`map[string]Shelf`, `shelves["front"]` has no address we can
take. [Copy and store it back](./10-maps.md#choosing-a-key-and-updating-a-value)
or keep pointers and check that the shelf exists.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing a receiver

| Situation | Usual choice |
|---|---|
| Small independent value with no updates | A value receiver. |
| Method replaces a field or changes the slice length stored in the receiver | A pointer receiver. |
| Struct containing a mutex or typed atomic | A pointer receiver. Avoid copying the whole struct after first use. |
| Large array or struct | Consider a pointer. Measure copying and [allocations](./34-benchmarks-and-allocations.md) together. |
| A named slice that only edits elements | A value receiver already shares the array. |

Use a short consistent receiver name. If some methods require
pointers, prefer pointer receivers throughout that type. A value
receiver can still mutate objects reached through its fields.
A pointer receiver provides no synchronization on its own.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Method values and expressions

`stamp.go`

```go
package main

import "fmt"

type Ticket int

func (t Ticket) Number() int { return int(t) }

func main() {
	t := Ticket(7)
	saved := t.Number
	read := Ticket.Number
	t++
	fmt.Println(saved(), read(t)) // => 7 8
}
```

`t.Number` is a **method value**. It saves the receiver when
we evaluate the expression. A value receiver saves a copy.
A pointer receiver saves the pointer and can see later changes
through it. `Ticket.Number` is a **method expression** with type
`func(Ticket) int`. We supply the receiver on each call.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [13. Structs and embedding](./13-structs-and-embedding.md) · [Contents](./README.md#contents) · [15. Interfaces and method sets](./15-interfaces-and-method-sets.md) →
