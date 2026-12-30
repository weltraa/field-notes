<a id='top'></a>

## Strings, bytes and runes

A `string` is an immutable sequence of bytes. A `byte` is an alias for
`uint8`. A `rune` is an alias for `int32`, commonly used for a Unicode
code point. UTF-8 encodes a Unicode scalar value in one to four bytes.

### Counting bytes and runes

`len` counts bytes. Indexing reads one byte. A `range` loop decodes
runes and reports the starting **byte offset** of each.

```go
package main

import (
	"fmt"
	"unicode/utf8"
)

func main() {
	s := "año"
	fmt.Println(len(s), utf8.RuneCountInString(s)) // => 4 3
	fmt.Printf("% x\n", s)                         // => 61 c3 b1 6f

	for i, r := range s {
		fmt.Printf("%d %c %U\n", i, r, r)
		// => 0 a U+0061
		// => 1 ñ U+00F1
		// => 3 o U+006F
	}
}
```

`s[1]` reads `0xc3` and `s[1:3]` yields `"ñ"`. Both `len(s)` and
`s[i]` take constant time. Counting runes requires a scan. Converting to
`[]rune` decodes the string and stores one `int32` per rune.

One visible character can span several runes. `"n\u0303"` combines
`n` with a tilde. It can look like `"ñ"`, yet the strings compare
unequal because their bytes differ. Go performs no automatic normalization.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Handling invalid UTF-8

Any bytes can form a string. Slicing `"año"[:2]` splits a UTF-8 encoding.
On invalid input, `range` yields `utf8.RuneError` and advances one byte.
The width distinguishes a decoding failure from a real replacement
character.

```go
package main

import (
	"fmt"
	"unicode/utf8"
)

func main() {
	for _, s := range []string{"\xff", "\uFFFD", ""} {
		r, size := utf8.DecodeRuneInString(s)
		fmt.Printf("%U %d %t\n", r, size, utf8.ValidString(s))
		// => U+FFFD 1 false
		// => U+FFFD 3 true
		// => U+FFFD 0 true
	}
}
```

Width zero means the input is empty. Stop before decoding again.
A round trip through `[]rune` replaces invalid bytes. Use `[]byte` to
preserve binary data or edit individual bytes.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Writing text and bytes

| Literal | Meaning |
|---|---|
| `'ñ'` | An untyped rune constant. |
| `"ñ"` or `"\u00f1"` | A string with the UTF-8 encoding of `ñ`. |
| `"\xf1"` | A string containing one byte with value 241. |
| `"a\nb"` | Two lines separated by a newline. |
| `` `a\nb` `` | A raw string with a literal backslash. |

Raw strings use backticks and can span lines. They cannot contain a
backtick. Carriage returns inside them are discarded.

```go
package main

import "fmt"

func main() {
	s := "piñata"
	b := []byte(s)
	b[0] = 'P'
	fmt.Println(s, string(b)) // => piñata Piñata

	r := []rune(s)
	r[2] = 'n'
	fmt.Println(string(r)) // => pinata
}
```

Editing a rune can change the encoded byte count. Use `string('A')`
for the character `"A"` and `strconv.Itoa(65)` for the digits `"65"`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Building and keeping text

Use `+` for a few pieces or `strings.Join` for an existing slice.
Repeated `s += piece` in a loop can recopy growing prefixes and take
quadratic time. A `strings.Builder` <sup>Go 1.10</sup> can reuse capacity.
Never copy a nonzero builder.

```go
package main

import (
	"fmt"
	"strings"
)

func main() {
	var b strings.Builder
	for _, word := range []string{"one", "two"} {
		b.WriteString(strings.ToUpper(word))
	}
	fmt.Println(b.String()) // => ONETWO
}
```

The standard runtime represents a string with a data pointer and byte
length. Slicing usually shares the bytes. If a small substring retains a
large buffer, `strings.Clone` <sup>Go 1.18</sup> can copy just that part.
Measure [retained memory](./35-profiling-and-tracing.md) first.

Converting between `string` and `[]byte` gives independent behavior.
Budget for a copy in either direction. The compiler may eliminate a copy
when doing so has no observable effect.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [10. Maps](./10-maps.md) ·
[Contents](./README.md#contents) ·
[12. Pointers](./12-pointers.md) →
