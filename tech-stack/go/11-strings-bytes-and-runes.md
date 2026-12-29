<a id="readme-top"></a>

## Strings, bytes and runes

How long is `"café"`? To reserve room in a file we need five
bytes. To visit its Unicode code points we take four steps.
To move a cursor we may need a third way to count.

### Counting bytes and runes

`cafe.go`

```go
package main

import (
	"fmt"
	"unicode/utf8"
)

func main() {
	s := "café"
	fmt.Println(len(s), utf8.RuneCountInString(s)) // => 5 4
	fmt.Printf("% x\n", s)                         // => 63 61 66 c3 a9
	for offset, r := range s {
		fmt.Printf("%d %c %U\n", offset, r, r)
		// => 0 c U+0063
		// => 1 a U+0061
		// => 2 f U+0066
		// => 3 é U+00E9
	}
}
```

A `string` holds immutable bytes. A `byte` is a `uint8`.
A `rune` is an `int32` commonly used for a Unicode code point.
UTF-8 encodes a valid code point in one to four bytes.

| Expression | Result | Work |
|---|---|---|
| `len(s)` | 5 bytes | Constant time. |
| `s[3]` | The byte `0xc3` | Constant time. |
| `s[3:]` | `"é"` | A substring starting at byte offset 3. |
| `utf8.RuneCountInString(s)` | 4 runes | One scan. |
| `[]rune(s)` | `[99 97 102 233]` | Decode the string and store one `int32` per rune. |

**Does a rune always match one visible character?** The string
`"e\u0301"` contains an `e` and a combining accent. It can look
like `"é"`. The byte sequences differ, so `==` reports false.
Go performs no automatic normalization. A user-perceived
character can span several runes.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Handling invalid UTF-8

`decode.go`

```go
package main

import (
	"fmt"
	"unicode/utf8"
)

func main() {
	for _, s := range []string{"\xff", "\uFFFD"} {
		r, size := utf8.DecodeRuneInString(s)
		fmt.Printf("%U %d %t\n", r, size, utf8.ValidString(s))
		// => U+FFFD 1 false
		// => U+FFFD 3 true
	}
}
```

A string may contain arbitrary bytes. Cutting `"café"[:4]`
leaves half of `é`. For invalid input, `range` returns
`utf8.RuneError` and advances one byte. For the actual replacement
character the width is three. On an empty string `DecodeRuneInString`
returns `RuneError` with width zero. Stop before decoding again.

Use `[]byte` for binary data or editing. When the edit is at
a known ASCII position, we can change a single byte.

`edit.go`

```go
package main

import "fmt"

func main() {
	s := "café"
	b := []byte(s)
	b[0] = 'C'
	fmt.Println(s, string(b)) // => café Café
	r := []rune(s)
	r[3] = 'e'
	fmt.Println(string(r)) // => cafe
}
```

Replacing `é` with `e` shortens the encoded string by one byte.
Editing by rune keeps the code points intact. A round trip through
`[]rune` can replace invalid bytes. Use `strconv.Itoa(65)` for
`"65"`. Converting a code point with `string('A')` gives `"A"`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Writing text and bytes

| Literal | Meaning |
|---|---|
| `'é'` | An untyped rune constant. |
| `"é"` or `"\u00e9"` | A string holding the UTF-8 encoding. |
| `"\xe9"` | One byte with value 233. |
| `"tea\nmilk"` | Two lines separated by a newline. |
| `` `tea` `` | A raw string literal. Backslashes stay literal and a line break can be part of the string. |

A raw string is delimited by backticks. It cannot contain a
backtick. Carriage returns inside it are discarded.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Building and keeping text

`label.go`

```go
package main

import (
	"fmt"
	"strings"
)

func main() {
	items := []string{"tea", "milk"}
	fmt.Println(strings.Join(items, " + ")) // => tea + milk

	var b strings.Builder
	for i, item := range items {
		if i > 0 {
			b.WriteString(", ")
		}
		b.WriteString(strings.ToUpper(item))
	}
	fmt.Println(b.String()) // => TEA, MILK
}
```

Use `+` for a few pieces and `strings.Join` for existing strings.
For a loop, a `strings.Builder` can reuse spare capacity. Don't
copy a nonzero builder. Repeated `s += piece` can recopy growing
prefixes and take quadratic time.

<details>
<summary><strong>Under the hood</strong> · Does a substring keep all the bytes alive?</summary>

The standard runtime uses a data pointer and byte length for a
string. Slicing usually shares the bytes. If a short field from
a large line must survive, `strings.Clone(field)` can let the
original storage go. Measure [retained memory](./35-profiling-and-tracing.md) first.

Converting between `string` and `[]byte` gives independent
behavior. Editing the bytes can't change the string. Budget for
a copy in either direction. A compiler can elide one when the
difference is unobservable.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [10. Maps](./10-maps.md) · [Contents](./README.md#contents) · [12. Pointers](./12-pointers.md) →
