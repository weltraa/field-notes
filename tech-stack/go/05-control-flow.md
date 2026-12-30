<a id='top'></a>

## Control flow

Use `if` to test a Boolean condition, `switch` to choose among cases and
`for` to repeat a block. Go uses `for` for every form of loop.

### Keeping a name inside a branch

A short statement before the `if` condition runs once. Its names are
available in the condition and every branch, including `else`.

```go
package main

import (
	"fmt"
	"strconv"
)

func sign(text string) string {
	if n, err := strconv.Atoi(text); err != nil {
		return "invalid"
	} else if n < 0 {
		return "negative"
	}
	return "nonnegative"
}

func main() {
	fmt.Println(sign("x"))  // => invalid
	fmt.Println(sign("-2")) // => negative
	fmt.Println(sign("0"))  // => nonnegative
}
```

The first branch returns early on a parsing error. If the function also
needs `n` after the `if`, move the declaration to the preceding line.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Choosing a case

An expression switch evaluates its expression once. A switch without
an expression uses `true`, so each case can test a condition. The first
match wins. `default` handles the remaining cases. Here the two switches
classify a few groups of ASCII characters.

```go
package main

import "fmt"

func classify(ch rune) string {
	switch ch {
	case ' ', '\t', '\n':
		return "space"
	}
	switch {
	case '0' <= ch && ch <= '9':
		return "digit"
	case 'a' <= ch && ch <= 'z':
		return "lowercase"
	default:
		return "other"
	}
}

func main() {
	fmt.Println(classify('\t')) // => space
	fmt.Println(classify('5'))  // => digit
	fmt.Println(classify('?'))  // => other
}
```

Each case normally ends the switch. An explicit `fallthrough` at the end
of a nonfinal expression case enters the next body without testing it.
Group alternatives in one case when they share a body. To choose by
dynamic type, see [type switches][types].

[types]: ./15-interfaces-and-method-sets.md#type-assertions-and-switches

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Choosing a loop

| Form | Behavior |
|---|---|
| `for i := 0; i < n; i++` | Specify the starting value, test and step. |
| `for n > 0` | Repeat while the condition holds. |
| `for` | Repeat until an exit inside the loop. |
| `for range n` | Repeat `n` times. |
| `for i := range n` | Visit the integers from `0` through `n-1`. |
| `for i, v := range s` | Get each index and element of an array or slice. |

Ranging over an integer <sup>Go 1.22</sup> gives no iterations when
`n <= 0`. The variables produced by `range` depend on its operand.

- A [map](./10-maps.md) yields keys and optionally their values.
- A [string](./11-strings-bytes-and-runes.md) yields byte offsets and
  optionally the decoded runes.
- A [channel](./26-channels.md) yields received values until closed
  and drained.
- An [iterator function](./17-iterators-and-algorithms.md)
  <sup>Go 1.23</sup> yields up to two values per iteration.

In `for _, v := range s`, `_` discards the index and `v` holds a copy of
the element. Assigning to `v` leaves the element unchanged. To replace
elements, use `for i := range s` and assign to `s[i]`. A slice loop
uses its original length even if the body appends to the slice.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Leaving a loop

A label lets a nested loop stop an enclosing loop. This search prints
the coordinates of the first negative value.

```go
package main

import "fmt"

func main() {
	grid := [][]int{{0, 2}, {-4, 3}}
search:
	for i, row := range grid {
		for j, n := range row {
			if n >= 0 {
				continue
			}
			fmt.Println(i, j) // => 1 0
			break search
		}
	}
}
```

`continue` skips to the next iteration of the inner loop, even from a
switch inside that loop. An unlabeled `break` leaves the innermost `for`,
`switch` or `select`. Here it would exit only the inner loop.
`break search` ends both loops. In a function that returns the
coordinates, `return i, j` would end the search directly.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [04. Operators and conversions](./04-operators-and-conversions.md) ·
[Contents](./README.md#contents) ·
[06. Functions and variadic arguments][next] →

[next]: ./06-functions-and-variadic-arguments.md
