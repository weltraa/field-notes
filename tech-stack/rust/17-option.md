<a id="readme-top"></a>

## Option

A shelf may have no price yet. Zero is a valid price for a free
sample. `Option<u32>` gives these two cases different values,
`None` and `Some(0)`.

### Asking for a value

`price.rs`

```rust
fn price(prices: &[u32], index: usize) -> Option<u32> {
    prices.get(index).copied()
}

fn main() {
    let prices = [125, 0];
    println!("{:?}", price(&prices, 1)); // => Some(0)
    println!("{:?}", price(&prices, 2)); // => None
}
```

`Option<T>` is an [enum](./16-enums-and-pattern-matching.md) with two variants. `get` returns
`Option<&u32>`. `copied` gives the caller a small independent
number. With a large record we could keep the reference.

| We have `value: Option<T>` | What do we want? |
|---|---|
| `value.is_some()` or `value.is_none()` | Just check for a value. |
| `value.as_ref()` | Borrow it as `Option<&T>`. |
| `value.as_mut()` | Edit it through `Option<&mut T>`. |
| `value.as_deref()` | Borrow through a pointer. `Option<String>` gives `Option<&str>`. |
| `value.take()` | Move it out and leave `None`. |
| `value.get_or_insert_with(make)` | Fill an empty slot once and borrow its contents mutably. |

<details>
<summary><strong>Under the hood</strong> · Does the extra case need another byte?</summary>

Zero can't be a valid `NonZeroU32`. Rust
[guarantees](https://doc.rust-lang.org/stable/std/option/index.html#representation)
that `Option<NonZeroU32>` has the same size and alignment as
`NonZeroU32`. The same optimization applies to `Option<&u32>`
and `&u32`. Don't generalize it to every enum or an ordinary
integer that already uses every bit pattern.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Combining optional steps

`initial.rs`

```rust
fn initial(line: &str) -> Option<char> {
    let name = line.strip_prefix("Name: ")?;
    name.trim().chars().next()
}

fn main() {
    let letter = initial("Name: mint").map(|c| c.to_ascii_uppercase());
    println!("{}", letter.unwrap_or('?')); // => M
    println!("{:?}", initial("Name:   ")); // => None
    println!("{:?}", initial("Price: 5")); // => None
}
```

`?` extracts the value of `Some`. On `None` it returns `None`
from `initial`. Here an absent label and an empty label have the
same meaning to our caller.

| Method | What happens on `Some(x)`? | On `None` |
|---|---|---|
| `map(f)` | Wrap `f(x)` in `Some`. | `None` |
| `and_then(f)` | Return the `Option` produced by `f(x)` directly. | `None` |
| `filter(test)` | Keep `x` if the test on `&x` passes. | `None` |
| `unwrap_or_else(make)` | Return `x`. | Call `make()`. |
| `ok_or_else(error)` | Return `Ok(x)`. | Return `Err(error())`. |

Use `and_then` for another operation that might find nothing.
Using `map` with such a function gives a nested `Option<Option<U>>`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Borrowing before a fallback

`guest.rs`

```rust
fn main() {
    let customer = Some(String::from("Ada"));
    let greeting = customer.as_deref().unwrap_or("Guest");
    println!("Hello, {greeting}"); // => Hello, Ada
    println!("{}", customer.is_some()); // => true
}
```

`unwrap_or(default)` evaluates its argument on both paths. That's
fine for a literal. Use `unwrap_or_else` to defer an allocation
or a lookup. `unwrap` panics on `None`. If absence is an error
the caller can handle, convert it to a [`Result`](./18-result-and-error-handling.md) instead.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [16. Enums and pattern matching](./16-enums-and-pattern-matching.md) · [Contents](./README.md#contents) · [18. Result and error handling](./18-result-and-error-handling.md) →
