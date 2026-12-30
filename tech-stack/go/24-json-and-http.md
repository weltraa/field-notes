<a id='top'></a>

## JSON and HTTP

An HTTP handler reads a request, checks its contents and writes a response.
For JSON, the field names, omitted values and accepted inputs form part of
the [API](./21-api-design.md).

### Mapping fields to JSON

[`encoding/json/v2`](https://pkg.go.dev/encoding/json/v2) <sup>Go 1.27</sup>
maps exported struct fields to JSON object members. A field tag can change
the name or specify when to omit the field.

```go
package main

import (
	"encoding/json/v2"
	"fmt"
)

type Point struct {
	X int `json:"x,omitempty"`
	Y int `json:"y,omitzero"`
}

func main() {
	data, err := json.Marshal(&Point{})
	if err != nil {
		fmt.Println(err)
		return
	}
	fmt.Println(string(data)) // => {"x":0}
}
```

| Tag or field | Effect in v2 |
|---|---|
| `json:"-"` | Ignore the field when encoding and decoding. |
| `omitzero` | Omit a Go zero value. Use `IsZero() bool` if defined. |
| `omitempty` | Omit JSON `null`, `""`, `{}` or `[]`. Keep `0` and `false`. |
| `*int` | `nil` gives `null`. `new(0)` <sup>Go 1.26</sup> gives `0`. |

`json.Marshal` returns bytes. `json.Unmarshal(data, &dst)` fills a value.
By default, v2 matches names case-sensitively, ignores unknown fields
and rejects duplicate names and invalid UTF-8. A nil `[]string` encodes
as `[]` and a nil map as `{}`. The older `encoding/json` API has different
defaults. Compare objects by their members, regardless of order.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Checking an HTTP request

A `ServeMux` pattern can match the method and path <sup>Go 1.22</sup>.
`httptest.NewRequest` <sup>Go 1.7</sup> and `httptest.NewRecorder` let us
test the handler without opening a socket.

```go
package main

import (
	"encoding/json/v2"
	"fmt"
	"net/http"
	"net/http/httptest"
	"strings"
)

func check(w http.ResponseWriter, r *http.Request) {
	var page struct {
		Size int `json:"size"`
	}
	body := http.MaxBytesReader(w, r.Body, 1024)
	strict := json.RejectUnknownMembers(true)
	err := json.UnmarshalRead(body, &page, strict)
	if err != nil || page.Size < 1 || page.Size > 100 {
		http.Error(w, "invalid page", http.StatusBadRequest)
		return
	}
	w.WriteHeader(http.StatusNoContent)
}

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("POST /page", check)
	inputs := []string{`{"size":5}`, `{"size":0}`, `{"size":5,"x":1}`}
	for _, data := range inputs {
		body := strings.NewReader(data)
		req := httptest.NewRequest("POST", "/page", body)
		rec := httptest.NewRecorder()
		mux.ServeHTTP(rec, req)
		fmt.Println(rec.Code)
	}
	// => 204
	// => 400
	// => 400
}
```

`MaxBytesReader` limits the body to 1,024 bytes. `UnmarshalRead` requires
exactly one JSON value, allowing surrounding whitespace. Rejecting unknown
members catches unexpected fields. A separate range check rejects a valid
JSON number outside the accepted limits. A fresh struct for each call
keeps missing fields from retaining old values.

Set headers before `WriteHeader` or the first write. For a small response,
marshal before committing a status so an encoding error can still change
the response. `json.MarshalWrite` streams to a writer and can leave partial
output on failure.

Handlers can run concurrently. [Protect](./30-synchronization.md) shared
state and pass `r.Context()` <sup>Go 1.7</sup> to request-scoped work.
Finish using the response writer before returning.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Sending a request

1. Reuse an `http.Client`. Set a timeout that covers reading the body.
   Pass the caller's [context](./28-context-and-cancellation.md) to
   `http.NewRequestWithContext` <sup>Go 1.13</sup> and check its error.
2. Call `resp, err := client.Do(req)`. Check `err` before using `resp`.
   On success, arrange to close `resp.Body` on every return path.
3. Inspect `resp.StatusCode`. A 404 or 500 can arrive with a nil error.
4. For bounded bodies, reading to EOF before closing helps the transport
   reuse the connection. Limit how much untrusted data you read.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [23. Files and streams](./23-files-and-streams.md) ·
[Contents](./README.md#contents) ·
[25. Goroutines](./25-goroutines.md) →
