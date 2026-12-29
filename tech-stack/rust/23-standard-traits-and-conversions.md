<a id="readme-top"></a>

## Standard traits and conversions

A customer sees `"B12"`. Our program sees a shelf code.
Standard traits let the code work with formatting, parsing and
collections through the same operations as a built-in type.

### Choosing a trait

| Trait | What does it let us do? |
|---|---|
| `Debug` | Inspect a value with `{:?}`. |
| `Display` | Show it to a user with `{}` and get `to_string()`. |
| `Default` | Ask for a sensible starting value. |
| `PartialEq`, `Eq` | Test equality and, with `Eq`, promise an equivalence relation. |
| `PartialOrd`, `Ord` | Compare values, with `Ord` promising a total order. |
| `Hash` | Feed a representation to a hasher for use as a key. |
| `Clone`, `Copy` | Control [explicit and implicit duplication](./9-ownership-and-move-semantics.md). |

Derive the traits whose field-by-field behavior matches the
meaning of the type. `#[derive(PartialEq, Eq, Hash)]` keeps
equality and hashing in agreement. Derived struct ordering compares
fields in declaration order. Moving a field can change sorting.

**Why doesn't `f64` implement `Eq`?** NaN isn't equal to itself.
If we need it as a key, first decide how to treat NaNs and signed
zero and use consistent equality, ordering and hashing rules.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Converting an owned value

`portions_limit.rs`

```rust
#[derive(Debug, PartialEq, Eq)]
struct Portions(u8);

impl TryFrom<u8> for Portions {
    type Error = &'static str;

    fn try_from(count: u8) -> Result<Self, Self::Error> {
        match count {
            1..=6 => Ok(Self(count)),
            _ => Err("choose one to six portions"),
        }
    }
}

impl From<Portions> for u8 {
    fn from(portions: Portions) -> Self {
        portions.0
    }
}

fn main() -> Result<(), &'static str> {
    let size: Portions = 4_u8.try_into()?;
    let count: u8 = size.into();
    println!("{count}"); // => 4
    println!("{}", Portions::try_from(7).is_err()); // => true
    Ok(())
}
```

Implement `From<Source> for Destination` for an obvious, infallible,
value-preserving conversion. `Into` then comes for free.
`TryFrom` supplies `TryInto` for fallible conversions.
Explicit destination names such as `u8::from(size)` help when
type inference doesn't have enough context.

A library can use a [specific error type](./18-result-and-error-handling.md#describing-a-failure)
when callers need to inspect the reason for rejection.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading and printing a value

`shelf_code.rs`

```rust
use std::fmt;
use std::num::ParseIntError;
use std::str::FromStr;

struct Shelf(u16);

impl FromStr for Shelf {
    type Err = ParseIntError;

    fn from_str(text: &str) -> Result<Self, Self::Err> {
        text.strip_prefix('B').unwrap_or(text).parse().map(Self)
    }
}

impl fmt::Display for Shelf {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "B{}", self.0)
    }
}

fn main() -> Result<(), ParseIntError> {
    let shelf = "12".parse::<Shelf>()?;
    println!("{shelf}"); // => B12
    Ok(())
}
```

Here both `"12"` and `"B12"` parse, and printing chooses one
spelling. Document whether displayed text can be parsed again.
`FromStr` can't tie a borrowed output to the lifetime of the
input string. Use a [borrowing constructor](./11-lifetimes.md) for a view.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Offering a borrowed view

| Bound | Reason to use it |
|---|---|
| `AsRef<Path>` | Accept several inputs with a cheap view as a path. |
| `AsMut<[u8]>` | Accept buffers offering a mutable slice. |
| `Borrow<str>` | Support lookup through an equivalent borrowed key. |
| `Deref<Target = T>` | Give a smart pointer access to its target's methods. |

`Borrow` requires corresponding equality, ordering and hashing
behavior. A case-insensitive key shouldn't implement `Borrow<str>`
when ordinary `str` compares case-sensitively. `AsRef<str>` can
still expose its spelling. For a function that just reads text,
start with `&str`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [22. Traits and bounds](./22-traits-and-bounds.md) · [Contents](./README.md#contents) · [24. Trait objects and dispatch](./24-trait-objects-and-dispatch.md) →
