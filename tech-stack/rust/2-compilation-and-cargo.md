<a id="readme-top"></a>

## Compilation and Cargo

`rustc` compiles a crate. **Cargo** knows which crates we need,
which options to pass to the compiler and which files have changed.

### Starting a package

A **package** is a directory with a manifest called `Cargo.toml`.
Start a binary package in a fresh directory.

```sh
cargo new --bin --edition 2024 counter
cd counter
```

Replace the generated program with this one.

`src/main.rs`

```rust
fn main() {
    let trays = 4;
    println!("{} rolls", trays * 6); // => 24 rolls
}
```

```sh
cargo run --quiet
```

| File | What belongs here? |
|---|---|
| `Cargo.toml` | Package name, version, edition and dependency requirements |
| `Cargo.lock` | The dependency versions Cargo selected |
| `src/main.rs` | Root of the default executable crate |
| `src/lib.rs` | Root of the library crate, if we have one |
| `target/` | Build artifacts, including the default `debug/` and `release/` directories |

A **crate** is a unit of compilation. A package can supply a library
and several executables. See [modules and crates](./29-modules-and-crates.md) for sharing
code between them.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing a command

| Command | When to use it |
|---|---|
| `cargo check` | Ask for compiler diagnostics without building the final executable. |
| `cargo build` | Compile and link the default targets. |
| `cargo run -- 12` | Build and run a binary, giving it `12` as an argument. |
| `cargo test` | Run unit, integration and applicable documentation tests. |
| `cargo fmt --all` | Format the workspace. Add `-- --check` to report differences without writing. |
| `cargo clippy --all-targets` | Look for mistakes and unidiomatic code, including in tests and examples. |
| `cargo doc --open` | Build the API documentation and open it in a browser. |
| `cargo tree` | Find out which dependency brought in a crate. |

**Why did `check` pass but `build` fail?** The linker may still
need a native library. Start with the first diagnostic and the
source location it highlights. For a numbered compiler error try
`rustc --explain E0382`, for example, then check the
[ownership rule](./9-ownership-and-move-semantics.md) behind it.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Versions and editions

`rustc --version` reports a compiler release. The `edition = "2024"`
entry in `[package]` selects the language edition for our crate.
Updating the compiler leaves that choice alone. Crates using
different editions can depend on each other.

The optional `rust-version` declares the oldest compiler the
package supports. Set it to a release we actually test. Picking an
edition alone won't tell us when a library method became available.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Building for speed

| Default profile | Command | Optimizations | Integer overflow checks |
|---|---|---|---|
| `dev` | `cargo build` | Off | On |
| `release` | `cargo build --release` | High | Off |

These are [Cargo defaults](https://doc.rust-lang.org/stable/cargo/reference/profiles.html).
We can change them. Choose an explicit [overflow policy](./5-operators-and-conversions.md)
when it matters. Keep required work out of `debug_assert!` since
that check can disappear in a release build.

<details>
<summary><strong>Under the hood</strong> · What does Cargo rebuild?</summary>

Cargo tracks the inputs to each build. Editing the executable can
leave compiled dependencies available for reuse. Switching profiles
asks for a different set of artifacts. A fast second build tells us
little about [how fast the executable runs](./40-zero-cost-abstractions-and-performance.md).

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [1. Program structure](./1-program-structure.md) · [Contents](./README.md#contents) · [3. Data types and limits](./3-data-types-and-limits.md) →
