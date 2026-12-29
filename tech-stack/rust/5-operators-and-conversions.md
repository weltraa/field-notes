<a id="readme-top"></a>

## Operators and conversions

If seven rolls go on trays of three, two trays are full and one
roll is left. Division and remainder answer different questions
about the same pair of numbers.

### Arithmetic and comparisons

`portions.rs`

```rust
fn main() {
    let rolls = 7;
    let size = 3;
    println!("{} full, {} left", rolls / size, rolls % size); // => 2 full, 1 left
    println!("{} {}", -7 / 3, -7 % 3); // => -2 -1
    println!("{}", (-7_i32).rem_euclid(3)); // => 2
    println!("{}", f64::from(rolls) / f64::from(size)); // => 2.3333333333333335
}
```

Integer division truncates toward zero. A nonzero remainder has
the sign of the dividend. For a position on a circular dial,
`rem_euclid` gives a nonnegative answer. Convert **before**
dividing if we want to keep a fraction.

| Operators, tighter first within this list | Use |
|---|---|
| `-x`, `!x` | Negate a number, invert a Boolean or flip integer bits. |
| `as` | Cast to a specified type. |
| `* / %` then `+ -` | Multiply, divide, take a remainder, add or subtract. |
| `<< >>` then `&`, `^`, `\|` | Shift, mask, toggle or combine bits. |
| `== != < <= > >=` | Compare. Write `low <= x && x < high` for two tests. |
| `&&` then `\|\|` | Stop once we know the Boolean answer. |
| `= += -= *=` | Assign or update a place. The expression produces `()`. |

Write `size != 0 && rolls % size == 0` to skip division by zero.
For flags, `bits & mask != 0` asks whether **any** selected bit
is set. `bits & mask == mask` tests **all** of them.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing an overflow policy

A byte can store at most 255. What should a counter do after that?

`counter_limit.rs`

```rust
fn main() {
    let n = 250_u8;
    println!("{:?}", n.checked_add(10)); // => None
    println!("{}", n.saturating_add(10)); // => 255
    println!("{}", n.wrapping_add(10)); // => 4
    println!("{:?}", n.overflowing_add(10)); // => (4, true)
}
```

- Use `checked_add` to reject a total that won't fit.
- Use `saturating_add` to stop at the end of a scale.
- Use `wrapping_add` for a counter meant to cycle. Use
  `overflowing_add` when we also need to detect the wrap.

For ordinary integer addition the default development build panics
on overflow. The default release build wraps. Integer division by
zero and signed `MIN / -1` panic even with overflow checks disabled.
`checked_div` handles both.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Converting numbers

`widths.rs`

```rust
fn main() {
    let items = 300_u16;
    let wide = u32::from(items);
    println!("{wide}"); // => 300
    println!("{}", u8::try_from(items).is_err()); // => true
    println!("{}", items as u8); // => 44
}
```

`From` handles a lossless widening here. `TryFrom` lets us
[handle failure](./18-result-and-error-handling.md). A narrowing integer cast keeps the low bits.
Use it when discarding the rest is intentional.

Floating-point casts to integers truncate toward zero, clamp
out-of-range values to the endpoints and map NaN to zero. Validate
the input first when a fractional or missing quantity is an error.
For conversions on our own types see [conversion traits](./23-standard-traits-and-conversions.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [4. Variables and constants](./4-variables-and-constants.md) · [Contents](./README.md#contents) · [6. Control flow](./6-control-flow.md) →
