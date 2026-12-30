<a id='top'></a>

## Packages and modules

A **package** groups source files compiled together. A **module**
<sup>Go 1.11</sup> groups packages released and versioned together.
Its path forms the prefix of the import paths within the module.

### Starting a module

Start in a fresh directory. Use the repository path for a module that
others will fetch. The following example works locally.

```sh
mkdir report
cd report
go mod init example.com/report
mkdir -p pages cmd/count
```

With Go 1.27.5, `go mod init` creates this `go.mod`.

```text
module example.com/report

go 1.27.5
```

The `go` directive sets the minimum required toolchain version
<sup>Go 1.21</sup>. Its major and minor numbers determine which language
features the module can use. A newer compiler can build the module too.
Check `go version` to reproduce a build.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Packages and imports

A library can expose a calculation independently of the command that
prints its result. By convention, commands live under `cmd/` and each
library package has its own directory. Save these files relative to
`report`.

**`pages/pages.go`**

```go
// Package pages counts pages of ten lines each.
package pages

// Count returns the pages needed for lines, including a partial page.
// It returns zero for nonpositive input.
func Count(lines int) int {
	if lines <= 0 {
		return 0
	}
	return 1 + (lines-1)/10
}
```

**`cmd/count/main.go`**

```go
package main

import (
	"fmt"

	"example.com/report/pages"
)

func main() {
	fmt.Println(pages.Count(23)) // => 3
	fmt.Println(pages.Count(0))  // => 0
}
```

Run these commands from `report`. Keep this module for the
[tests and fuzzing examples](./33-testing-and-fuzzing.md).

```sh
go fmt ./...
go mod tidy
go vet ./...
go test ./...
go run ./cmd/count
go doc ./pages Count
```

- The import path locates the package. Its name supplies the qualifier
  in `pages.Count`. Use a local alias if two imports share a name.
- An uppercase initial exports a package-level identifier, field or
  method. Other names stay private to the package.
- Files in one directory normally declare the same package. External
  tests can use a separate package with the `_test` suffix.
- A directory named `internal` limits imports to the tree rooted at its
  parent. Use it to share implementation details within a project.
- Import cycles are invalid. Move a shared type into a common dependency
  or define an [interface](./21-api-design.md) in the consuming package.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Before main runs

Go initializes each imported package once, before its importers. Within
a package, it initializes variables in dependency order, choosing the
earliest declared one that is ready. Its `init` functions run next.
After the main package finishes initialization, Go calls `main`.

Avoid relying on order across files. The order in which the compiler
receives them can matter. A blank import such as `import _ "image/png"`
runs initialization for its side effect, here registering a decoder.

An `init` function has no parameters or results. Prefer a constructor
when setup can fail, requires configuration or should run once per test.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Managing dependencies

| Command | Purpose |
|---|---|
| `go list ./...` | List packages below the current directory. |
| `go list -m all` | Show selected modules and versions. |
| `go get example.com/lib@v1.2.3` | Request a specific dependency version. |
| `go mod why -m example.com/lib` | Trace the need for a module. |
| `go mod tidy -diff` <sup>Go 1.23</sup> | Preview dependency changes. |
| `go mod tidy` | Reconcile requirements and checksums, including tests. |

Replace `example.com/lib` with a real dependency. `go.mod` records
requirements. [Minimal version selection][mvs] normally picks the highest
required version for each module path. `go.sum` records checksums and can
be absent when only the standard library is needed. Keep both files with
the source when present.

A breaking major release normally adds a path suffix such as `/v2`.
A `go.work` file <sup>Go 1.18</sup> lets several local modules participate
in one build. Run `GOWORK=off go test ./...` in each module as well so a
local workspace cannot hide a missing dependency.

[mvs]: https://go.dev/ref/mod#minimal-version-selection

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [19. Panic and recover](./19-panic-and-recover.md) ·
[Contents](./README.md#contents) ·
[21. API design](./21-api-design.md) →
