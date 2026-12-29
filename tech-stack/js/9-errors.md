<a id="readme-top"></a>

## Errors

An *exception* interrupts the current operation. JavaScript looks for
the nearest active `catch` that can handle it, even if that means
leaving a function and returning to its caller.

### Recognizing an error

| Error | What should we check? | Example |
|---|---|---|
| `SyntaxError` | Is the source or input valid? | `JSON.parse("{")` |
| `ReferenceError` | Is the name in scope and initialized? | Reading a `let` variable too early |
| `TypeError` | Does the value support the operation? | Calling `null` as a function |
| `RangeError` | Is the value within the allowed range? | `new Array(-1)` |
| `Error` | What went wrong in the application? | `new Error("Out of stock")` |

An error object has a `name` and a `message`. Most engines also provide
a `stack` showing the calls that led to the error. Start with the
message and the first relevant line in your code.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Throwing an error

Use `throw` when the function cannot produce a valid result. Creating
an error with `new` gives us an object. Throwing it starts the search
for a handler.

Here `Number.isInteger()` <sup>ES6</sup> checks the quantity before we divide.

```javascript
function pricePerItem(total, quantity) {
  if (!Number.isInteger(quantity) || quantity <= 0) {
    throw new RangeError("Quantity must be a positive integer");
  }
  return total / quantity;
}

pricePerItem(12, 3); // 4
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Handling an error

```javascript
try {
  const price = pricePerItem(12, 0);
  console.log(price);
} catch (error) {
  if (!(error instanceof RangeError)) throw error;
  console.log(error.message); // "Quantity must be a positive integer"
} finally {
  console.log("Done");        // "Done"
}
```

- `try` runs the operation. When `pricePerItem` throws, execution
  skips the remaining statements in the block.
- `catch` receives the thrown value. Here we handle the expected
  `RangeError` and **rethrow** anything else.
- `finally` runs as we leave, even on a `return` or a `throw`. Use it
  for cleanup such as closing a file. A new `return` or `throw` inside
  `finally` can replace the original result or error.

We can use `try` with `catch`, `finally` or both.

<details>
<summary><strong>Under the hood</strong> · Does <code>finally</code> run before or after the return value is chosen?</summary>

JavaScript evaluates the expression after `return`, keeps the result
and runs `finally` before handing that result to the caller.

```javascript
function readStatus() {
  let status = "open";
  try {
    return status;
  } finally {
    status = "closed";
  }
}

readStatus(); // "open"
```

Reassigning `status` leaves the chosen string alone. A second `return`
inside `finally` would replace the pending return value.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Pitfalls

**Why did the program fail before reaching `try`?** The engine parses
the whole file before running it. A syntax error in that file prevents
the handler from running. A syntax error in data we parse at runtime
can be caught.

```javascript
function parseRecord(text) {
  try {
    return JSON.parse(text);
  } catch (error) {
    if (error instanceof SyntaxError) return null;
    throw error;
  }
}

parseRecord('{"id":7}'); // { id: 7 }
parseRecord("{");        // null
```

Here `null` also represents the valid JSON text `"null"`. If callers
need to distinguish the two cases, let the error reach them.

**Why did `catch` miss a rejected promise?** A rejection can arrive
after the `try` block has finished. Use a promise's
[`catch()` method](./10-asynchronous-code.md#chaining) <sup>ES6</sup>.
In an async function, we can also put `await` <sup>ES2017</sup>
inside the `try` block.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [8. Classes](./8-classes.md) · [Contents](./README.md#contents) · [10. Asynchronous code](./10-asynchronous-code.md) →
