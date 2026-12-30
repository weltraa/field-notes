<a id='top'></a>

## Errors

An **exception** interrupts the current operation. JavaScript looks
for the nearest active `catch`, returning through callers if necessary.

### Recognizing an error

An `Error` object has a `name` and a `message`. Most engines also provide
a `stack`. Start with the message and the first relevant call in your code.

| Error | What to check | Example |
|---|---|---|
| `SyntaxError` | Is the syntax valid? | `JSON.parse("{")` |
| `ReferenceError` | Is the name available? | Reading `let` too early |
| `TypeError` | Does the value support the operation? | Calling `null` |
| `RangeError` | Is the value in range? | `new Array(-1)` |
| `Error` | Did an application rule fail? | `new Error("Missing ID")` |

A syntax error in the file itself prevents execution. A `try` block can
catch a syntax error raised at runtime, such as malformed
[JSON](./17-standard-built-ins.md#json).

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Throwing an error

Creating an error object records a problem. The `throw` statement
starts the search for a handler. Throw an `Error` or one of its
subclasses so callers can identify the failure.

```js
function requireIndex(index) {
  if (!Number.isInteger(index) || index < 0) {
    throw new RangeError("Expected a nonnegative integer");
  }
  return index;
}

requireIndex(3); // 3
```

Keep the expression on the same line as `throw`. A line break directly
after the keyword is a syntax error.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Handling an error

Use `try` with `catch`, `finally` or both. When an operation throws, the
remaining statements in the `try` block are skipped. Handle only the
failures you expect and rethrow the rest.

```js
function parse(text) {
  try {
    return { ok: true, value: JSON.parse(text) };
  } catch (error) {
    if (!(error instanceof SyntaxError)) throw error;
    return { ok: false, message: error.message };
  }
}

parse("null"); // { ok: true, value: null }
parse("{").ok; // false
```

A separate status preserves the distinction between valid JSON `null`
and a failed parse.

**Cleanup.** A `finally` block runs before control leaves the statement,
even on `return` or `throw`. JavaScript evaluates the return expression
first. A `return` or `throw` inside `finally` can replace the pending
result or error.

**Rejected promises.** A synchronous `try` cannot catch a later
rejection. Attach `.catch()` or use
[`await` inside `try`](./15-asynchronous-code.md#async-and-await).

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [13. Classes](./13-classes.md) ·
[Contents](./README.md#contents) ·
[15. Asynchronous code](./15-asynchronous-code.md) →
