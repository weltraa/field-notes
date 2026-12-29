<a id="readme-top"></a>

## Structs and embedding

A **struct** keeps related values together. A receipt can
have a number, a list of items and a total. Copying the
receipt copies each field according to its own type.

### Defining and copying a struct

`receipt_copy.go`

```go
package main

import "fmt"

type Receipt struct {
	ID    int
	Items []string
	Cents int
}

func main() {
	a := Receipt{ID: 7, Items: []string{"tea"}}
	b := a
	b.Cents = 250
	b.Items[0] = "milk"
	fmt.Println(a.ID, a.Cents, a.Items) // => 7 0 [milk]
	fmt.Println(b.ID, b.Cents, b.Items) // => 7 250 [milk]
}
```

Use **keyed literals** to show which field gets each value.
Omitted fields start at zero. `Receipt{}` and `var r Receipt`
give the same starting state. A positional literal requires
all the fields in declaration order and can break when a field
is added.

`b.Items` and `a.Items` refer to the same array. Give `b` its
own items with `b.Items = slices.Clone(a.Items)` before editing.
A struct is comparable only when every field is comparable.
Here the slice prevents `a == b`.

<details>
<summary><strong>Under the hood</strong> · How much space do the fields take?</summary>

The standard compiler can insert **padding** to align fields.
On Linux/amd64, a `byte` followed by an `int64` and another
`byte` typically takes 24 bytes. Put the two bytes together
and the same information fits in 16. The difference multiplies
across a large array.

`unsafe.Sizeof` includes padding and the slice description in
a receipt. It excludes the array and the bytes of each string.
Field offsets and sizes depend on the implementation and target.
Choose a [wire format](./24-json-and-http.md) explicitly.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Named fields and embedding

A parcel has a destination and a return address. A named field
makes us say which one we mean. When just one address supplies
the parcel's usual city, we can **embed** it.

`parcel.go`

```go
package main

import "fmt"

type Address struct {
	City string
}

func (a Address) Label() string {
	return "To " + a.City
}

type Parcel struct {
	Address
	Return Address
}

func main() {
	p := Parcel{City: "Puebla", Return: Address{City: "Monterrey"}}
	fmt.Println(p.City, p.Address.City) // => Puebla Puebla
	fmt.Println(p.Label())              // => To Puebla
	fmt.Println(p.Return.City)          // => Monterrey
}
```

The field written as `Address` has the name `Address`. Its
field `City` and method `Label` are **promoted**. We can use
`p.City` for `p.Address.City` and `p.Label()` for
`p.Address.Label()`. The method still receives an `Address`.
A function expecting an `Address` needs `p.Address`.

In [Go 1.27](https://go.dev/ref/spec#Composite_literals) the
key `City` can initialize that promoted field directly. Writing
`Address: Address{City: "Puebla"}` works too. Choose one spelling.
We can't initialize both the embedded field and part of it.
A promoted key can't cross an embedded pointer. Initialize the
pointer field itself in that case.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Which name wins?

Go looks at the shallowest depth where a selector matches.
A field on `Parcel` itself wins over an embedded one. If two
embedded fields at the same depth both supply `City`, `p.City`
is ambiguous. Write the full path to choose one.

| Embedded in `S` | Methods promoted to `S` | Methods promoted to `*S` |
|---|---|---|
| `T` | Receiver `T` | Receivers `T` and `*T` |
| `*T` | Receivers `T` and `*T` | Receivers `T` and `*T` |

These rules assume an unambiguous selection. An embedded `*T`
starts nil. Calling a promoted value method through it requires
a dereference and can panic. See [receivers](./14-methods-and-receivers.md).

Use a named field to control which operations we expose.
Embedding a type from another package can expand our public
[method set](./15-interfaces-and-method-sets.md) when that package adds a method.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [12. Pointers](./12-pointers.md) · [Contents](./README.md#contents) · [14. Methods and receivers](./14-methods-and-receivers.md) →
