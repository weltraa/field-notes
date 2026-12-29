<a id="readme-top"></a>

## Designing idiomatic APIs

Suppose we publish a library for printing labels. Can a caller
create a blank label? Does reading the text allocate? Can we take
the text back when the printer finishes? A good signature answers
as many of those questions as possible.

### Starting at the call site

| Call | What the name and signature suggest |
|---|---|
| `Label::new(text)` | Construct a label. Use a fallible result if validation can fail. |
| `shelf.free()` | Read a property. Ordinary getters usually omit `get_`. |
| `label.as_str()` | Expose a cheap borrowed view. |
| `text.to_string()` | Produce an owned string while keeping the original usable. |
| `label.into_string()` | Consume the label and return a string, reusing storage when possible. |
| `labels.iter()`, `iter_mut()`, `into_iter()` | Read, edit or take the elements of an owned collection. |

Follow the [API naming conventions](https://rust-lang.github.io/api-guidelines/naming.html).
Use `UpperCamelCase` for types and traits, `snake_case` for
functions and modules, and `SCREAMING_SNAKE_CASE` for constants.
Prefer [standard conversion traits](./23-standard-traits-and-conversions.md) when the conversion
has a single obvious meaning.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Validating at construction

`label_api.rs`

```rust
mod labels {
    use std::fmt;

    #[derive(Debug, Clone, PartialEq, Eq)]
    pub struct Label(String);

    #[derive(Debug, Clone, Copy, PartialEq, Eq)]
    pub struct BlankLabel;

    impl fmt::Display for BlankLabel {
        fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
            f.write_str("a label cannot be blank")
        }
    }

    impl std::error::Error for BlankLabel {}

    impl Label {
        /// Keeps the original spelling and spacing.
        ///
        /// # Errors
        ///
        /// Returns `BlankLabel` for empty or whitespace-only text.
        pub fn new(text: impl Into<String>) -> Result<Self, BlankLabel> {
            let text = text.into();
            if text.trim().is_empty() {
                return Err(BlankLabel);
            }
            Ok(Self(text))
        }

        pub fn as_str(&self) -> &str {
            &self.0
        }

        pub fn into_string(self) -> String {
            self.0
        }
    }
}

use labels::{BlankLabel, Label};

fn main() -> Result<(), BlankLabel> {
    let label = Label::new("tea")?;
    println!("{}", label.as_str()); // => tea
    println!("{}", label.into_string()); // => tea
    assert_eq!(Label::new(" "), Err(BlankLabel));
    Ok(())
}
```

The private field keeps callers from creating an empty label.
Providing `&mut String` would let a caller clear it after validation.
Deriving `Default` would open another path to an empty value.
Consider every way into the type.

`impl Into<String>` accepts a literal or an existing string.
Passing a `String` moves its buffer. Passing `&str` copies it
even if the check then rejects it. For a parser with many invalid
inputs, validate a borrow before allocating. For a read-only
operation accept `&str` directly.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Making choices explicit

Which call is easier to review, `print(label, true, false)` or
`Job::new(count).finish(Finish::Gloss)`? Use names for choices
that could otherwise be reversed.

`print_job.rs`

```rust
use std::num::NonZeroU8;

#[derive(Debug, Default)]
enum Finish {
    #[default]
    Matte,
    Gloss,
}

#[derive(Debug)]
struct Job {
    copies: NonZeroU8,
    finish: Finish,
}

impl Job {
    fn new(copies: NonZeroU8) -> Self {
        Self {
            copies,
            finish: Finish::default(),
        }
    }

    #[must_use]
    fn finish(mut self, finish: Finish) -> Self {
        self.finish = finish;
        self
    }
}

fn main() {
    let count = NonZeroU8::new(2).expect("two is positive");
    let job = Job::new(count).finish(Finish::Gloss);
    println!("{} {:?}", job.copies, job.finish); // => 2 Gloss
}
```

Required data belongs in the constructor. Here the type rules
out zero copies. Optional settings start with useful defaults.
`#[must_use]` warns if a caller ignores the returned job.
For many interacting options use a separate builder with a
fallible `build` step. For one required value a constructor
alone often suffices.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Changing a public API

| Proposed change | What a caller might depend on |
|---|---|
| Add a field to a struct with all public fields | Existing struct literals and exhaustive patterns can break. |
| Add a variant to a public enum | A caller's exhaustive `match` can stop compiling. |
| Add a required trait method | Downstream implementations may lack it. |
| Add an `Rc` field to a previously thread-safe type | Users may rely on [`Send` and `Sync`](./35-shared-state-send-and-sync.md), even for private fields. |
| Replace a borrowed return with an owned value | The caller's types, allocation costs and lifetime assumptions change. |

If we expect new variants, mark the enum `#[non_exhaustive]`
from the first release. Callers in other crates must handle
future cases. When exhaustive matching is valuable and the
cases really are fixed, preserve that guarantee.

Keep implementation modules private and [re-export](./29-modules-and-crates.md)
the stable entry points. Decide whether other crates should
implement a public trait. A sealed trait can restrict implementations
using a supertrait in a private module.

Before publishing, run [examples as tests](./32-testing-and-documentation.md), document
failures and review [Cargo's compatibility guide](https://doc.rust-lang.org/stable/cargo/reference/semver.html).
Include a test that a rejected update leaves the old value intact
when that promise matters.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [38. Foreign function interfaces](./38-foreign-function-interfaces.md) · [Contents](./README.md#contents) · [40. Zero-cost abstractions and performance](./40-zero-cost-abstractions-and-performance.md) →
