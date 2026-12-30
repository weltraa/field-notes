<a id='top'></a>

## Interfaces and method sets

An **interface** describes behavior through methods. A type implements
a basic interface by providing its required methods. This happens
implicitly, without a registration step.

### Asking for one operation

Ask for the smallest interface the caller's value must implement.
An output function that only writes can accept `io.Writer`.

```go
package main

import (
	"bytes"
	"fmt"
	"io"
)

func writeID(w io.Writer, id int) error {
	_, err := fmt.Fprintf(w, "id=%d", id)
	return err
}

func main() {
	var buf bytes.Buffer
	if err := writeID(&buf, 7); err != nil {
		fmt.Println(err)
		return
	}
	fmt.Println(buf.String()) // => id=7
}
```

`io.Writer` requires `Write([]byte) (int, error)`. A `*bytes.Buffer`
provides that method. Parameter names may differ, but parameter and
result types must match exactly.

Embedding interfaces combines their requirements. `io.ReadWriter`
includes both `io.Reader` and `io.Writer`. The empty interface
`any` <sup>Go 1.18</sup> is an alias for `interface{}`. It accepts
any value and promises no methods.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Method sets

A **method set** determines which methods a type provides. For a
defined type `T` other than a pointer or interface, start with these
rules, then account for [promotion][promotion].

| Declared receiver | In the set of `T`? | In the set of `*T`? |
|---|---|---|
| `func (t T) Read() int` | Yes | Yes |
| `func (t *T) Reset()` | No | Yes |

Go can take the address of a variable to call `buf.Write`. Assigning
a value to an interface performs no such adjustment. `writeID` needs
`&buf` because only `*bytes.Buffer` implements `io.Writer`.

A package-level `var _ io.Writer = (*bytes.Buffer)(nil)` checks the
implementation at compile time without constructing a buffer.

[promotion]: ./13-structs-and-embedding.md#which-name-wins

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Nil interfaces

An interface variable has a **static type** such as `error`. At run time
it can hold a value of a concrete **dynamic type**. A nil interface has
neither a dynamic type nor a dynamic value.

```go
package main

import "fmt"

type Failure struct {
	Code int
}

func (f *Failure) Error() string {
	return fmt.Sprintf("code %d", f.Code)
}

func main() {
	var p *Failure
	var err error = p
	fmt.Println(p == nil, err == nil) // => true false
	fmt.Printf("%T\n", err)           // => *main.Failure
}
```

`err` holds a nil pointer of type `*Failure`. Calling `err.Error()`
would enter the method and panic when reading `f.Code`. A pointer method
can handle a nil receiver explicitly. A call on a nil interface always
panics. Return a literal `nil` for success from a function returning
[`error`](./18-errors-and-wrapping.md).

The standard runtime represents an interface with two words. One
identifies the type or its method table. The other holds data or a
pointer to it. Assigning a large value can require a separate copy.
Copying a pointer still points to the same object. The compiler can
sometimes resolve and inline an interface call. Check [allocations][gc]
at the actual call site.

[gc]: ./32-stack-heap-and-garbage-collection.md#escape-analysis

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Type assertions and switches

`v.(T)` checks the exact dynamic type for a concrete `T`. For an
interface `T`, it checks whether the dynamic type implements `T`.
A failed single-result assertion panics. The two-result form returns
the zero value of `T` and `false`.

```go
package main

import "fmt"

func describe(v any) string {
	switch x := v.(type) {
	case nil:
		return "empty"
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
	fmt.Println(n, ok)                      // => 7 true
	fmt.Println(describe(v), describe(nil)) // => #7 empty
}
```

In a case listing one type, `x` has that type. In `case nil`, the default
case or a case listing multiple types, `x` keeps the original interface type.

Two values of the same interface type compare equal if both are nil or
if their dynamic types match and their dynamic values compare equal.
Matching non-comparable dynamic types, such as two `[]int` values, cause
a panic. Comparing an interface with `nil` is safe.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [14. Methods and receivers](./14-methods-and-receivers.md) ·
[Contents](./README.md#contents) ·
[16. Generics and constraints](./16-generics-and-constraints.md) →
