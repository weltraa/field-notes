<a id='top'></a>

## Structs and embedding

A **struct** groups named fields into one value. Assigning the struct
copies each field according to its type.

### Defining and copying a struct

A **keyed literal** names the fields it initializes. Omitted fields
receive their zero values. A positional literal must include every field
in declaration order and can break when a field is added.

```go
package main

import "fmt"

type Sample struct {
	ID     int
	Values []int
	Valid  bool
}

func main() {
	a := Sample{ID: 7, Values: []int{2}}
	b := a
	b.Valid = true
	b.Values[0] = 9
	fmt.Println(a.ID, a.Valid, a.Values) // => 7 false [9]
	fmt.Println(b.ID, b.Valid, b.Values) // => 7 true [9]
}
```

`b.Valid` is independent. Both slice fields refer to the same underlying
array. To edit a separate copy, use `b.Values = slices.Clone(a.Values)`
<sup>Go 1.21</sup> first. A struct is comparable only if all its fields
are comparable. The slice prevents `a == b` here.

The standard compiler can add **padding** for alignment. On Linux/amd64,
fields of types `byte`, `int64` and `byte` typically occupy 24 bytes
together. Placing the two bytes side by side can reduce that to 16.
The difference adds up across a large array.

`unsafe.Sizeof(a)` includes padding and the slice descriptor. It excludes
the underlying array. Layout depends on the implementation and target.
Choose a [wire format](./24-json-and-http.md) explicitly.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Named fields and embedding

A named field requires an explicit selector. An **embedded field** takes
its name from its type and can promote fields and methods to the outer
struct.

```go
package main

import "fmt"

type Point struct {
	X, Y int
}

func (p Point) Diagonal() bool {
	return p.X == p.Y
}

type Segment struct {
	Point
	End Point
}

func main() {
	s := Segment{X: 2, Y: 2, End: Point{X: 5}}
	fmt.Println(s.X, s.Point.X) // => 2 2
	fmt.Println(s.Diagonal())   // => true
	fmt.Println(s.End.X)        // => 5
}
```

`s.X` means `s.Point.X`. The promoted call `s.Diagonal()` still receives
a `Point`. A function expecting a `Point` needs `s.Point`.

A [promoted field key][literal] <sup>Go 1.27</sup> such as `X: 2` can
initialize a field through embedded values. Alternatively, initialize
the embedded field with `Point: Point{X: 2, Y: 2}`. A literal cannot
specify both the embedded struct and a field inside it. A promoted key
cannot cross an embedded pointer. Initialize the pointer itself instead.

[literal]: https://go.dev/ref/spec#Composite_literals

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Which name wins?

Selectors use the shallowest matching depth. A field declared directly
on `Segment` wins over an embedded one. Two matches at the same shallowest
depth make the selector ambiguous. Write the full path to choose one.

| Embedded in `S` | Methods promoted to `S` | Methods promoted to `*S` |
|---|---|---|
| `T` | Receiver `T` | Receivers `T` and `*T` |
| `*T` | Receivers `T` and `*T` | Receivers `T` and `*T` |

The table assumes unambiguous selectors. An embedded `*T` starts nil.
Calling a promoted value method through it requires a dereference and
can panic.

Embedding an external type can expand the public
[method set](./15-interfaces-and-method-sets.md#method-sets) when another
package adds a method. Use named fields to control the exposed operations.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [12. Pointers](./12-pointers.md) ·
[Contents](./README.md#contents) ·
[14. Methods and receivers](./14-methods-and-receivers.md) →
