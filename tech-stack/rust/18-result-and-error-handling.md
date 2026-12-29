<a id="readme-top"></a>

## Result and error handling

The customer left the quantity blank, typed a letter or requested
more than we have. When the caller needs to know what went wrong,
use `Result<T, E>`. `Ok(T)` carries the answer and `Err(E)`
carries the reason.

### Propagating an error

`quantity.rs`

```rust
use std::num::ParseIntError;

fn doubled(text: &str) -> Result<u64, ParseIntError> {
    let count = text.trim().parse::<u32>()?;
    Ok(u64::from(count) * 2)
}

fn main() -> Result<(), ParseIntError> {
    println!("{}", doubled(" 12 ")?); // => 24
    println!("{}", doubled("many").is_err()); // => true
    Ok(())
}
```

On success `?` gives us the inner `u32`. On failure it returns
early, converting the error with `From` when needed. It leaves
the enclosing function or closure, even from inside a loop.
`main` can return a `Result` too. An error there reports failure
to the environment.

| We need to | Use |
|---|---|
| Change a successful value | `result.map(f)` |
| Run another fallible step | `result.and_then(f)` |
| Add context or change the error type | `result.map_err(f)` |
| Recover from a specific failure | `match` on the result or `or_else` |
| Require an optional value | `option.ok_or(MyError::Missing)?` |
| Intentionally discard the reason | `result.ok()` |

A plain `Option` has no error to propagate into a `Result`.
Choose the error at the point where we know what was missing.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Describing a failure

Callers can match a variant. A person reading a log needs a
message. We can support both and keep the parser's original error.

`order_count.rs`

```rust
use std::error::Error;
use std::fmt;
use std::num::ParseIntError;

#[derive(Debug)]
enum OrderError {
    Invalid(ParseIntError),
    Short { available: u32 },
}

impl fmt::Display for OrderError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            Self::Invalid(_) => f.write_str("invalid quantity"),
            Self::Short { available } => write!(f, "only {available} left"),
        }
    }
}

impl Error for OrderError {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        match self {
            Self::Invalid(cause) => Some(cause),
            Self::Short { .. } => None,
        }
    }
}

fn order(text: &str, available: u32) -> Result<u32, OrderError> {
    let count = text.parse::<u32>().map_err(OrderError::Invalid)?;
    if count > available {
        return Err(OrderError::Short { available });
    }
    Ok(available - count)
}

fn main() {
    for input in ["two", "8", "2"] {
        match order(input, 5) {
            Ok(left) => println!("{left} remaining"),
            Err(error) => println!("{error}"),
        }
        // => invalid quantity
        // => only 5 left
        // => 3 remaining
    }
}
```

`Debug` helps a developer inspect the value. `Display` supplies
the message. `Error::source` lets a diagnostic tool follow the
cause without scraping text. Use a concrete error for a library
whose callers can recover in different ways. A small application
propagating unrelated errors to one place can use
[`Box<dyn Error>`](./24-trait-objects-and-dispatch.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Keeping absence separate

`optional_count.rs`

```rust
use std::num::ParseIntError;

fn limit(text: Option<&str>) -> Result<Option<u32>, ParseIntError> {
    text.map(str::parse).transpose()
}

fn main() -> Result<(), ParseIntError> {
    println!("{:?}", limit(None)?); // => None
    println!("{:?}", limit(Some("0"))?); // => Some(0)
    println!("{}", limit(Some("few")).is_err()); // => true
    Ok(())
}
```

`map` gives us `Option<Result<u32, _>>`. `transpose` moves the
failure case to the outside, where `?` can propagate it. Calling
`.ok()` on the parse result would make a typo look like an
omitted limit.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing when to panic

| Situation | Response |
|---|---|
| Input can be malformed | Return a `Result`. |
| A search can miss normally | Return an [`Option`](./17-option.md). |
| An internal invariant must hold | Use `assert!` or an `expect` message explaining why it should hold. |
| The caller can violate a documented precondition | Consider a checked alternative and document any panic. |

A panic can unwind the stack or abort the process. Unwinding runs
[destructors](./12-drop-and-resource-management.md) but won't undo a payment or restore a partially
updated record. Validate before committing changes.
`catch_unwind` catches only unwinding panics. See [FFI](./38-foreign-function-interfaces.md)
for the extra constraints at a language boundary.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [17. Option](./17-option.md) · [Contents](./README.md#contents) · [19. Vectors and queues](./19-vectors-and-queues.md) →
