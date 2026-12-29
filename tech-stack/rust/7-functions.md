<a id="readme-top"></a>

## Functions

A **function** gives a calculation a name. The signature tells
the caller which arguments to supply and what comes back.

### Reading a signature

`subtotal.rs`

```rust
fn subtotal(cents: u32, count: u16) -> u64 {
    u64::from(cents) * u64::from(count)
}

fn main() {
    let total = subtotal(125, 3);
    println!("{total} cents"); // => 375 cents
}
```

- `cents` and `count` are **parameters**. `125` and `3` are the
  **arguments** of this call.
- We write the type of each parameter. The compiler can then check
  the body without seeing any calls.
- `-> u64` names the return type. Widening both operands first
  gives us room for the largest product of a `u32` and a `u16`.

Rust has no default function arguments or overloading by parameter
list. Give different operations separate names or group related
options in a [struct](./15-structs-and-methods.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Returning a value

A block can do some work and end with the expression we need.
Use `return` to leave the whole function early. Here a cashier
can give change in quarters and pennies only after we pay in full.

`change.rs`

```rust
fn change(due: u32, paid: u32) -> Option<(u32, u32)> {
    if paid < due {
        return None;
    }

    let cents = paid - due;
    Some((cents / 25, cents % 25))
}

fn main() {
    let payment = {
        let dollars = 2;
        dollars * 100 + 35
    };
    println!("{:?}", change(150, payment)); // => Some((3, 10))
    println!("{:?}", change(235, payment)); // => Some((0, 0))
    println!("{:?}", change(250, payment)); // => None
}
```

The early return keeps us from subtracting a larger unsigned
number from a smaller one. `Some` wraps a pair of counts, even
when both are zero. `None` means the payment fell short. See
[`Option`](./17-option.md) for using the result and [tuples](./13-tuples-arrays-and-slices.md)
for giving each count a name.

| Function result | What can a caller expect? |
|---|---|
| Omitted or `-> ()` | Finish with no information beyond completion. |
| `-> (u32, u32)` | Get two numbers together. |
| `-> Option<u32>` | Get a number if one exists. |
| `-> Result<u32, E>` | Get a number or a reason the operation failed. |
| `-> !` | The function never returns normally. |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing a parameter

| What will the function do? | Example parameter |
|---|---|
| Use a small count | `count: u32` |
| Read a name | `name: &str` |
| Change existing elements | `prices: &mut [u32]` |
| Append more elements | `prices: &mut Vec<u32>` |
| Keep the caller's owned name | `name: String` |

All arguments pass by value. A reference is itself a value we can
pass. Reading through it needn't copy the data. A by-value
`String` can [move](./9-ownership-and-move-semantics.md) into the function.

<details>
<summary><strong>Under the hood</strong> · Does each call need a stack frame?</summary>

A typical call uses registers and possibly [stack space](./8-stack-heap-and-memory-layout.md)
for arguments, locals and return information. The compiler can
inline a small call or eliminate it altogether. Rust doesn't
guarantee tail call optimization for ordinary recursive functions.
Prefer a loop for a walk whose depth depends on unbounded input.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [6. Control flow](./6-control-flow.md) · [Contents](./README.md#contents) · [8. Stack, heap and memory layout](./8-stack-heap-and-memory-layout.md) →
