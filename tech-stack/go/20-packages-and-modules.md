<a id="readme-top"></a>

## Packages and modules

A **package** is a set of source files we compile together.
A **module** groups packages that we release and version
together. We'll move the calculation from our [first program](./1-program-structure.md)
into a package that another command can import.

### Starting a module

From a directory where we want to keep the example, run the
following commands once.

```sh
mkdir shop
cd shop
go mod init example.com/shop
mkdir -p packing cmd/ship
```

`go mod init` creates `go.mod`. The module path becomes the
prefix of the import paths we use inside the project. Choose
the real repository path for a module that others will fetch.
With Go 1.27.5 our two declarations are as follows.

```text
module example.com/shop

go 1.27.5
```

The `go` line sets the minimum required Go version and its
language version governs the module's source. It doesn't pin
every build to one exact compiler. Check `go version` when
reproducing a build.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Packages and imports

Save both files relative to `shop`. By convention, commands
can live under `cmd` and reusable code gets its own directory.

`packing/packing.go`

```go
// Package packing counts boxes for shipments of cups.
package packing

// Boxes returns the number of six-cup boxes needed for cups.
// An empty order or a negative count needs no boxes.
func Boxes(cups int) int {
	if cups <= 0 {
		return 0
	}
	return 1 + (cups-1)/6
}
```

`cmd/ship/main.go`

```go
package main

import (
	"fmt"

	"example.com/shop/packing"
)

func main() {
	fmt.Println(packing.Boxes(13)) // => 3
	fmt.Println(packing.Boxes(0))  // => 0
}
```

From `shop`, try the complete build.

```sh
go fmt ./...
go mod tidy
go vet ./...
go test ./...
go run ./cmd/ship
go doc ./packing Boxes
```

The compiler finds `example.com/shop/packing` locally. The
package name `packing` gives us the qualifier in `packing.Boxes`.
Use an import alias when two packages have the same name.

- An uppercase initial exports a package-level declaration,
  field or method. Lowercase names are private to the package.
- Files in one directory normally declare the same package.
  [External tests](./33-testing-and-fuzzing.md) can use a separate `_test` package.
- A directory under `internal` limits imports to the tree rooted
  at the parent of `internal`. Use it to share implementation
  details within a project.
- Import cycles are errors. Move a small shared type down to a
  common dependency or define an [interface](./21-api-design.md) where it's used.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Before main runs

<details>
<summary><strong>Under the hood</strong> · Which package runs first?</summary>

Go initializes imported packages before their importers, once
per package. Within a package, variables are initialized in
dependency order, choosing the earliest declared variable
that's ready. Then its `init` functions run. After the main
package finishes initialization, Go calls `main`.

Avoid relying on ordering across files. The order in which files
reach the compiler can matter. An import such as
`import _ "image/png"` runs initialization for its side effect,
in this case registering a decoder.

</details>

Prefer a constructor when setup can fail, needs configuration or
should happen once per test. An `init` function has no parameters
or results.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Managing dependencies

| Command | What it does |
|---|---|
| `go list ./...` | List packages below the current directory in the module. |
| `go list -m all` | Inspect the selected modules and versions. |
| `go get example.com/lib@v1.2.3` | Request a dependency version. Replace the example path with a real one. |
| `go mod tidy -diff` | Check which requirements and checksums would change. |
| `go mod tidy` | Add missing requirements and remove unused ones, considering tests too. |
| `go mod why -m example.com/lib` | Trace a dependency back to a package that needs it. |

`go.mod` records requirements. The [module graph](https://go.dev/ref/mod#minimal-version-selection)
normally selects the highest required version for each module
path. `go.sum` records dependency checksums. It can be absent
in this standard-library-only example.

Keep both files with the source when present. For a breaking
major release starting at v2, a module path normally gains a
suffix such as `/v2`. A `go.work` file can make several local
modules available together. Check with `GOWORK=off go test ./...`
in each module too, so a local workspace can't hide a missing
dependency.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [19. Panic and recover](./19-panic-and-recover.md) · [Contents](./README.md#contents) · [21. API design](./21-api-design.md) →
