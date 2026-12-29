<a id="readme-top"></a>

## Generics and constraints

How do we take the first item from a list and keep its type?
A **type parameter** lets one implementation work for both
`[]string` and `[]int`. The caller still knows which result
to expect.

### Inferring a type argument

`first.go`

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
	fmt.Println(first([]string{"tea", "milk"})) // => tea true
	fmt.Println(first([]int{0}))                // => 0 true
	fmt.Println(first[int](nil))                // => 0 false
}
```

`T` names a type parameter. `any` is its **constraint**. It
admits every type. In the first call Go infers `T` from the
slice element type. In the last call, `nil` alone doesn't tell
us what `T` should be. We supply the type argument `int`.

`var zero T` works even when `nil` and `0` would both be
invalid results, as for a struct. The Boolean distinguishes an
empty list from a real zero.

A target function type can also supply the missing information.
With `var pick func([]int) (int, bool) = first` the compiler
infers `first[int]`. In `pick := first[int]` we provide it
ourselves. A generic type such as `Box[int]` below needs its
type arguments when we use the type.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing a constraint

A constraint describes a **type set**. The body must be valid
for every type it admits. Start with the operations we use.

| Constraint | What it admits | One useful operation |
|---|---|---|
| `any` | Any type | Assign, pass or return a value. |
| `comparable` | Types satisfying the comparison constraint | Use as a map key. |
| `cmp.Ordered` | Integers, floats and strings, including defined types with those underlying types | Use `<` or `min`. |
| `int` | Exactly `int`, including aliases | Use integer arithmetic. |
| `~int` | Every type whose underlying type is `int` | Include `type Cents int`. |
| `~int \| ~int64` | The union of two sets | Add either kind of integer. |

`sum.go`

```go
package main

import "fmt"

type Amount interface {
	~int | ~int64
}

type Cents int64

func sum[T Amount](items []T) T {
	var total T
	for _, item := range items {
		total += item
	}
	return total
}

func main() {
	price := sum([]Cents{250, 30})
	fmt.Printf("%T %d\n", price, price) // => main.Cents 280
	fmt.Println(sum([]int{1, 2}))       // => 3
}
```

Each separate element in an interface **intersects** its
requirements with the rest. Adding `String() string` to
`Amount` would also require that method. Use `~int64` to name
the underlying type. `~Cents` is invalid because `Cents` has
underlying type `int64`. Non-interface terms in a union must
be disjoint.

`Amount` is a constraint-only interface. We can't declare
`var price Amount`. Use an ordinary [interface](./15-interfaces-and-method-sets.md) if the
program needs to store different concrete types at run time.

<details>
<summary><strong>Under the hood</strong> · Can equality still panic with a <code>comparable</code> constraint?</summary>

Yes. An interface type such as `any` can satisfy `comparable`.
At run time two interface values can hold slices of the same
type. Comparing those values panics. A concrete key such as
`string` avoids that uncertainty. A floating-point key also
satisfies `comparable`, but NaN still differs from itself.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Type parameters on methods

A box knows the type of the value it holds. We can give a
method a second type parameter for a result chosen by the
caller.

`box.go`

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
	order := Box[int]{Value: 42}
	label := order.Convert(strconv.Itoa)
	fmt.Printf("%T %q\n", label.Value, label.Value) // => string "42"
}
```

`Box[int]` instantiates the type. In the method declaration
`Box[T]` introduces the receiver's type parameter. `[U any]`
belongs to the method. Go infers `U` as `string` from
`strconv.Itoa`. [Generic methods](https://go.dev/doc/go1.27)
can't implement interface methods. An interface method can't
declare type parameters of its own.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### When to write a generic function

Use a concrete type for one representation. Use an interface
for behavior such as writing bytes. Reach for a type parameter
when the same algorithm preserves a type relationship, as in
`first`, or needs operators across many types. Check
[slices, maps and iterators](./17-iterators-and-algorithms.md)
before adding a helper.

Generic code still copies values by assignment. The compiler
can share machine code across instantiations or specialize it.
Neither speed nor code size follows from the brackets alone.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [15. Interfaces and method sets](./15-interfaces-and-method-sets.md) · [Contents](./README.md#contents) · [17. Iterators and algorithms](./17-iterators-and-algorithms.md) →
