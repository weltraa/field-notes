<a id='top'></a>

## Operators and conversions

Operand types determine what an operator does. To divide two numeric
variables, both must have the same type. Use `T(x)` to convert `x` to
type `T`.

### Division and remainders

Integer division truncates toward zero. A nonzero remainder has the
sign of the dividend. To keep the fractional part, convert the operands
before dividing.

```go
package main

import "fmt"

func main() {
	x, y := 10, 3
	fmt.Println(x/y, x%y)                       // => 3 1
	fmt.Println(-x/y, -x%y)                     // => -3 -1
	fmt.Println(float64(x / y))                 // => 3
	fmt.Printf("%.2f\n", float64(x)/float64(y)) // => 3.33
}
```

`1 / 2` is zero even when assigned to a `float64`. Write `1.0 / 2` for
one half. For integer `/` and `%`, a constant zero divisor is a compile
error and a zero divisor at run time causes a panic. Dividing the minimum
signed integer of a given type by `-1` gives that minimum again, with
remainder zero.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Reading an expression

Binary operators appear below from highest to lowest **precedence**.
Operators in the same row group from the left. Unary operators such as
`!`, `-` and `^` bind more tightly.

| Operators | Use |
|---|---|
| `* / % << >> & &^` | Multiply, divide, take a remainder, shift or mask. |
| `+ - \| ^` | Add, subtract, combine bits or join strings with `+`. |
| `== != < <= > >=` | Compare two values. |
| `&&` | Both conditions must hold. |
| `\|\|` | At least one condition must hold. |

`&&` and `||` **short-circuit**. They evaluate the right operand only
when needed. In `n != 0 && total/n > 5`, a zero `n` skips the division.
Write `0 <= i && i < len(s)` to check an index. Go requires Boolean
conditions and does not chain numeric comparisons.

`i++` and `i--` are statements, so neither can serve as an argument.
A compound assignment such as `counts[key()] += 2` evaluates its left
side only once.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Checking a conversion

A conversion of a constant must fit the target type. `uint8(260)` fails
to compile. Converting an integer variable to `uint8` keeps the low eight
bits. Check the original value before narrowing it.

```go
package main

import (
	"fmt"
	"math"
)

func asByte(n int) (uint8, bool) {
	if n < 0 || n > math.MaxUint8 {
		return 0, false
	}
	return uint8(n), true
}

func main() {
	n := 260
	fmt.Println(uint8(n))    // => 4
	fmt.Println(asByte(n))   // => 0 false
	fmt.Println(asByte(255)) // => 255 true
}
```

Converting a floating-point variable to an integer truncates toward
zero. If the result cannot fit, the outcome is implementation-dependent.

Arithmetic can also overflow. Unsigned results wrap modulo 2ⁿ. Signed
addition, subtraction and multiplication can overflow without a panic.
For nonnegative `int` values `a` and `b`, use `math.MaxInt`
<sup>Go 1.17</sup> to detect overflow before computing a result.

- Before `a + b`, test `a > math.MaxInt-b`.
- Before `a * b`, test `b != 0 && a > math.MaxInt/b`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Working with bits

The prefixes `0b` and `0o` <sup>Go 1.13</sup> indicate binary and octal.
Use `0x` for hexadecimal. The table uses `flags := 0b0101` and
`mask := 0b0011`.

| Expression | Low four bits | Operation |
|---|---|---|
| `flags & mask` | `0001` | Keep bits set in both. |
| `flags \| mask` | `0111` | Set the selected bits. |
| `flags ^ mask` | `0110` | Toggle the selected bits. |
| `flags &^ mask` | `0100` | Clear the selected bits. |
| `flags << 1` | `1010` | Shift left one position. |

Unary `^x` flips every bit of an integer. Right shift extends the sign
for signed integers and fills with zeros for unsigned integers. A shift
count can have a signed type <sup>Go 1.13</sup>. A negative constant
count fails to compile and a negative count at run time panics.

`1 << 3 + 1` gives `9` because shifting binds more tightly than addition.
Write `1 << (3 + 1)` to shift by four places.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [03. Variables, constants and iota](./03-variables-constants-and-iota.md) ·
[Contents](./README.md#contents) ·
[05. Control flow](./05-control-flow.md) →
