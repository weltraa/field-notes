<a id="readme-top"></a>

## Errors and wrapping

An **error** is a value that explains why an operation failed.
The caller can add context, try another input or report the
problem at the point where someone can act on it.

### Returning an error

The shop sells whole cups in batches of up to twelve. A bad
number and an oversized batch call for different messages.

`batch.go`

```go
package main

import (
	"errors"
	"fmt"
	"strconv"
)

var ErrBatchSize = errors.New("batch size out of range")

func batch(text string) (int, error) {
	n, err := strconv.Atoi(text)
	if err != nil {
		return 0, fmt.Errorf("parse batch %q: %w", text, err)
	}
	if n < 1 || n > 12 {
		return 0, ErrBatchSize
	}
	return n, nil
}

func main() {
	n, err := batch("6")
	fmt.Println(n, err) // => 6 <nil>

	_, err = batch("14")
	fmt.Println(errors.Is(err, ErrBatchSize)) // => true

	_, err = batch("six")
	if e, ok := errors.AsType[*strconv.NumError](err); ok {
		fmt.Println(e.Num, errors.Is(e, strconv.ErrSyntax)) // => six true
	}
}
```

`error` is an [interface](./15-interfaces-and-method-sets.md#nil-interfaces) with one method,
`Error() string`. By convention it is the last result and
`nil` means success. Handle `err != nil` first. Only use a
partial result if the contract allows it, as for [Read](./23-files-and-streams.md).

Keep error messages short, usually lowercase and without final
punctuation. A caller can add what it was trying to do. Logging
at every level and returning the error often prints one failure
several times.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Adding context

| Question | Operation |
|---|---|
| Is there an error? | `err != nil` |
| Does it match a known error even after wrapping? | `errors.Is(err, ErrBatchSize)` |
| Can we read fields of a particular error type? | `e, ok := errors.AsType[*strconv.NumError](err)` |
| How do we fill an existing variable? | `var e *strconv.NumError` followed by `errors.As(err, &e)` |
| How do we keep the original error available? | `fmt.Errorf("read order: %w", err)` after checking for failure |
| How do we include only its text? | Use `%v`. Callers lose the match through this layer. |

`ErrBatchSize` is a **sentinel**. Each call to `errors.New`
creates a distinct error even for identical strings. Define
one shared value for a condition that callers can recognize.
Define a type when callers need details like the line or field
that failed. Avoid matching error text.

**Should we always wrap?** A caller of `batch` can now rely
on finding `*strconv.NumError`. If a parser is an implementation
detail we may replace, consider translating the failure into a
documented error of our own. See [API design](./21-api-design.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Keeping more than one failure

`checks.go`

```go
package main

import (
	"errors"
	"fmt"
)

func main() {
	missing := errors.New("missing address")
	unpaid := errors.New("unpaid order")
	err := errors.Join(missing, nil, unpaid)
	fmt.Println(errors.Is(err, missing), errors.Is(err, unpaid)) // => true true
	fmt.Println(errors.Join(nil, nil) == nil)                    // => true
}
```

Use `errors.Join` when independent checks fail or when a
[cleanup](./23-files-and-streams.md#writing-and-flushing) also fails. It skips nil
errors and returns nil if none remain. For a sequence where
later steps require earlier results, stop at the first failure.

<details>
<summary><strong>Under the hood</strong> · How does a match travel through a wrapper?</summary>

A wrapper can expose `Unwrap() error` for one cause or
`Unwrap() []error` for several. `Is` and `AsType` examine the
outer error first, then each subtree in depth-first order.
The first matching type wins. A miss can visit the entire tree.
Types can customize matching with `Is` or `As` methods.

`errors.Unwrap` follows only the single-error method. A loop
calling it would miss the children of `errors.Join`.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [17. Iterators and algorithms](./17-iterators-and-algorithms.md) · [Contents](./README.md#contents) · [19. Panic and recover](./19-panic-and-recover.md) →
