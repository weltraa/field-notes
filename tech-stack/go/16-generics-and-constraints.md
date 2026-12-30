<a id='top'></a>

## Generics and constraints

**Generics** <sup>Go 1.18</sup> let a function or type declare **type
parameters**. A constraint specifies the permitted type arguments and
the operations available on them.

### Inferring a type argument

`first` preserves the relationship between the slice element type and
the result. The constraint `any` accepts every type.

```go
package main

import "fmt"

func first[T any](items []T) (T, bool) {
	if len(items) == 0 {
		var zero T
		return zero, false
	}
	return items[0], true
}

func main() {
	fmt.Println(first([]string{"a", "b"})) // => a true
	fmt.Println(first([]int{0}))           // => 0 true
	fmt.Println(first[int](nil))           // => 0 false
}
```

Go infers `T` from a typed slice. A bare `nil` supplies no element type,
so the last call specifies `int`. `var zero T` works even for structs.
The Boolean distinguishes a stored zero from an empty slice.

A target function type can supply type arguments <sup>Go 1.21</sup>.
In `var pick func([]int) (int, bool) = first`, Go infers `first[int]`.
This inference extends to all assignments and conversions to matching
function types <sup>Go 1.27</sup>. A generic type such as `Box` requires
explicit type arguments, as in `Box[int]`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Choosing a constraint

A constraint describes a **type set**. The body must be valid for every
type admitted by that set.

| Constraint | What it allows |
|---|---|
| `any` | Pass, assign or return a value of any type. |
| `comparable` | Compare for equality or use a map key. |
| `cmp.Ordered` <sup>Go 1.21</sup> | Order integers, floats and strings. |
| `int` | Accept exactly `int`, including aliases. |
| `~int` | Accept any type with underlying type `int`. |
| `~int \| ~int64` | Accept either underlying type. |

```go
package main

import "fmt"

type Integer interface {
	~int | ~int64
}

type Count int64

func sum[T Integer](nums []T) T {
	var total T
	for _, n := range nums {
		total += n
	}
	return total
}

func main() {
	n := sum([]Count{4, 6})
	fmt.Printf("%T %d\n", n, n)   // => main.Count 10
	fmt.Println(sum([]int{1, 2})) // => 3
}
```

A union combines alternatives. Its non-interface terms must be disjoint.
Use `~int64` to include `Count`. The spelling `~Count` is invalid because
the underlying type of `Count` is `int64`.

Separate interface elements **intersect** their requirements. Adding
`String() string` to `Integer` would require both an allowed underlying
type and that method. `Integer` is a constraint-only interface. For a
variable holding different concrete types at run time, use a
[basic interface](./15-interfaces-and-method-sets.md).

An interface such as `any` can satisfy `comparable` <sup>Go 1.20</sup>.
Equality can still panic if both dynamic values have the same incomparable
type. Floating-point types also satisfy `comparable`, yet NaN differs
from itself.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Type parameters on methods

A method may declare its own [type parameters][methods] <sup>Go 1.27</sup>.
The receiver fixes the input type here. The function argument determines
the output type.

```go
package main

import (
	"fmt"
	"strconv"
)

type Box[T any] struct {
	Value T
}

func (b Box[T]) Convert[U any](f func(T) U) Box[U] {
	return Box[U]{Value: f(b.Value)}
}

func main() {
	n := Box[int]{Value: 42}
	text := n.Convert(strconv.Itoa)
	fmt.Printf("%T %q\n", text.Value, text.Value) // => string "42"
}
```

`Box[T]` in the receiver declares the receiver's type parameter.
`[U any]` belongs to `Convert`. Go infers `U` as `string` from
`strconv.Itoa`. A method with its own type parameters cannot implement
an interface method. Interface methods can use parameters from the
interface declaration, but cannot declare their own.

[methods]: https://go.dev/doc/go1.27#language

<p align='right'>(<a href='#top'>back to top</a>)</p>

### When to write a generic function

Use a concrete type for one representation and an interface for shared
behavior such as writing bytes. Use a type parameter when one algorithm
preserves a type relationship or needs operators across many types.
Check [standard algorithms](./17-iterators-and-algorithms.md) first.

Generic code still copies values by assignment. The compiler can share
machine code across instantiations or specialize it. Measure speed and
code size for the actual types in use.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [15. Interfaces and method sets](./15-interfaces-and-method-sets.md) ·
[Contents](./README.md#contents) ·
[17. Iterators and algorithms](./17-iterators-and-algorithms.md) →
