<a id="readme-top"></a>

## Types and zero values

What does a variable hold before we give it a value? Its **type**
tells us which operations we can use and which **zero value** we
get. A count starts at zero. An empty receipt starts with a
zero total, an empty note and its paid flag set to false.

Go is **statically typed**. Even when we omit the type in
`cups := 3`, the compiler infers `int`. We can change the count,
but assigning `"three"` to that variable is a compile-time error.

### Choosing a basic type

| Type | Values or common use | Zero value |
|---|---|---|
| `bool` | `true` or `false` | `false` |
| `string` | An immutable sequence of bytes | `""` |
| `int`, `uint` | Signed and unsigned integers, 32 or 64 bits wide on a given target | `0` |
| `int8`, `int16`, `int32`, `int64` | Signed integers with the indicated width | `0` |
| `uint8`, `uint16`, `uint32`, `uint64` | Unsigned integers with the indicated width | `0` |
| `float32`, `float64` | IEEE 754 floating-point numbers | `0` |
| `complex64`, `complex128` | Two `float32` or two `float64` components | `0 + 0i` |
| `uintptr` | Unsigned integer wide enough to hold the bits of a pointer | `0` |

For `n` bits, the unsigned range is `0` through `2ⁿ − 1`.
The signed range is `−2ⁿ⁻¹` through `2ⁿ⁻¹ − 1`. For example,
`int8` covers −128 through 127. Use `math.MaxInt` for this
target's largest `int`.

Start with `int` for counts and indices. Choose a fixed width
when a file format requires one. For prices in whole cents,
integer arithmetic keeps the cents exact within range.
Use `float64` for measurements that allow rounding.

`byte` is another name for `uint8`. `rune` is another name for
`int32`. See [bytes and code points](./11-strings-bytes-and-runes.md). A `uintptr` is an
integer. It won't keep an object alive.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Starting at zero

`receipt.go`

```go
package main

import "fmt"

type Receipt struct {
	Cents int
	Paid  bool
	Note  string
}

func main() {
	var r Receipt
	fmt.Printf("%d %t %q\n", r.Cents, r.Paid, r.Note) // => 0 false ""
	var daily [3]int
	fmt.Println(daily) // => [0 0 0]
}
```

The rule applies recursively to every field of a struct and
every element of an array. `%q` adds quotes so we can see the
empty string. A useful zero value lets us start working with
`var r Receipt` straight away.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Which values start at nil?

`nil` represents the zero value of several types. It needs a
type from its context. Writing `x := nil` gives the compiler
too little information.

| Declaration | What can we do with the initial value? |
|---|---|
| `var p *int` | Test `p == nil`. Dereferencing it panics. |
| `var s []int` | Read length and capacity, range over it or append to it. |
| `var m map[string]int` | Look up a key or delete it. [Initialize the map](./10-maps.md) before storing a value. |
| `var ch chan int` | A send or receive blocks. A [select](./27-select-and-timers.md) can skip that case. |
| `var f func()` | Test before calling it. A call panics. |
| `var err error` | Report success. Watch for a [typed nil](./15-interfaces-and-method-sets.md#nil-interfaces). |

**Does empty mean nil?** Both `[]int{}` and a nil slice have
length zero. Only the latter compares equal to `nil`. Use `len`
when we only care whether there are elements.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Giving a type a name

`prices.go`

```go
package main

import "fmt"

type Cents int
type Price = Cents

func main() {
	var tea Cents = 250
	var milk Price = 30
	count := 2
	fmt.Println(tea + milk)         // => 280
	fmt.Println(tea * Cents(count)) // => 500
	fmt.Printf("%T\n", tea)         // => main.Cents
}
```

`type Cents int` **defines** a distinct type with underlying
type `int`. It can have [methods](./14-methods-and-receivers.md) of its own. The compiler
rejects `tea * count` because the two typed operands differ.
The constant in `tea * 2` can take the required type directly.

`type Price = Cents` declares an **alias**. Both names identify
the very same type. An alias can keep an old spelling available
while callers move to a new name.

<details>
<summary><strong>Under the hood</strong> · When can we assign one type to another?</summary>

With `type Menu []string` the underlying type is `[]string`.
We can assign a `Menu` to a variable of type `[]string`. For
these ordinary types the underlying types are identical and
one side is unnamed.

Now add `type List []string`. Both `Menu` and `List` are named
types, so going from one to the other takes a conversion such
as `List(menu)`. That conversion still shares the underlying
[array](./9-slices.md#length-and-capacity). The
[assignment rules](https://go.dev/ref/spec#Assignability)
also cover constants, interfaces, channels and type parameters.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [1. Program structure](./1-program-structure.md) · [Contents](./README.md#contents) · [3. Variables, constants and iota](./3-variables-constants-and-iota.md) →
