<a id="readme-top"></a>

## Operators and conversions

If three people share ten cookies, each gets three and we have
one left. To ask for the average instead, we need to choose the
type **before** we divide.

### Division and remainders

`shares.go`

```go
package main

import "fmt"

func main() {
	cookies, people := 10, 3
	fmt.Println(cookies/people, cookies%people)            // => 3 1
	fmt.Println(-cookies/people, -cookies%people)          // => -3 -1
	fmt.Println(float64(cookies / people))                 // => 3
	fmt.Printf("%.2f\n", float64(cookies)/float64(people)) // => 3.33
}
```

Integer division truncates toward zero. A nonzero remainder
has the sign of the dividend. Integer division by zero is an
error for a constant divisor of zero and panics at run time.
For the most negative signed integer divided by `-1`, the result
is that same minimum value and the remainder is zero.

**What about constants?** `1 / 2` is zero even before we assign
it to a `float64`. Write `1.0 / 2` for one half.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading an expression

From highest to lowest **binary** precedence, operators in a row
group from the left. Unary operators such as `!`, `-` and `^`
bind more tightly.

| Operators | Use |
|---|---|
| `* / % << >> & &^` | Multiply, divide, take a remainder, shift or mask bits. |
| `+ - \| ^` | Add, subtract, combine bits or concatenate strings with `+`. |
| `== != < <= > >=` | Compare two values. |
| `&&` | Both conditions must hold. |
| `\|\|` | At least one condition must hold. |

`&&` and `||` **short-circuit**. In `n != 0 && total/n > 5`,
a zero `n` makes the first test false, so the division never
runs. Write `0 <= i && i < len(s)` for an index. Go doesn't
chain comparisons or treat a number as a Boolean.

`i++` and `i--` are statements. We can't use `i++` as an
argument. A compound assignment such as `counts[key()] += 2`
evaluates its left side only once.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Checking a conversion

`portions.go`

```go
package main

import (
	"fmt"
	"math"
)

func portion(n int) (uint8, bool) {
	if n < 0 || n > math.MaxUint8 {
		return 0, false
	}
	return uint8(n), true
}

func main() {
	n := 260
	fmt.Println(uint8(n))     // => 4
	fmt.Println(portion(n))   // => 0 false
	fmt.Println(portion(255)) // => 255 true
}
```

`T(x)` converts `x` to type `T` where allowed. A constant such
as `uint8(260)` fails at compile time. Converting the variable
above keeps the low eight bits. Test the original value first.
Converting a float to an integer truncates toward zero. If the
result can't fit, the outcome depends on the implementation.

A variable can overflow during arithmetic too. Unsigned values
wrap modulo `2ⁿ`. Signed addition, subtraction and multiplication
can also overflow without a panic. For nonnegative `a` and `b`
of type `int`, test `a > math.MaxInt-b` before adding them.
Before multiplying, test `b != 0 && a > math.MaxInt/b`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Working with bits

Take `flags := 0b0101` and `mask := 0b0011`. The prefix `0b`
means binary. `0o` and `0x` introduce octal and hexadecimal.

| Expression | Low four bits | Operation |
|---|---|---|
| `flags & mask` | `0001` | Keep the bits set in both. |
| `flags \| mask` | `0111` | Set the selected bits. |
| `flags ^ mask` | `0110` | Toggle the selected bits. |
| `flags &^ mask` | `0100` | Clear the selected bits. |
| `flags << 1` | `1010` | Shift left one position. |

Unary `^x` flips all bits of an integer. Right shift extends the
sign for signed integers and fills with zeros for unsigned ones.
A negative shift count is invalid. Parenthesize a mask when the
grouping might surprise the reader. `1 << 3 + 1` gives `9`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [3. Variables, constants and iota](./3-variables-constants-and-iota.md) · [Contents](./README.md#contents) · [5. Control flow](./5-control-flow.md) →
