<a id="readme-top"></a>

## Testing and documentation

How much of the packing rule can we check without running the
checkout program? A unit test can exercise a calculation, an
integration test can try the public API and a documentation test
can keep the example we give callers up to date.

### Testing the boundary cases

Create a library and replace its `src/lib.rs` with this file.

```sh
cargo new --lib --edition 2024 packing
cd packing
```

`src/lib.rs`

```rust
//! Counts shipping bags for the bakery.

const CAPACITY: u32 = 6;

/// Returns the number of whole bags needed for an order.
///
/// # Examples
///
/// ```
/// use packing::bags_for;
///
/// assert_eq!(bags_for(14), 3);
/// ```
pub fn bags_for(rolls: u32) -> u32 {
    rolls.div_ceil(CAPACITY)
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn empty_order_needs_no_bags() {
        assert_eq!(bags_for(0), 0);
    }

    #[test]
    fn one_more_roll_starts_another_bag() {
        assert_eq!(bags_for(CAPACITY), 1);
        assert_eq!(bags_for(CAPACITY + 1), 2);
    }
}
```

`#[test]` registers a function with the test harness. The child
module can see the private constant. `#[cfg(test)]` keeps the
module out of an ordinary build. Tests pass when they finish
successfully. A failing assertion reports the values it compared.

**Why check both six and seven?** Rounding down gives the right
answer for six. Always adding one gives the right answer for
seven. Together the two inputs catch both mistakes.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Testing as a caller

Create a `tests` directory next to `src`. Each top-level Rust file
in it is a separate test crate. It can reach the library through
the same public paths as another package.

`tests/orders.rs`

```rust
use packing::bags_for;

#[test]
fn largest_order_still_fits() {
    assert_eq!(bags_for(u32::MAX), 715_827_883);
}
```

The expression `(rolls + 5) / 6` could overflow before dividing.
This test would catch it without knowing how `bags_for` computes
the answer.

```sh
cargo test                 # 2 unit tests, 1 integration test and 1 doctest pass
cargo test --lib           # 2 unit tests pass
cargo test --test orders   # 1 integration test passes
cargo test --doc           # 1 doctest passes
cargo doc --no-deps
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Writing examples that run

`//!` documents the enclosing crate or module. `///` documents
the following item. `rustdoc` turns the fenced Rust example above
into a **doctest**. We can follow the same path as a new user
and let an assertion check the answer.

| Section or marker | What to include |
|---|---|
| `# Examples` | A small call with an observable result. |
| `# Errors` | When the function returns each error a caller can handle. |
| `# Panics` | Which inputs or conditions can panic. |
| `# Safety` | What callers of an unsafe operation must guarantee. |
| `no_run` on a Rust fence | Compile a program whose effects make running it inappropriate. |
| `compile_fail` | Check that a misuse is rejected. Keep the example small so an unrelated error can't mask the issue. |

Use intra-doc links such as ``[`bags_for`]`` in Rust documentation
to point to other items. Run `cargo doc --no-deps` to check the
rendered API and `cargo test --doc` to exercise the examples.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Diagnosing a failure

| Command | Use |
|---|---|
| `cargo test empty_order` | Run tests whose names contain this text. |
| `cargo test -- --show-output` | Show captured output for passing tests too. |
| `cargo test -- --test-threads=1` | Check whether running tests together affects the result. |
| `cargo test --release` | Check the optimized profile as well. |

Tests can run in parallel. Give each test its own state and files.
A passing serial run can reveal interference, but leaves the cause
in place. Assert the error variant for a normal failure. Reserve
`#[should_panic(expected = "...")]` for a documented panic.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [31. Input, output and files](./31-input-output-and-files.md) · [Contents](./README.md#contents) · [33. Macros](./33-macros.md) →
