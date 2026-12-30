<a id='top'></a>

## Variables, constants and iota

A **variable** stores a value that can change. A **constant** is a
Boolean, numeric or string value known at compile time.

### Declaring and assigning variables

| Form | Effect |
|---|---|
| `var n int` | Declare an `int` with its [zero value][zero]. |
| `var n int64 = 3` | Set the type and initial value explicitly. |
| `var n = 3` | Infer `int`, even at package level. |
| `n := 3` | Declare a local variable inside a function. |
| `n = 3` | Assign to an existing variable. |
| `x, y = y, x` | Evaluate both values before storing either one. |

[zero]: ./02-types-and-zero-values.md#starting-at-zero

Use mixed capitals for names with several words, as in `userID` and
`maxWidth`. A package-level name starting with an uppercase letter is
[exported](./20-packages-and-modules.md#packages-and-imports). A local
name stays local regardless of its spelling.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Reusing a name

A short declaration can reuse a variable from the **same block** if its
type stays the same and at least one nonblank name is new. Parameters
count as part of the function body's block.

```go
package main

import "fmt"

func main() {
	seconds := 125
	minutes, seconds := seconds/60, seconds%60
	fmt.Println(minutes, seconds) // => 2 5

	if seconds := 30; seconds < 60 {
		fmt.Println(seconds) // => 30
	}
	fmt.Println(seconds) // => 5
}
```

`minutes` is new, so the second declaration assigns `5` to the existing
`seconds`. The `if` introduces a new block. Its `seconds` **shadows** the
outer variable until the block ends.

Inside a branch, `result, err := f()` can silently shadow a `result`
declared outside the branch. Use `=` to update the outer variables if
both names already exist.

The blank identifier `_` discards a value. It can stand in for an unused
loop index. Check a returned [error](./18-errors-and-wrapping.md) before
using the accompanying result.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Typed and untyped constants

An **untyped** constant can take the type its context requires if the
value is representable in that type. A **typed** constant already has
a specific type.

```go
package main

import "fmt"

func main() {
	const kilo = 1_000
	const half = 1.0 / 2
	const large = 1 << 80
	const grams int64 = 3 * kilo
	var ratio float32 = half

	fmt.Println(grams, ratio)         // => 3000 0.5
	fmt.Println(large >> 78)          // => 4
	fmt.Printf("%T %T\n", kilo, half) // => int float64
}
```

`grams` has type `int64`. The underscore in `1_000` <sup>Go 1.13</sup>
groups digits for readability. A call such as `time.Now()` must run to
produce a value, so it cannot initialize a constant.

When a variable gets its type from an untyped constant, integer, rune,
floating-point and complex constants default to `int`, `rune`, `float64`
and `complex128` respectively. Boolean and string constants default to
`bool` and `string`.

The compiler evaluates `large >> 78` exactly before the result needs
to fit in an `int`. Passing `large` directly to `fmt.Println` would
require an `int` and fail to compile. Compilers can impose limits on
constant precision.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Numbering choices and flags

`iota` counts specifications within a `const` declaration from zero.
Omitting the expression list repeats the previous one, including its
explicit type, with the new `iota`.

```go
package main

import "fmt"

type State uint8

const (
	Unknown State = iota
	Idle
	Running
)

type Mode uint8

const (
	Read Mode = 1 << iota
	Write
	Execute
)

func main() {
	mode := Read | Execute
	fmt.Println(Unknown, Idle, Running) // => 0 1 2
	fmt.Println(mode, mode&Write != 0)  // => 5 false
}
```

Names in the same specification share one `iota` value. A specification
with `_` can reserve a number. Use consecutive values for one choice and
[separate bits](./04-operators-and-conversions.md#working-with-bits) for
flags that can be combined.

`State(99)` is legal. Validate external input. Use explicit numbers for
codes stored in files because inserting a specification can renumber
later constants.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [02. Types and zero values](./02-types-and-zero-values.md) ·
[Contents](./README.md#contents) ·
[04. Operators and conversions](./04-operators-and-conversions.md) →
