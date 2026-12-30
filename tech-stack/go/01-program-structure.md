<a id='top'></a>

## Program structure

A Go executable has a package named `main`. Once all packages have been
initialized, the runtime calls `main` in that package. When `main`
returns, the program exits.

### A first program

Save this program as `main.go`. It counts the pages needed for a
nonnegative number of lines, with ten lines per page.

```go
package main

import "fmt"

func pages(lines int) int {
	const size = 10
	n := lines / size
	if lines%size != 0 {
		n++
	}
	return n
}

func main() {
	fmt.Println(pages(23)) // => 3
}
```

Integer division gives two full pages. The three remaining lines need
one more. Keeping the calculation separate from printing makes it easy to
[test](./33-testing-and-fuzzing.md) boundary cases. `pages(0)` returns
`0` and `pages(10)` returns `1`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Running a file

With the [Go toolchain](https://go.dev/dl/) installed, run these commands
in the directory containing `main.go`.

```sh
go version
gofmt -w main.go
go run main.go
go build -o pages main.go
./pages
```

Both runs print `3`. `go run` builds and runs a temporary executable.
`go build -o pages` leaves an executable for later use. On Windows,
use `pages.exe` as the output name.

Naming a file omits helpers in other files. To include the whole package
in a [module](./20-packages-and-modules.md), run `go run .` or
`go build .` from the command's directory.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Reading a source file

| Part | Meaning |
|---|---|
| `package main` | This file belongs to an executable command. |
| `import "fmt"` | Use the standard formatting package in this file. |
| `func pages(lines int) int` | Take one integer and return one integer. |
| `n := lines / size` | Declare a local variable and set its initial value. |
| `func main()` | The entry point takes no arguments and returns no values. |
| `fmt.Println` | Call an exported function that ends the line. |

A declaration at package level can refer to names declared in other
files of the same package. Imports belong to individual files. The
compiler rejects unused imports and unused local variables. A function
declared at package level can remain unused.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Blocks and line breaks

Braces enclose a **block** of statements. Use `//` for a line comment
and `/* ... */` for a comment that can span lines. Block comments
cannot nest.

Go inserts a semicolon after certain tokens at the end of a line,
including identifiers, literals, `return`, `++`, `)` and `}`. This
explains several formatting rules.

- Keep the opening brace on the same line as `func main()` or an `if`
  condition. Write `} else {` together.
- Start the return expression on the same line as `return`.
- If a call ends with `)` on its own line, put a comma after the last
  argument so the call continues onto that line.

Use `gofmt -d main.go` to preview formatting changes and `gofmt -w main.go`
to apply them. `go fmt ./...` formats packages under the current directory.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

[Contents](./README.md#contents) ·
[02. Types and zero values](./02-types-and-zero-values.md) →
