<a id='top'></a>

## Types and zero values

Go is **statically typed**. A variable's type determines its operations
and its **zero value**, the value it gets without an initializer. The
compiler infers `int` for `n := 3`. Assigning `"three"` to `n` is an error.

### Choosing a basic type

| Type | Meaning | Zero value |
|---|---|---|
| `bool` | A truth value | `false` |
| `string` | An immutable sequence of bytes | `""` |
| `int`, `uint` | Signed and unsigned, both 32 or both 64 bits | `0` |
| `int8`, `int16`, `int32`, `int64` | Signed, width in bits | `0` |
| `uint8`, `uint16`, `uint32`, `uint64` | Unsigned, width in bits | `0` |
| `float32`, `float64` | IEEE 754 floating-point numbers | `0` |
| `complex64`, `complex128` | Two `float32` or two `float64` parts | `0 + 0i` |
| `uintptr` | Unsigned, wide enough to hold pointer bits | `0` |

For `n` bits, unsigned values range from 0 to 2ⁿ − 1. Signed values
range from −2ⁿ⁻¹ to 2ⁿ⁻¹ − 1. For example, `int8` covers −128 to 127.
`math.MaxInt` <sup>Go 1.17</sup> gives the largest `int` for the target.
A `uintptr` is an integer and cannot keep an object alive.

Use `int` for counts and indices. Choose a fixed width for a field in
a binary format. Integers keep whole units exact within range. Use
`float64` for measurements that allow rounding.

`byte` is an alias for `uint8` and `rune` for `int32`. They distinguish
[bytes from Unicode code points](./11-strings-bytes-and-runes.md) in code.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Starting at zero

Initialization applies recursively to each field of a struct and each
element of an array.

```go
package main

import "fmt"

type Result struct {
	Count int
	Ready bool
	Label string
}

func main() {
	var r Result
	var nums [3]int
	fmt.Printf("%d %t %q\n", r.Count, r.Ready, r.Label) // => 0 false ""
	fmt.Println(nums)                                   // => [0 0 0]
}
```

`%q` quotes the empty string. A useful zero value lets a caller start
with `var r Result` and update only the fields that matter.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Which values start at nil?

`nil` represents the zero value of several types. It needs a type from
its context, so `x := nil` fails to compile.

| Declaration | Behavior at the zero value |
|---|---|
| `var p *int` | Dereferencing `p` panics. |
| `var s []int` | Length and capacity are zero. Appending works. |
| `var m map[string]int` | Lookup and deletion work. A write panics. |
| `var ch chan int` | A send or receive blocks indefinitely. |
| `var f func()` | Calling `f` panics. |
| `var err error` | The interface has no dynamic type or value. |

A nil slice and `[]int{}` both have length zero and yield no iterations.
Only the nil slice satisfies `s == nil`. Use `len(s) == 0` to test for
emptiness.

Initialize a [map](./10-maps.md) before writing to it. A nil channel
disables its case in a [select](./27-select-and-timers.md). A nil error
signals success, but an interface containing a [typed nil][typed] has a
dynamic type and compares unequal to `nil`.

[typed]: ./15-interfaces-and-method-sets.md#nil-interfaces

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Giving a type a name

A **type definition** creates a distinct type. An **alias declaration**
<sup>Go 1.9</sup> gives an existing type another name.

```go
package main

import "fmt"

type Pixels int
type Width = Pixels

func main() {
	var width Pixels = 80
	var gap Width = 4
	n := 3
	fmt.Println(width + gap)       // => 84
	fmt.Println(width * Pixels(n)) // => 240
	fmt.Printf("%T\n", gap)        // => main.Pixels
}
```

`Pixels` has underlying type `int` and can have its own
[methods](./14-methods-and-receivers.md). The compiler rejects `width * n`
because the typed operands differ. In `width * 3` the untyped constant
can take the required type. An alias like `Width` can keep an old API
name available during a rename.

Given `type Names []string`, a `Names` value can be assigned to a
`[]string` variable. For these types the underlying types are identical
and one side is unnamed. With `type Labels []string`, both `Names` and
`Labels` are named, so use `Labels(names)` to convert between them.
The conversion still shares the [backing array](./09-slices.md).

The [assignment rules](https://go.dev/ref/spec#Assignability) also cover
constants, interfaces, channels and type parameters.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [01. Program structure](./01-program-structure.md) ·
[Contents](./README.md#contents) ·
[03. Variables, constants and iota](./03-variables-constants-and-iota.md) →
