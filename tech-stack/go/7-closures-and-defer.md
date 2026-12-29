<a id="readme-top"></a>

## Closures and defer

Writing `price` gives us a function value if `price` names a
function. Writing `price(3)` calls it. We can save a function
for later, hand it to another function or create one on the spot.

### Passing a rule

`orders.go`

```go
package main

import "fmt"

func count(orders []int, keep func(int) bool) int {
	n := 0
	for _, cups := range orders {
		if keep(cups) {
			n++
		}
	}
	return n
}

func main() {
	sizes := []int{2, 6, 8}
	limit := 6
	needsTwo := func(n int) bool { return n > limit }
	fmt.Println(count(sizes, needsTwo)) // => 1
	limit = 4
	fmt.Println(count(sizes, needsTwo)) // => 2
}
```

`func(int) bool` is a function type. Parameter names don't
affect its identity. The **function literal** in `main` creates
a **closure** that keeps access to `limit`. Changing `limit`
changes the next answer. Here `count` calls the rule once per
order, in order, and finishes all calls before returning.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Keeping state between calls

`counter.go`

```go
package main

import "fmt"

func tickets() func() int {
	next := 0
	return func() int {
		next++
		return next
	}
}

func main() {
	front := tickets()
	same := front
	window := tickets()
	fmt.Println(front(), same(), window()) // => 1 2 1
}
```

Each call to `tickets` creates a separate `next`. Copying
`front` preserves access to the same counter. Concurrent calls
through those two names would need [synchronization](./30-synchronization.md).
The captured state lives as long as needed. Its [storage](./32-stack-heap-and-garbage-collection.md)
depends on how the closure is used.

<details>
<summary><strong>Under the hood</strong> · Which loop variable does a closure keep?</summary>

In `for i := range 3` each iteration declares its own `i`.
Three saved functions returning `i` give us `0`, `1` and `2`.
The three-clause form `for i := 0; i < 3; i++` also gives each
iteration its own variable.

With `var i int` followed by `for i = range 3` all three
functions refer to one variable. Calling them after the loop
gives us `2` three times. Concurrent reads while the loop
assigns to that variable can race.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Scheduling a call on return

Suppose we want the count both before and after packing. The
time when we read the argument matters.

`closing.go`

```go
package main

import "fmt"

func pack() (left int) {
	left = 7
	defer fmt.Println("before", left)
	defer func() { fmt.Println("after", left) }()
	return left - 6
}

func main() {
	fmt.Println("left", pack())
	// => after 1
	// => before 7
	// => left 1
}
```

1. `defer` evaluates the function and its arguments immediately.
   The first call saves `7`. The second saves a closure.
2. `return` sets the named result `left` to `1`.
3. Deferred calls run in reverse order. The closure reads `1`.
   A deferred closure can also change a named result.
4. The caller receives the final result.

Place a deferred cleanup just after a successful acquisition,
as in [opening a file](./23-files-and-streams.md#opening-and-closing-files).
A defer belongs to the surrounding function. In a long loop,
put one iteration in a helper so resources are released each
time. Deferred calls also run during [panic](./19-panic-and-recover.md) unwinding.
`os.Exit` skips them.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [6. Functions and variadic arguments](./6-functions-and-variadic-arguments.md) · [Contents](./README.md#contents) · [8. Arrays](./8-arrays.md) →
