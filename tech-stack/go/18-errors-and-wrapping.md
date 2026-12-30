<a id='top'></a>

## Errors and wrapping

An **error** describes a failure as a value. The predeclared
[interface](./15-interfaces-and-method-sets.md#nil-interfaces) `error`
has one method, `Error() string`. By convention, a function returns its
error last and uses `nil` for success.

### Returning an error

Check `err != nil` before using a result. Some operations, such as
[`Read`](./23-files-and-streams.md), explicitly allow partial results.
Here a malformed number and a number outside the allowed range give
callers different errors.

```go
package main

import (
	"errors"
	"fmt"
	"strconv"
)

var ErrMonth = errors.New("month out of range")

func month(text string) (int, error) {
	n, err := strconv.Atoi(text)
	if err != nil {
		return 0, fmt.Errorf("parse month %q: %w", text, err)
	}
	if n < 1 || n > 12 {
		return 0, ErrMonth
	}
	return n, nil
}

func main() {
	n, err := month("6")
	fmt.Println(n, err) // => 6 <nil>

	_, err = month("14")
	fmt.Println(errors.Is(err, ErrMonth)) // => true

	_, err = month("six")
	if e, ok := errors.AsType[*strconv.NumError](err); ok {
		fmt.Println(e.Num, errors.Is(e, strconv.ErrSyntax))
		// => six true
	}
}
```

`ErrMonth` is a **sentinel**, a shared error value that callers recognize.
Each `errors.New` call creates a distinct error even for identical text.
Use an error type when callers need fields such as the invalid number.
Avoid matching error strings.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Adding context

After checking for failure, use `fmt.Errorf` with `%w` <sup>Go 1.13</sup>
to wrap the original error. A wrapper adds context while preserving the
original error for matching. `%v` includes only its text.

| Operation | Purpose |
|---|---|
| `errors.Is(err, target)` <sup>Go 1.13</sup> | Match a known error. |
| `errors.AsType[E](err)` <sup>Go 1.26</sup> | Return a match and a Boolean. |
| `errors.As(err, &e)` <sup>Go 1.13</sup> | Store a match in `e`. |

`AsType` requires `E` to implement `error`. A miss returns the zero
value of `E` and `false`. With `var e *strconv.NumError`, `errors.As`
takes `&e` and reports whether it found a match. Its target can also
point to an interface that does not implement `error`.

Wrapping `strconv.Atoi` failures exposes `*strconv.NumError` to callers.
If the parser is an implementation detail, translate the failure into
a documented [API error](./21-api-design.md). Keep messages lowercase
and usually omit final punctuation. Report the error where someone can
act on it to avoid logging the same failure at every layer.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Keeping more than one failure

Use `errors.Join` <sup>Go 1.20</sup> for independent failures or when
cleanup also fails. It skips nil errors and returns nil if none remain.
For dependent steps, stop at the first failure.

```go
package main

import (
	"errors"
	"fmt"
)

func main() {
	x := errors.New("missing x")
	y := errors.New("missing y")
	err := errors.Join(x, nil, y)

	fmt.Println(errors.Is(err, x), errors.Is(err, y)) // => true true
	fmt.Println(errors.Join(nil, nil) == nil)         // => true
}
```

A wrapper can expose `Unwrap() error` for one cause or `Unwrap() []error`
for several. Multiple `%w` verbs in `fmt.Errorf` <sup>Go 1.20</sup> also
produce a wrapper with several causes.

`Is`, `As` and `AsType` check the outer error first and visit each subtree
depth-first. The first match wins. A miss can visit the entire tree.
Error types can customize matching with `Is` or `As` methods.
`errors.Unwrap` follows only `Unwrap() error`, so a loop using it would
miss the children of `errors.Join`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [17. Iterators and algorithms](./17-iterators-and-algorithms.md) ·
[Contents](./README.md#contents) ·
[19. Panic and recover](./19-panic-and-recover.md) →
