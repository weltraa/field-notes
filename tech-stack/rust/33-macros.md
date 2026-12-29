<a id="readme-top"></a>

## Macros

`println!` accepts a format string followed by a varying number
of expressions. A **macro** can recognize a pattern in the source
and produce Rust code for it.

### Choosing between a function and a macro

| Tool | What can it do? |
|---|---|
| Function or [generic function](./21-generics.md) | Operate on typed values with a normal call signature. |
| `macro_rules!` | Match token patterns and expand them into code. |
| Function-like procedural macro | Receive a token stream in a call such as `tokens!(...)`. |
| Derive macro | Generate extra items for a struct, enum or union, as in `#[derive(Debug)]`. |
| Attribute macro | Receive attribute arguments and an item, then replace the item with generated items. |

Start with a function for an ordinary calculation. A macro earns
its place when we need new syntax, a variable argument list or
generated declarations.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Repeating a pattern

We'd like to write several labels and quantities in the same form
they appear on a receipt.

`items.rs`

```rust
macro_rules! items {
    ($($name:literal => $count:expr),+ $(,)?) => {
        [$(($name, $count)),+]
    };
}

fn main() {
    let extra = 1;
    let order = items!("tea" => 2, "mint" => 1 + extra,);
    println!("{order:?}"); // => [("tea", 2), ("mint", 2)]
}
```

| Piece | Meaning |
|---|---|
| `$name:literal` | Bind one literal to `$name`. |
| `$count:expr` | Bind a Rust expression, including `1 + extra`. |
| `$(...),+` | Match or emit one or more repetitions separated by commas. |
| `$(,)?` | Allow one optional trailing comma. |
| `[$(($name, $count)),+]` | Produce an array with one tuple per pair. |

Use `ident` for an identifier, `ty` for a type, `pat` for a
pattern and `tt` for one token tree. Macro arms are tried in order.
Put specific forms before a broad catch-all.

<details>
<summary><strong>Under the hood</strong> · How often does an argument run?</summary>

Expansion happens at compile time. Each emitted occurrence of
`$count` can evaluate the caller's expression at runtime. Using
it twice could pop two values from a queue. Bind the expression
to a temporary once if the generated code needs it twice.

Declarative macros have mixed-site hygiene. Local names created
inside an expansion don't normally capture the caller's locals.
For an exported macro use `$crate` to reach a helper in the
defining crate. The helper must still be visible to the caller.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Expanding tokens in another crate

A procedural macro lives in a `proc-macro` library and runs
during compilation. Here we count top-level token trees, with a
parenthesized group counting as one. Create the following files.

`tokens/Cargo.toml`

```toml
[workspace]
members = ["counter", "app"]
resolver = "3"
```

`tokens/counter/Cargo.toml`

```toml
[package]
name = "counter"
version = "0.1.0"
edition = "2024"

[lib]
proc-macro = true
```

`tokens/counter/src/lib.rs`

```rust
use proc_macro::{Literal, TokenStream, TokenTree};

#[proc_macro]
pub fn token_count(input: TokenStream) -> TokenStream {
    let count = input.into_iter().count();
    TokenTree::Literal(Literal::usize_suffixed(count)).into()
}
```

`tokens/app/Cargo.toml`

```toml
[package]
name = "app"
version = "0.1.0"
edition = "2024"

[dependencies]
counter = { path = "../counter" }
```

`tokens/app/src/main.rs`

```rust
use counter::token_count;

fn main() {
    let n = token_count!(tea + (mint + milk));
    println!("{n}"); // => 3
}
```

```sh
cd tokens
cargo run --quiet -p app
```

The input consists of `tea`, `+` and a group. The macro emits
`3usize`. None of the names needs a runtime value. A macro that
parses a tiny language should report unexpected input at the
offending token. Keep ordinary business rules in functions we
can [test directly](./32-testing-and-documentation.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [32. Testing and documentation](./32-testing-and-documentation.md) · [Contents](./README.md#contents) · [34. Threads and channels](./34-threads-and-channels.md) →
