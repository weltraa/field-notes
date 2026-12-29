<a id="readme-top"></a>

## Data types and limits

A **type** tells us which values we can store and which operations
make sense. A temperature can fall below zero. The position of a
roll in a tray starts at zero and can only go up from there.

### Integers and widths

| Signed | Unsigned | Bits | Example |
|---|---|---|---|
| `i8` | `u8` | 8 | A signed reading or one byte |
| `i16` | `u16` | 16 | A small adjustment or a port number |
| `i32` | `u32` | 32 | An ordinary integer or a count with a known limit |
| `i64` | `u64` | 64 | A large total |
| `i128` | `u128` | 128 | A wider intermediate product |
| `isize` | `usize` | Target pointer width | A signed offset or a slice length |

For a width of *n* bits an unsigned integer holds 0 through
2ⁿ − 1. Signed integers use two's complement and hold −2ⁿ⁻¹
through 2ⁿ⁻¹ − 1. Use `MIN` and `MAX` to check the limits.

`limits.rs`

```rust
fn main() {
    let mask = 0b1111_0000_u8;
    let price = 1_250u32;
    println!("{} to {}", i8::MIN, i8::MAX); // => -128 to 127
    println!("{mask:#04x} {price}"); // => 0xf0 1250
    println!("{}", u64::BITS); // => 64
}
```

`0b`, `0o` and `0x` introduce binary, octal and hexadecimal
literals. Underscores help us read digits. The suffix sets the type.
An unconstrained integer literal falls back to `i32`.

**Which width goes in a file?** Use the width the format specifies.
`usize` works for indexing this machine's memory. Its width can
change when another machine reads the file. See [byte order](./8-stack-heap-and-memory-layout.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Floating point

`f32` and `f64` use the IEEE 754 binary32 and binary64 formats.
`f64` is the default for an unconstrained floating-point literal.
`f32` takes half the space per element in an array and keeps fewer
significant digits.

`readings.rs`

```rust
fn main() {
    let measured = 0.1_f64 + 0.2;
    let target = 0.3;
    let within_tolerance = (measured - target).abs() < 0.001;
    println!("{measured:.2}"); // => 0.30
    println!("{within_tolerance}"); // => true
    println!("{:?}", f64::NAN.partial_cmp(&target)); // => None
}
```

Formatting rounds the display. Choose a tolerance from the accuracy
of the readings, with a relative term if the scale varies. `EPSILON`
is the gap above 1.0. It doesn't tell us the accuracy of a scale.

NaN is unordered under ordinary comparisons. Use `is_nan()` to
detect it and `total_cmp` when sorting needs a total order. For
fixed prices in cents an integer often fits the job better.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Booleans and characters

| Value | Type | Meaning |
|---|---|---|
| `true`, `false` | `bool` | The two values a condition can have |
| `'é'` | `char` | A Unicode scalar value, four bytes in a `char` |
| `b'A'` | `u8` | An ASCII byte with value 65 |
| `"é"` | `&str` | A string slice with two UTF-8 bytes |
| `b"AB"` | `&[u8; 2]` | A reference to an array of two bytes |
| `()` | `()` | The only value of the unit type |

Use `count != 0` as a condition. Rust won't interpret a number as
a Boolean. A single visible symbol may contain several scalar
values. See [strings and UTF-8](./14-strings-and-utf-8.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [2. Compilation and Cargo](./2-compilation-and-cargo.md) · [Contents](./README.md#contents) · [4. Variables and constants](./4-variables-and-constants.md) →
