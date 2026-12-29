<a id="readme-top"></a>

## Dependencies, features and workspaces

A checkout program and a pricing library can have separate
manifests and still share a lockfile and a build directory.
Cargo calls the group a **workspace**.

### Reading a dependency

| Manifest entry or command | Meaning |
|---|---|
| `[dependencies]` | Crates the package uses in ordinary code |
| `[dev-dependencies]` | Extra crates for tests, examples and benchmarks |
| `[build-dependencies]` | Crates used to compile a build script |
| `rates = { path = "../rates" }` | Use a package from a relative directory. |
| `rates = "1.2.3"` | For a registry package, allow versions from 1.2.3 up to but excluding 2.0.0. |
| `cargo update -p rates` | Reconsider the locked version within the manifest requirements. |
| `cargo build --locked` | Fail if Cargo would need to create or change the lockfile. |

The ordinary requirement `"0.2.3"` stops before 0.3.0. For a
pre-1.0 crate the leftmost nonzero component matters. An exact
requirement like `"=1.2.3"` leaves the resolver less freedom.

Keep the lockfile with an application so another build can use
the same resolution. Users of a published library resolve against
its manifest as part of their own dependency graph.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Building two packages

Create these files with the paths shown. This workspace uses
only local code. Its root manifest is **virtual**, with no
`[package]` of its own, so we choose the resolver explicitly.

`shop/Cargo.toml`

```toml
[workspace]
members = ["rates", "till"]
resolver = "3"
```

`shop/rates/Cargo.toml`

```toml
[package]
name = "rates"
version = "0.1.0"
edition = "2024"

[features]
gift-wrap = []
```

`shop/rates/src/lib.rs`

```rust
pub const PRICE: u32 = 125;

#[cfg(feature = "gift-wrap")]
pub const WRAP: u32 = 25;
```

`shop/till/Cargo.toml`

```toml
[package]
name = "till"
version = "0.1.0"
edition = "2024"

[dependencies]
rates = { path = "../rates" }

[features]
gift = ["rates/gift-wrap"]
```

`shop/till/src/main.rs`

```rust
fn main() {
    #[cfg(feature = "gift")]
    let price = rates::PRICE + rates::WRAP;

    #[cfg(not(feature = "gift"))]
    let price = rates::PRICE;

    println!("{price} cents");
}
```

Run these commands from the directory containing `shop`.

```sh
cd shop
cargo run --quiet -p till                  # => 125 cents
cargo run --quiet -p till --features gift  # => 150 cents
cargo test --workspace
```

`-p` selects one package. `--workspace` includes all the
members. Put profile settings in the workspace root. Use
`cargo tree -e features` to trace who enabled a feature.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Making an option additive

The `gift` feature of `till` enables `gift-wrap` on its dependency.
Cargo can combine features requested by multiple users of one
dependency. Prefer features that **add** capabilities. Disabling
default features on one dependency edge can't force other users
to disable them too.

| Form | What gets checked? |
|---|---|
| `#[cfg(feature = "gift")]` | The annotated code is included only with that feature. |
| `cfg!(feature = "gift")` | Produces a Boolean. Both arms of a surrounding `if` must type-check. |
| `#[cfg(test)]` | Include this code when compiling that crate in test mode. |
| `#[cfg(target_os = "linux")]` | Include code for a Linux target. |

**Why not use `if cfg!(...)` for the price?** Without `gift-wrap`,
`rates::WRAP` doesn't exist. Removing the reference before type
checking matters here. Check default, minimal and supported feature
combinations. An all-features build alone can hide missing imports.

See [Cargo features](https://doc.rust-lang.org/stable/cargo/reference/features.html)
and [compatible API changes](./39-designing-idiomatic-apis.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [29. Modules and crates](./29-modules-and-crates.md) · [Contents](./README.md#contents) · [31. Input, output and files](./31-input-output-and-files.md) →
