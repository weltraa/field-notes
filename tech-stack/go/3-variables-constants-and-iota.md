<a id="readme-top"></a>

## Variables, constants and iota

We can give a quantity a name before we know its value. A
**variable** can change as orders arrive. A **constant** must
have a value the compiler can work out.

### Declaring and assigning variables

| Form | When to use it |
|---|---|
| `var cups int` | Start with the [zero value](./2-types-and-zero-values.md#starting-at-zero). |
| `var cups int64 = 3` | Choose the type even though we have an initializer. |
| `var cups = 3` | Infer the type, here `int`. Works at package level. |
| `cups := 3` | Introduce a local variable inside a function. |
| `cups = 3` | Assign to an existing variable. |
| `left, right = right, left` | Evaluate both values before storing either one. |

Use `MixedCaps` for names with several words, as in `orderID`
and `maxCups`. A name beginning with an uppercase letter can
be [exported](./20-packages-and-modules.md#packages-and-imports). Local names stay local.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reusing a name

A short declaration can reuse a variable from the **same block**
if its type stays the same and at least one nonblank name is new.
Parameters count as part of the function body's block.

`change.go`

```go
package main

import "fmt"

func main() {
	cents := 275
	dollars, cents := cents/100, cents%100
	fmt.Println(dollars, cents) // => 2 75

	if cents := 50; cents < 100 {
		fmt.Println(cents) // => 50
	}
	fmt.Println(cents) // => 75
}
```

The `if` introduces a new block. Its `cents` **shadows** the
outer variable. To change the outer one, assign with `=`.
Watch for this when a branch computes `result, err := ...`
and we expect to use `result` after the branch.

The blank identifier `_` discards a value. Use it for an
unneeded index. Handle an [error](./18-errors-and-wrapping.md) before using the result.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Typed and untyped constants

`weights.go`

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

`kilo` is an **untyped** integer constant. It can fit several
types. `grams` already has type `int64`. We can declare Boolean,
numeric and string constants. Underscores in a literal such as
`1_000` separate digits for the reader. A call such as
`time.Now()` has to run, so its result can't be a constant.

<details>
<summary><strong>Under the hood</strong> · Why can we shift a number too large for an integer variable?</summary>

Constant arithmetic can keep the exact value until we need a
machine type. Here `large` never has to fit in an `int`. The
shifted result does. Passing `large` itself to `Println` would
require the default type `int` and fail to compile.

Without a target type, untyped integer, rune, floating-point and
complex constants default to `int`, `rune`, `float64` and
`complex128`. Boolean and string constants default to `bool` and
`string`. Compilers can impose limits on constant precision.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Numbering choices and flags

`tickets.go`

```go
package main

import "fmt"

type State uint8

const (
	Unknown State = iota
	Queued
	Ready
)

type Extras uint8

const (
	Milk Extras = 1 << iota
	Honey
	Ice
)

func main() {
	order := Milk | Ice
	fmt.Println(Unknown, Queued, Ready)  // => 0 1 2
	fmt.Println(order, order&Honey != 0) // => 5 false
}
```

`iota` counts specifications in a `const` declaration starting
at zero. Two names on the same specification see the same count.
An omitted expression list repeats the last one, including any
explicit type, with the new `iota`. A line with `_` can reserve
a number.

Use consecutive values for one choice and [bits](./4-operators-and-conversions.md#working-with-bits)
for choices we can combine. `State(99)` is still legal. Validate
external input and assign explicit numbers for codes we keep in
files. Inserting a name can renumber everything below it.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [2. Types and zero values](./2-types-and-zero-values.md) · [Contents](./README.md#contents) · [4. Operators and conversions](./4-operators-and-conversions.md) →
