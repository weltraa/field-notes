<a id='top'></a>

## Methods and receivers

A **method** is a function with a **receiver**. In `p.Shift(3)`, `p`
supplies the receiver. Its type determines the available methods.

### Returning a new value

A value receiver gets a copy, just like a function parameter. Returning
the result keeps both values available.

```go
package main

import "fmt"

type Position int

func (p Position) Shift(offset int) Position {
	return p + Position(offset)
}

func main() {
	start := Position(4)
	end := start.Shift(3)
	fmt.Println(start, end) // => 4 7
}
```

The receiver's base type must be defined in the same package as the
method. The base type itself cannot be a pointer or interface type.
`type Position int` creates a new type that can have methods. An
[alias](./02-types-and-zero-values.md) for `int` would still mean `int`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Updating the original

A pointer receiver gets a copy of an address. Writing through that
pointer changes the original object.

```go
package main

import "fmt"

type Buffer struct {
	data []byte
}

func (b *Buffer) Append(v byte) {
	b.data = append(b.data, v)
}

func main() {
	var b Buffer
	b.Append('a')
	b.Append('b')
	fmt.Println(string(b.data)) // => ab
}
```

Inside `Append`, `b.data` means `(*b).data`. The caller's variable `b`
is addressable, so Go can read `b.Append('a')` as `(&b).Append('a')`.
That convenience leaves the [method set][methods] of `Buffer` unchanged.

A map element is not addressable. For a `map[string]Buffer`, copy the
element into a variable, call the method and [store it back][update].
With `map[string]*Buffer`, check for nil before calling `Append`.

[methods]: ./15-interfaces-and-method-sets.md#method-sets
[update]: ./10-maps.md#choosing-a-key-and-updating-a-value

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Choosing a receiver

| Situation | Usual choice |
|---|---|
| Small independent value | A value receiver. |
| Replace a field or update a slice's length | A pointer receiver. |
| Edit elements of a named slice | A value already shares the array. |
| Struct with a mutex or typed atomic | A pointer receiver. |
| Large struct or array | Measure copying and allocation together. |

Use a short, consistent receiver name. If some methods need pointers,
prefer pointer receivers throughout that type. A value receiver can
still update data reached through pointers, slices or maps.

Avoid copying a mutex or typed atomic after first use. A pointer
receiver by itself provides no [synchronization](./30-synchronization.md).

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Method values and expressions

A **method value** <sup>Go 1.1</sup> saves the receiver when evaluated.
A **method expression** takes the receiver as its first argument on
each call.

```go
package main

import "fmt"

type Count int

func (c Count) Double() int { return int(c) * 2 }

func main() {
	c := Count(3)
	saved := c.Double
	double := Count.Double
	c++
	fmt.Println(saved(), double(c)) // => 6 8
}
```

`saved` has type `func() int` and keeps the original copy of `c`.
`double` has type `func(Count) int` and receives the updated value.
A method value for a pointer receiver saves the pointer, so later
changes to the pointed-to object are visible through it.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [13. Structs and embedding](./13-structs-and-embedding.md) ·
[Contents](./README.md#contents) ·
[15. Interfaces and method sets](./15-interfaces-and-method-sets.md) →
