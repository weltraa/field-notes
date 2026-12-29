<a id="readme-top"></a>

## Panic and recover

A missing order is an ordinary [error](./18-errors-and-wrapping.md). Finding an
impossible state in our own code can justify a **panic**.
The difference matters to the caller. A panic interrupts the
ordinary sequence of calls and returns.

### Following a panic

Imagine a programmer accidentally gave a packing machine a
box size of zero. We'll catch that specific programming mistake
at a boundary where we can discard the unfinished job.

`machine.go`

```go
package main

import "fmt"

type badSize int

func pack(size int) {
	defer fmt.Println("release tray")
	if size <= 0 {
		panic(badSize(size))
	}
	fmt.Println("packed")
}

func run(size int) (err error) {
	defer func() {
		v := recover()
		if v == nil {
			return
		}
		n, ok := v.(badSize)
		if !ok {
			panic(v)
		}
		err = fmt.Errorf("invalid box size %d", n)
	}()
	pack(size)
	fmt.Println("job complete")
	return nil
}

func main() {
	fmt.Println(run(0))
	// => release tray
	// => invalid box size 0
}
```

1. `panic` stops ordinary execution of `pack`. Its deferred
   call releases the tray.
2. The panic reaches `run`. Its deferred closure calls `recover`
   and recognizes the private type `badSize`.
3. The closure assigns the [named result](./7-closures-and-defer.md#scheduling-a-call-on-return).
   `run` returns to `main`. Execution never reaches
   `fmt.Println("job complete")` for this call.

For an ordinary size supplied by a customer, a range check and
an immediate error return would be simpler. The example shows
how to isolate a panic in code we control.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Where recovery works

| Call | Result |
|---|---|
| `recover()` directly in the body of a deferred function during a panic | Get the panic value and stop unwinding if the function returns normally. |
| `recover()` in an ordinary helper called by that function | `nil` |
| `recover()` in a different goroutine | Can't catch the original panic. |
| `recover()` during a normal return | `nil` |

Writing `defer recover()` doesn't provide a deferred function
body that directly calls `recover`. Use a closure as above.
Re-panic with `panic(v)` for failures outside the boundary's
contract. A blank recovery that returns success can hide
partially updated state.

<details>
<summary><strong>Under the hood</strong> · What if the panic value is <code>nil</code>?</summary>

With the standard settings, `panic(nil)` causes a run-time
panic with a non-nil value. A successful direct call to
`recover` during unwinding therefore gives us a value we can
distinguish from an ordinary return. A typed nil inside an
interface is a [different case](./15-interfaces-and-method-sets.md#nil-interfaces).

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Leaving a program

| Path | What happens to deferred calls? |
|---|---|
| `return` | Calls run in reverse order in that function. |
| Unrecovered panic | Calls run while unwinding that goroutine. The program then terminates. |
| `os.Exit(code)` or `log.Fatal` | The process exits without running pending defers. |
| Return from `main` | Its own defers run. Other goroutines don't get an automatic chance to finish. |

Recovering doesn't roll back changes, unlock a mutex or cancel
other work. Arrange cleanup with [defer](./7-closures-and-defer.md) and [join workers](./25-goroutines.md)
explicitly. Fatal runtime failures such as stack exhaustion can
terminate the process without giving us a chance to recover.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [18. Errors and wrapping](./18-errors-and-wrapping.md) · [Contents](./README.md#contents) · [20. Packages and modules](./20-packages-and-modules.md) →
