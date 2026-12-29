<a id="readme-top"></a>

## Control flow

Use `if` when a question has a yes or no answer. Use `switch`
when several cases lead to different answers. Use `for` to keep
asking the same question.

### Keeping a name inside a branch

A shop writes the number of cups on each order. We want to
distinguish a misspelled number from a valid but empty order.

`quantity.go`

```go
package main

import (
	"fmt"
	"strconv"
)

func describe(text string) string {
	if n, err := strconv.Atoi(text); err != nil {
		return "invalid number"
	} else if n <= 0 {
		return "empty order"
	}
	return "ready to pack"
}

func main() {
	fmt.Println(describe("two")) // => invalid number
	fmt.Println(describe("0"))   // => empty order
	fmt.Println(describe("2"))   // => ready to pack
}
```

The short statement before the condition runs once. Its names
are available in every branch, including `else`. If we also need
`n` after the `if`, put the declaration on the preceding line.
Returning early lets the rest of a function handle a valid order.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing a case

`shipping.go`

```go
package main

import "fmt"

func shipping(city string, cups int) string {
	switch city {
	case "Monterrey", "Guadalupe":
		return "local"
	}
	switch {
	case cups <= 6:
		return "small box"
	case cups <= 12:
		return "large box"
	default:
		return "several boxes"
	}
}

func main() {
	fmt.Println(shipping("Monterrey", 4)) // => local
	fmt.Println(shipping("Puebla", 8))    // => large box
}
```

An expression switch evaluates its expression once. A switch
without one uses `true`, so we can test conditions in order.
The first match wins. `default` handles the remaining cases.

Go leaves the switch at the end of a case. An explicit
`fallthrough` at the end of a nonfinal expression case enters
the next body without testing it. Grouping alternatives on
one line is usually clearer. To choose by dynamic type, see
[type switches](./15-interfaces-and-method-sets.md#type-assertions-and-switches).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing a loop

| Form | When to use it |
|---|---|
| `for i := 0; i < n; i++` | We need control over the starting point or step. |
| `for n > 0` | Keep going while a condition holds. |
| `for` | Stop inside the loop with `break` or `return`. |
| `for range n` | Repeat `n` times. A signed count at or below zero gives no iterations. |
| `for i := range n` | Use the numbers from `0` up to but excluding `n`. |
| `for i, v := range s` | Visit each index and value of an array or slice. Use `_` to discard the index. |

With one variable, ranging over a [map](./10-maps.md) gives keys and
ranging over a [string](./11-strings-bytes-and-runes.md) gives byte offsets. A [channel](./26-channels.md)
yields received values. We can also range over [iterator functions](./17-iterators-and-algorithms.md).

**Why didn't the slice change?** In `for _, v := range s`,
`v` receives a copy of each element. Assigning to `v` changes
only the loop variable. Use `for i := range s` and assign to
`s[i]` to replace the elements. The loop uses the original
slice length even if we append to `s` along the way.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Leaving a loop

`shelves.go`

```go
package main

import "fmt"

func main() {
	rows := [][]int{{0, 2}, {4, 3}}
search:
	for row, bins := range rows {
		for col, stock := range bins {
			if stock < 3 {
				continue
			}
			fmt.Println(row, col) // => 1 0
			break search
		}
	}
}
```

`continue` skips to the next iteration. An ordinary `break`
would leave just the inner loop. A label lets us leave the
outer one too. In a search function we could return the two
indices immediately.

**What if there's a switch in the loop?** An unlabeled `break`
leaves the innermost `for`, `switch` or `select`. Use `continue`
to start the loop's next iteration from inside a switch.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [4. Operators and conversions](./4-operators-and-conversions.md) · [Contents](./README.md#contents) · [6. Functions and variadic arguments](./6-functions-and-variadic-arguments.md) →
