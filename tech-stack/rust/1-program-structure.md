<a id="readme-top"></a>

## Program structure

A bakery sells rolls in bags of six. How many bags should we set
aside for fourteen rolls? We'll let one function do the arithmetic
and another print the answer.

### A first program

Save this file as `bags.rs`. Rust source files use the `.rs` extension.

`bags.rs`

```rust
fn bags_for(rolls: u32) -> u32 {
    rolls.div_ceil(6)
}

fn main() {
    let rolls = 14;
    let bags = bags_for(rolls);
    println!("{rolls} rolls need {bags} bags"); // => 14 rolls need 3 bags
}
```

With the Rust compiler and a shell, build the file and run it.

```sh
rustc --edition=2024 bags.rs
./bags
```

| Part | What does it tell us? |
|---|---|
| `fn bags_for` | Define a function named `bags_for`. |
| `rolls: u32` | Take one nonnegative, 32-bit integer. |
| `-> u32` | Give the caller another integer of that type. |
| `rolls.div_ceil(6)` | Divide by six and round up to a whole bag. |
| `fn main()` | Start running our code here. |
| `let bags = ...;` | Give the result a local name. |
| `println!` | Write a line, filling in the names between braces. |

Two bags hold twelve rolls. The two left over need a third bag.
An exact dozen gives us two bags and an empty order needs none.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading the syntax

- **Items** define things such as functions and types. We can put
  `bags_for` below `main` and still call it.
- An **expression** produces a value. The last expression in the
  braces supplies the result of `bags_for`.
- A **statement** performs a step. The semicolon ends the `let`
  statement. Adding one after `div_ceil(6)` would discard the answer
  and leave the function with the wrong [return type](./7-functions.md).
- `//` starts a line comment. `/* ... */` comments can span lines
  and nest. We use `// =>` to show expected output.

**Where did the type of `14` come from?** The call to `bags_for`
tells the compiler what type `rolls` needs. We could also write
`let rolls: u32 = 14;`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Checking a calculation

We can try the boundaries without reading a line of output.
`assert_eq!` compares two values and panics if they differ.

`bag_sizes.rs`

```rust
fn bags_for(rolls: u32) -> u32 {
    rolls.div_ceil(6)
}

fn main() {
    assert_eq!(bags_for(0), 0);
    assert_eq!(bags_for(6), 1);
    assert_eq!(bags_for(7), 2);
    println!("All three passed"); // => All three passed
}
```

The calculation has no side effects. We can reuse it in a checkout
screen, a report or a [test](./32-testing-and-documentation.md) without printing a receipt.

<details>
<summary><strong>Under the hood</strong> · Why the exclamation mark?</summary>

`println!` and `assert_eq!` are [macros](./33-macros.md). The compiler
expands their invocations before running the program. It can
check the names in the format string at compile time. Writing
the actual line still takes work when the program runs.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

[Contents](./README.md#contents) · [2. Compilation and Cargo](./2-compilation-and-cargo.md) →
