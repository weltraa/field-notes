<a id="readme-top"></a>

## Interfaces and method sets

A shop can print the same receipt on a terminal, in a file
or into memory. What does the printing function need from
each destination? An **interface** lets us answer with a small
set of methods.

### Asking for one operation

`print.go`

```go
package main

import (
	"bytes"
	"fmt"
	"io"
)

func receipt(w io.Writer, cents int) error {
	_, err := fmt.Fprintf(w, "Total %d", cents)
	return err
}

func main() {
	var buf bytes.Buffer
	if err := receipt(&buf, 250); err != nil {
		fmt.Println(err)
		return
	}
	fmt.Println(buf.String()) // => Total 250
}
```

`io.Writer` requires `Write([]byte) (int, error)`. A
`*bytes.Buffer` has that method. We didn't have to register it
or declare that it implements anything. This is **implicit
satisfaction**. Parameter names may differ. The parameter and
result types must match exactly.

Embed interfaces to combine their requirements. For example,
`io.ReadWriter` includes `io.Reader` and `io.Writer`. A consumer
that only writes should ask for just `io.Writer`. The empty
interface `any` accepts every type but promises no methods.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Method sets

For a defined, nonpointer, noninterface type `T`, start with
the methods declared directly on it. Then account for
[embedding](./13-structs-and-embedding.md#which-name-wins).

| Declared receiver | In the method set of `T`? | In the method set of `*T`? |
|---|---|---|
| `func (t T) Read() int` | Yes | Yes |
| `func (t *T) Reset()` | No | Yes |

A variable `buf` of type `bytes.Buffer` can call `buf.Write`
because Go can take its address. Passing `buf` to `receipt`
fails. Assigning a value to an interface doesn't take its
address for us. Pass `&buf`.

Use `var _ io.Writer = (*Printer)(nil)` at package level if
we want the compiler to check that `*Printer` satisfies the
interface. No printer has to be constructed.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Nil interfaces

An interface has a **static type** such as `error`. At run time
it can hold a value of a concrete **dynamic type**. A nil
interface has neither a dynamic type nor a dynamic value.

`missing.go`

```go
package main

import "fmt"

type Missing struct {
	ID int
}

func (m *Missing) Error() string {
	return fmt.Sprintf("missing ticket %d", m.ID)
}

func lookup(id int) error {
	if id == 7 {
		return nil
	}
	return &Missing{ID: id}
}

func main() {
	var p *Missing
	var err error = p
	fmt.Println(p == nil, err == nil) // => true false
	fmt.Printf("%T\n", err)           // => *main.Missing
	fmt.Println(lookup(7) == nil)     // => true
}
```

`err` holds a `*Missing` whose value is nil. Calling
`err.Error()` here would enter the method and panic when it
reads `m.ID`. A pointer method can choose to handle a nil
receiver. Calling a method on a nil interface always panics.
Return a literal `nil` for success from a function returning
`error`.

<details>
<summary><strong>Under the hood</strong> · What does an interface copy?</summary>

The standard runtime uses two words for an interface. One
describes the concrete type or a table pairing it with the
interface's methods. The other holds data or points to it.
Converting a large value can require copying it into separate
storage. A pointer still points to the same object.

The compiler can sometimes resolve a call directly and inline
it. Neither an allocation nor an indirect call is required for
every use of an interface. Check a [real call site](./32-stack-heap-and-garbage-collection.md#escape-analysis).

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Type assertions and switches

`labels.go`

```go
package main

import "fmt"

func label(v any) string {
	switch x := v.(type) {
	case nil:
		return "missing"
	case string:
		return x
	case int:
		return fmt.Sprintf("#%d", x)
	default:
		return "unknown"
	}
}

func main() {
	var v any = 7
	n, ok := v.(int)
	fmt.Println(n, ok)                              // => 7 true
	fmt.Println(label(v), label("tea"), label(nil)) // => #7 tea missing
}
```

`v.(T)` checks for the exact dynamic type when `T` is concrete,
or for implementation when `T` is an interface. A failed
single-result assertion panics. The two-result form gives
`T`'s zero value and `false`. Use a switch for several cases.

**Can we compare two interfaces?** Two nil interfaces are equal.
Otherwise the dynamic types must match, then the values must
compare equal. If the matching type is a slice, map or function,
the comparison panics. Testing either interface against `nil`
is safe.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [14. Methods and receivers](./14-methods-and-receivers.md) · [Contents](./README.md#contents) · [16. Generics and constraints](./16-generics-and-constraints.md) →
