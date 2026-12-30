<a id='top'></a>

## Panic and recover

A **panic** interrupts ordinary execution and unwinds the current
goroutine's call stack. Return an [error](./18-errors-and-wrapping.md)
for expected failures. A broken internal invariant can justify a panic.

### Following a panic

A function can contain a known panic by calling `recover` directly in
a deferred function. Here `run` handles a private failure type and
propagates any other panic.

```go
package main

import "fmt"

type invalidState int

func step(state int) {
	defer fmt.Println("cleanup")
	if state < 0 {
		panic(invalidState(state))
	}
	fmt.Println("step complete")
}

func run(state int) (err error) {
	defer func() {
		v := recover()
		if v == nil {
			return
		}
		s, ok := v.(invalidState)
		if !ok {
			panic(v)
		}
		err = fmt.Errorf("invalid state %d", s)
	}()
	step(state)
	fmt.Println("run complete")
	return nil
}

func main() {
	fmt.Println(run(-1))
	// => cleanup
	// => invalid state -1
}
```

1. `panic` stops ordinary execution in `step`. Its deferred call prints
   `cleanup`.
2. The panic reaches `run`. Its deferred closure calls `recover` and
   recognizes `invalidState`.
3. The closure sets the named result `err` and returns normally.
   `run` returns that error to `main`. Execution never resumes at the
   statement following `step(state)`.

For an ordinary invalid input, check the value and return an error
directly. Recover only where the caller can discard incomplete work
or restore a consistent state.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Where recovery works

| Call to `recover()` | Result |
|---|---|
| Directly in a deferred function during panic | The panic value. |
| In an ordinary helper called by that function | `nil` |
| In a different goroutine | Cannot catch the original panic. |
| During a normal return | `nil` |

`defer recover()` has no deferred function body that calls `recover`
directly. Use a closure as above. On recovery, remaining deferred calls
in the recovering function still run.

With the default settings, `panic(nil)` causes a runtime panic with a
non-nil value <sup>Go 1.21</sup>. This makes successful recovery
distinguishable from an ordinary return. A [typed nil][typed] inside
an interface already has a dynamic type.

[typed]: ./15-interfaces-and-method-sets.md#nil-interfaces

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Leaving a program

| Path | Effect on pending deferred calls |
|---|---|
| `return` | Run in reverse order in the returning function. |
| Unrecovered panic | Unwind that goroutine, then terminate the program. |
| `os.Exit` or `log.Fatal` | Exit immediately, skipping pending defers. |
| Return from `main` | Run its defers and exit without waiting for workers. |

Recovery does not roll back changes, unlock a mutex or cancel other work.
Arrange cleanup with [`defer`](./07-closures-and-defer.md) and
[join workers](./25-goroutines.md) explicitly. Fatal runtime failures
such as stack exhaustion can terminate the program without recovery.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [18. Errors and wrapping](./18-errors-and-wrapping.md) ·
[Contents](./README.md#contents) ·
[20. Packages and modules](./20-packages-and-modules.md) →
