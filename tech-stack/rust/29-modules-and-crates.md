<a id="readme-top"></a>

## Modules and crates

A shop has a checkout program and a library of pricing rules.
We'd like callers to use `pricing::total` without depending on
how we organize the calculations inside the library.

### Reading a module tree

`checkout_total.rs`

```rust
mod pricing {
    const CENTS: u32 = 125;

    mod calculation {
        pub(super) fn subtotal(count: u16) -> u64 {
            u64::from(super::CENTS) * u64::from(count)
        }
    }

    pub fn total(count: u16) -> u64 {
        calculation::subtotal(count)
    }
}

use crate::pricing::total;

fn main() {
    println!("{}", total(3)); // => 375
}
```

| Path or declaration | How to read it |
|---|---|
| `mod pricing { ... }` | Define a module inline. |
| `mod pricing;` | Load the module body from another file. |
| `crate::pricing` | Start at this crate's root. |
| `self::calculation` | Start in the current module. |
| `super::CENTS` | Look in the parent module. |
| `use ... as ...` | Give an existing item a local name. |
| `pub use ...` | Re-export an accessible item through this module. |

`mod` adds a module to the tree. `use` brings a path into scope.
Importing the same function in two places doesn't compile two
copies of its source file.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Limiting access

| Visibility | Who can use the item through an accessible path? |
|---|---|
| Private, the default for most items | The defining module and its descendants |
| `pub(super)` | The parent module and its descendants |
| `pub(crate)` | The current crate |
| `pub(in crate::pricing)` | The named ancestor module and its descendants |
| `pub` | Other crates too, through a public path |

A public struct can have private fields. Variants of a public
enum share the enum's visibility. A private module can still
contain a public item re-exported by its parent.

**Why can't `main` call `subtotal`?** The `calculation` module
is private to `pricing` and `subtotal` is visible only inside
the `pricing` subtree. Callers go through `total`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Separating the files

Create a package and put the following three files in it.

```sh
cargo new --lib --edition 2024 bakery
cd bakery
```

`src/lib.rs`

```rust
mod pricing;

pub use pricing::total;
```

`src/pricing.rs`

```rust
pub fn total(count: u16) -> u64 {
    125 * u64::from(count)
}
```

`src/main.rs`

```rust
use bakery::total;

fn main() {
    println!("{}", total(4)); // => 500
}
```

```sh
cargo run --quiet
```

A package can build both targets. `src/lib.rs` and `src/main.rs`
are the roots of **different crates**. `crate::` in the binary
starts at the binary. Use the library name `bakery` to reach the
public function.

<details>
<summary><strong>Under the hood</strong> · Why declare the module only once?</summary>

Putting `mod pricing;` in both roots would build the file as two
modules in different crates. A type defined in each would have a
different identity. Keep the declaration in the library and share
its public path with the executable and [integration tests](./32-testing-and-documentation.md).

For a child declared by `mod tax;` in `src/pricing.rs`, use
`src/pricing/tax.rs`. The alternative `src/pricing/mod.rs` can
replace `src/pricing.rs`. Don't supply both for the same module.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [28. Interior mutability](./28-interior-mutability.md) · [Contents](./README.md#contents) · [30. Dependencies, features and workspaces](./30-dependencies-features-and-workspaces.md) →
