<a id="readme-top"></a>

## Ownership and move semantics

A bakery sends a label to the printer. Can the bakery still use
it? Look at the type of the label and the parameter that receives
it. **Ownership** tells us who can keep a value and who will
eventually clean it up.

### Following a move

`labels.rs`

```rust
fn stamp(mut label: String) -> String {
    label.push_str(" paid");
    label
}

fn main() {
    let order = String::from("Order 7");
    let printed = stamp(order);
    println!("{printed}"); // => Order 7 paid
}
```

1. `order` owns a string.
2. Passing it by value **moves** it into `label`. A later read
   of `order` would be a use after move (`E0382`).
3. Returning `label` moves the result to `printed`. The caller
   owns it again under a new name.
4. At the end of `main`, [dropping](./12-drop-and-resource-management.md) `printed` releases its
   buffer. We have one owner at each step.

Assignment and initialization can move a value too. We can assign
a fresh value to a moved-out mutable variable before reading it
again. Don't assume a moved string is now an empty string.

<details>
<summary><strong>Under the hood</strong> · Does a move copy the text?</summary>

Moving a `String` transfers its handle. The move itself needs no
new character buffer. `push_str` may have to grow that buffer.
Moving an inline array of a thousand records can involve moving
all thousand records. The compiler can sometimes use the same
storage from the start. A move describes who can use the result,
without promising a particular number of machine instructions.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Keeping two values

`two_labels.rs`

```rust
fn main() {
    let number = 7_u32;
    let ticket = number;
    let mut front = String::from("tea");
    let back = front.clone();
    front.push('!');
    println!("{number} {ticket}"); // => 7 7
    println!("{front} {back}"); // => tea! tea
}
```

| Operation | Can we still use the source? | Cost here |
|---|---|---|
| `let ticket = number;` | Yes, `u32` implements `Copy`. | Copy one integer. |
| `let back = front.clone();` | Yes, `String` implements `Clone`. | Allocate and copy the three bytes. |
| `let back = front;` | No, ownership moves. | Transfer the handle. |
| `let back = &front;` | Yes, subject to the [borrow](./10-references-and-borrowing.md). | Share access to the same string. |

`Copy` allows implicit duplication by copying the representation.
All fields must be `Copy` and the type can't implement `Drop`.
`Copy` requires `Clone`. Small coordinates often derive both with
`#[derive(Clone, Copy)]`. A large `[u8; 4096]` is also `Copy`.

`Clone` lets the type decide what duplication means. Cloning a
[reference-counted pointer](./27-smart-pointers.md) shares the allocation. It
doesn't make a private copy of the contents.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Moving part of a value

`shipment.rs`

```rust
fn main() {
    let shipment = (String::from("tea"), String::from("West"));
    let product = shipment.0;
    println!("Send {product} to {}", shipment.1); // => Send tea to West
}
```

We can still use the second field. Using the whole tuple would
require the missing field too. Rust drops the remaining initialized
fields when their scope ends.

Types with a custom destructor need their fields intact for
`drop`. To take a field through a mutable reference, leave a valid
replacement with [`mem::take` or `mem::replace`](./12-drop-and-resource-management.md).

**Should we add `clone()` to fix a move error?** First check if the
callee only reads the input. Giving it `&str` lets us keep the
original and avoids the second buffer.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [8. Stack, heap and memory layout](./8-stack-heap-and-memory-layout.md) · [Contents](./README.md#contents) · [10. References and borrowing](./10-references-and-borrowing.md) →
