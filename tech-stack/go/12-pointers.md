<a id='top'></a>

## Pointers

A **pointer** of type `*T` holds the address of a variable of type `T`
or the zero value `nil`. Copying a pointer gives another way to access
the same variable.

### Taking and following an address

`&x` takes the address of `x`. The expression `*p` **dereferences** the
pointer to read or update the variable. Dereferencing `nil` panics.

```go
package main

import "fmt"

func reset(p *int) bool {
	if p == nil {
		return false
	}
	*p = 0
	return true
}

func main() {
	x := 7
	p := &x
	fmt.Println(reset(p))   // => true
	fmt.Println(x, *p)      // => 0 0
	fmt.Println(reset(nil)) // => false
}
```

Go passes a copy of `p` to `reset`. Assigning `p = nil` inside the
function would change only the local copy. Taking `&p` gives the address
of the pointer variable itself, with type `**int`.

Document whether nil is a valid input. For a calculation that needs
only the number, passing and returning a value often suffices.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Allocating a variable

`new(T)` creates a variable initialized to the zero value of `T` and
returns a `*T`. With an expression, `new(expr)` <sup>Go 1.26</sup>
initializes a separate variable from the expression's value.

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

`new(limit)` makes a shallow copy. An untyped constant takes its default
type, so `new(0)` produces a non-nil `*int` pointing to zero. This is
useful when zero and absence mean different things. A bare `nil` has no
default type and cannot be passed to `new`.

| Expression | Type | Initial state |
|---|---|---|
| `new([]int)` | `*[]int` | Pointer to a nil slice. |
| `make([]int, 2)` | `[]int` | Slice with two zero elements. |
| `new(map[string]int)` | `*map[string]int` | Pointer to a nil map. |
| `make(map[string]int)` | `map[string]int` | Writable empty map. |

Use `make` to initialize slices, maps and channels. These types usually
work as values. To change a caller's slice length, return the
[updated slice](./09-slices.md).

<p align='right'>(<a href='#top'>back to top</a>)</p>

### What has an address?

Variables, fields of addressable structs and slice elements are
addressable. Go also permits `&Point{X: 3}` for a composite literal.
Constants, [map entries](./10-maps.md) and ordinary function results
cannot be addressed directly. Typed pointers support no arithmetic.

A pointer to `s[0]` remains valid after an append. If the slice moves
to a new array, the pointer still refers to the old element. Use an
index with the current slice to access the new one.

Returning a pointer to a local variable is safe. The variable stays alive
while it remains accessible. [Escape analysis][escape] helps the compiler
decide where to store it. Neither `&` nor `new` implies a heap allocation.

Pointers compare equal when they point to the same variable or both are
nil. Pointers to distinct zero-size variables may also compare equal.
Avoid using those addresses as unique identifiers.

[escape]: ./32-stack-heap-and-garbage-collection.md#escape-analysis

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [11. Strings, bytes and runes](./11-strings-bytes-and-runes.md) ·
[Contents](./README.md#contents) ·
[13. Structs and embedding](./13-structs-and-embedding.md) →
