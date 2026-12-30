<a id='top'></a>

## Closures and defer

For a function named `f`, writing `f` gives the function value and
`f()` calls it. A function value can be passed to another function,
stored in a variable or returned to a caller.

### Passing a rule

A **callback** lets the caller supply behavior. Here `count` tests each
number in order, calling `keep` once per element before returning.

```go
package main

import "fmt"

func count(nums []int, keep func(int) bool) int {
	n := 0
	for _, v := range nums {
		if keep(v) {
			n++
		}
	}
	return n
}

func main() {
	nums := []int{2, 6, 8}
	limit := 6
	above := func(n int) bool { return n > limit }
	fmt.Println(count(nums, above)) // => 1
	limit = 4
	fmt.Println(count(nums, above)) // => 2
}
```

`func(int) bool` is a function type. Parameter names do not affect its
identity. The **function literal** assigned to `above` creates a
**closure**. It keeps access to the variable `limit`, so changing that
variable changes the next answer.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Keeping state between calls

Returning a closure lets a variable survive the call that created it.

```go
package main

import "fmt"

func counter() func() int {
	n := 0
	return func() int {
		n++
		return n
	}
}

func main() {
	first := counter()
	same := first
	other := counter()
	fmt.Println(first(), same(), other()) // => 1 2 1
}
```

Each call to `counter` creates a separate `n`. Copying `first` preserves
access to the same variable. Concurrent calls through `first` and `same`
would need [synchronization](./30-synchronization.md). The captured
variable lives as long as needed. Its [storage][storage] depends on how
the closure is used.

[storage]: ./32-stack-heap-and-garbage-collection.md

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Capturing loop variables

A loop variable declared with `:=` belongs to one iteration
<sup>Go 1.22</sup>. This applies to `for i := range 3` and to a loop such
as `for i := 0; i < 3; i++`. Using `=` assigns to an existing variable
instead.

```go
package main

import "fmt"

func main() {
	var fresh, shared []func() int
	for i := range 3 {
		fresh = append(fresh, func() int { return i })
	}

	var i int
	for i = range 3 {
		shared = append(shared, func() int { return i })
	}

	fmt.Println(fresh[0](), fresh[1](), fresh[2]())    // => 0 1 2
	fmt.Println(shared[0](), shared[1](), shared[2]()) // => 2 2 2
}
```

The second loop ends with `i` equal to `2`. Each of its closures reads
that same variable. A concurrent read while the loop updates `i` could
cause a data race.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Scheduling a call on return

`defer` schedules a call for the end of the enclosing function. The
function value and arguments are evaluated immediately. Deferred calls
run in reverse order after the function sets its results.

```go
package main

import "fmt"

func next() (n int) {
	n = 4
	defer fmt.Println("saved", n)
	defer func() { fmt.Println("current", n) }()
	return n + 1
}

func main() {
	fmt.Println("result", next())
	// => current 5
	// => saved 4
	// => result 5
}
```

The first `defer` saves `4` as an argument. The second saves a closure
that reads `n` after `return n + 1` sets it to `5`. A deferred closure
can also change a named result before the caller receives it.

Schedule cleanup immediately after acquiring a resource, such as
[opening a file][file]. A `defer` inside a loop waits for the function
to exit. Put one iteration in a helper to release resources each time.
Deferred calls also run during [panic](./19-panic-and-recover.md)
unwinding. `os.Exit` skips them.

[file]: ./23-files-and-streams.md#opening-and-closing-files

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [06. Functions and variadic arguments][previous] ·
[Contents](./README.md#contents) ·
[08. Arrays](./08-arrays.md) →

[previous]: ./06-functions-and-variadic-arguments.md
