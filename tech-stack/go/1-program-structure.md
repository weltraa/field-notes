<a id="readme-top"></a>

## Program structure

A tea shop packs six cups in a box. How many boxes do we need
for thirteen cups? We'll let one function do the counting and
another print the answer.

### A first program

Save the following file as `packing.go`. All we need for this
example is the [Go toolchain](https://go.dev/dl/).

`packing.go`

```go
package main

import "fmt"

func boxes(cups int) int {
	const size = 6
	full := cups / size
	if cups%size != 0 {
		full++
	}
	return full
}

func main() {
	fmt.Println(boxes(13)) // => 3
}
```

`13 / 6` gives us two full boxes. The remainder, `13 % 6`, is
one cup. We set aside one more box for it. Try changing the order
to `12` or `0`. An exact fit leaves no remainder.

`boxes` expects a nonnegative count. Keeping the calculation
separate from the output lets us [test](./33-testing-and-fuzzing.md) those three cases
without reading anything from the terminal.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Running a file

Open a terminal in the directory that contains `packing.go`.

```sh
go version
gofmt -w packing.go
go run packing.go
go build -o packing packing.go
./packing
```

Both runs print `3`. `go run` builds a temporary executable and
runs it. `go build -o packing` leaves a program we can run again.
On Windows, use `packing.exe` for the output name.

**What if we have several files?** In a [module](./20-packages-and-modules.md), run
`go run .` or `go build .` from the command's directory. Naming
just one file leaves out helpers declared in its neighbors.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading a source file

| Part | What it tells us |
|---|---|
| `package main` | This file belongs to an executable command. |
| `import "fmt"` | This file uses the standard formatting package. |
| `func boxes(cups int) int` | We give `boxes` an integer and get an integer back. |
| `full := cups / size` | Declare a local variable and give it its first value. |
| `func main()` | After initialization, execution starts here. There are no parameters or results. |
| `fmt.Println` | Call the exported function `Println` in `fmt`. It ends the line for us. |

Declarations at package level can refer to one another across
source files. Imports are local to each file. Remove unused
imports and local variables if the compiler points them out.
An unused function at package level is fine.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Blocks and line breaks

Braces group statements into a **block**. Keep the opening
brace on the line with the condition. Write `} else {` together
too. Use `//` for a line comment or `/* ... */` to span lines.
Block comments don't nest.

<details>
<summary><strong>Under the hood</strong> · Why does moving a brace matter?</summary>

Go inserts a semicolon after certain tokens at the end of a line,
including names, literals, `return`, `++`, `)` and `}`. A newline
after `func main()` would end the declaration too early. A line
break immediately after `return` can separate it from its result.

When a call spans several lines with `)` on its own line, put a
comma after the last argument. The comma lets the call continue.

</details>

Let `gofmt` handle indentation, spacing and alignment. Use
`gofmt -d packing.go` to see the changes first or `go fmt ./...`
to format the packages under the current directory.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

[Contents](./README.md#contents) · [2. Types and zero values](./2-types-and-zero-values.md) →
