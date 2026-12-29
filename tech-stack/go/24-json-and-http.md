<a id="readme-top"></a>

## JSON and HTTP

A customer sends an order as JSON. We need to turn it into
Go values, check the quantity and send back a response. We
can try all three steps locally with the standard library.

### Mapping fields to JSON

The stable [encoding/json/v2](https://go.dev/doc/go1.27)
package reads and writes JSON. Use exported struct fields and
tags to choose the names that appear on the wire.

`encode.go`

```go
package main

import (
	"encoding/json/v2"
	"fmt"
)

type Order struct {
	Drink string `json:"drink"`
	Cups  int    `json:"cups"`
	Note  string `json:"note,omitzero"`
}

func main() {
	order := Order{Drink: "tea", Cups: 2}
	data, err := json.Marshal(order)
	if err != nil {
		fmt.Println(err)
		return
	}
	fmt.Println(string(data)) // => {"drink":"tea","cups":2}
}
```

| Choice | What it does in `encoding/json/v2` |
|---|---|
| `json:"-"` | Ignore a field. |
| `omitzero` | Omit a Go zero value or a value whose `IsZero` method reports true. |
| `omitempty` | Omit a value that encodes as JSON null, an empty string, object or array. A numeric zero stays. |
| `*int` | A nil pointer encodes as null. Use `new(0)` for an explicit zero. |
| `json.RejectUnknownMembers(true)` | Reject input names with no matching field. By default they're ignored. |

By default v2 matches field names case-sensitively and rejects
duplicate names and invalid UTF-8. A nil `[]string` encodes as
`[]` and a nil map as `{}`. The `encoding/json` package has
different defaults. Choose the behavior the client expects.
Don't rely on JSON object member order when comparing messages.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Checking an HTTP request

We'll accept a single JSON value with a cup count between one
and twelve. `httptest` lets us call the handler directly.

`handler.go`

```go
package main

import (
	"encoding/json/v2"
	"fmt"
	"net/http"
	"net/http/httptest"
	"strings"
)

func place(w http.ResponseWriter, r *http.Request) {
	var order struct {
		Cups int `json:"cups"`
	}
	body := http.MaxBytesReader(w, r.Body, 1024)
	err := json.UnmarshalRead(body, &order, json.RejectUnknownMembers(true))
	if err != nil || order.Cups < 1 || order.Cups > 12 {
		http.Error(w, "invalid order", http.StatusBadRequest)
		return
	}
	w.WriteHeader(http.StatusNoContent)
}

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("POST /orders", place)
	for _, data := range []string{`{"cups":2}`, `{"cups":0}`, `{"cup":1}`} {
		req := httptest.NewRequest(http.MethodPost, "/orders", strings.NewReader(data))
		rec := httptest.NewRecorder()
		mux.ServeHTTP(rec, req)
		fmt.Println(rec.Code)
		// => 204
		// => 400
		// => 400
	}
}
```

`UnmarshalRead` consumes one JSON value and checks for extra
input. Pass a pointer so the decoder can fill the struct.
The size limit bounds the request we accept. Decoding doesn't
tell us whether the shop can fill the order. Check those rules
separately. A fresh struct per request avoids reusing old fields.

Set response headers before `WriteHeader` or the first write.
For a small JSON response, `Marshal` first so we can handle
encoding errors before committing a status. `json.MarshalWrite`
can write straight to a stream, but a failure may leave partial
output.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Sending a request

| Step | What to check |
|---|---|
| Prepare | Reuse an `http.Client`. Set a suitable timeout. Pass the caller's [context](./28-context-and-cancellation.md) to `http.NewRequestWithContext`. |
| Send | Check the error from `client.Do(req)` before using the response. |
| Inspect | A 404 or 500 is still an HTTP response. Check `resp.StatusCode`. |
| Finish | Close `resp.Body` on every successful `Do` call. For ordinary bounded bodies, reading to EOF before closing can allow connection reuse. |

A server can run handlers concurrently. Use `r.Context()` for
work tied to the request. Keep request data local and [protect](./30-synchronization.md)
shared mutable state. Finish writing before the handler returns.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [23. Files and streams](./23-files-and-streams.md) · [Contents](./README.md#contents) · [25. Goroutines](./25-goroutines.md) →
