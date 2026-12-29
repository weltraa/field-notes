<a id="readme-top"></a>

## Stack, heap and memory layout

A tray holds exactly six rolls. A day's list of orders keeps
growing. Where do the elements of each collection live?

### Following the storage

A thread typically uses a **stack** for active calls. Returning
from a call makes its frame available again. A **heap** allocator
supplies storage on request. A buffer on the heap can outlive
the call that created it when we return its owner.

| Value | What does the value hold? | Separate storage |
|---|---|---|
| `[u32; 6]` | Six adjacent integers inline | None |
| `Vec<u32>` | A pointer, length and capacity | Space for the elements when capacity is positive |
| `Box<[u32; 6]>` | An owning pointer | The whole array |
| `&[u32]` | A borrowed view with a length | Uses existing storage |
| `&str` from `"tea"` | A borrowed view of UTF-8 bytes | The literal has static storage |

**Inline** means the elements are part of the containing value.
An array inside a boxed record lives with that record on the heap.
A local vector's small handle often lives on the stack while its
elements live elsewhere.

<details>
<summary><strong>Under the hood</strong> · Must a local have a stack address?</summary>

The compiler can keep a value in a register or calculate the
answer without storing the value at all. The stack picture helps
explain why deep recursion or a very large local array can exhaust
a thread's stack. It doesn't specify generated instructions.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Measuring a value

`storage.rs`

```rust
use std::mem::{size_of, size_of_val};

fn main() {
    let mut orders = Vec::with_capacity(8);
    orders.extend([10_u32, 20, 30]);
    println!("{}", size_of::<[u32; 6]>()); // => 24
    println!("{}", size_of_val(orders.as_slice())); // => 12
    println!("{}", orders.capacity() >= 8); // => true
    assert_eq!(size_of_val(&orders), size_of::<Vec<u32>>());
}
```

`size_of_val(&orders)` measures the handle. Measuring the slice
counts the initialized elements. The vector has room for at least
`8 * 4` bytes of elements, even though we only use twelve.

Reserve space when the size is predictable. A large guess can tie
up memory. A small guess can require [growing the buffer](./19-vectors-and-queues.md).
The allocator may use extra bookkeeping or round up a request.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Alignment and padding

**Alignment** limits the addresses where a value can start.
`align_of::<T>()` gives the required alignment in bytes.
`size_of::<T>()` gives the stride between successive elements
of an array, including padding.

- A struct may have gaps between fields and padding at the end.
  With the default Rust representation the compiler may reorder
  fields. Avoid guessing offsets from the declaration.
- `()` and `[u8; 0]` occupy zero bytes. A vector of zero-sized
  elements can count many values without allocating an element buffer.
- A `Vec<String>` holds adjacent string handles. Their allocated
  character buffers needn't be adjacent.

See the [layout guarantees](https://doc.rust-lang.org/stable/reference/type-layout.html)
before exposing a type to [C](./38-foreign-function-interfaces.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing a byte order

For a file format we can specify both width and byte order without
copying a struct's padding into the file.

`header.rs`

```rust
fn main() {
    let count = 258_u16;
    let bytes = count.to_be_bytes();
    println!("{bytes:?}"); // => [1, 2]
    println!("{}", u16::from_be_bytes(bytes)); // => 258
}
```

Big endian puts the most significant byte first. Use `to_le_bytes`
for little endian. `to_ne_bytes` follows the current target and
can produce different files on different machines.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [7. Functions](./7-functions.md) · [Contents](./README.md#contents) · [9. Ownership and move semantics](./9-ownership-and-move-semantics.md) →
