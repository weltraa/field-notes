<a id="readme-top"></a>

## Unsafe Rust

A raw pointer might describe a valid byte in a buffer. It might
also point past the end of one. Before reading it, we need facts
the pointer's type alone can't supply. **Unsafe Rust** lets us
take responsibility for certain checks ourselves.

### Locating the obligation

| Form | Who owes what? |
|---|---|
| `unsafe fn` | The author states the extra conditions. Every caller must meet them. |
| `unsafe { ... }` | The author of the block explains why each unsafe operation is valid here. |
| `unsafe trait` and `unsafe impl` | The trait specifies invariants that each implementer must uphold. |
| `unsafe extern "C" { ... }` | The author verifies the foreign declarations against the actual definitions. |
| `#[unsafe(no_mangle)]` | The author ensures the exported symbol satisfies the linker's naming and safety requirements. |

Creating a raw pointer from a reference is safe. Dereferencing a
raw pointer, calling an unsafe function, accessing a mutable
static or reading a union field generally requires unsafe code.
Ordinary type checking and the borrow rules for references
continue to apply inside an unsafe block.

In the 2024 edition, unsafe operations in an `unsafe fn` without
an explicit block draw a warning by default. Keep each block
small and put the reasoning next to the operation.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Checking a raw read

Here a caller supplies a pointer to the first initialized byte.
We expose the operation to safe Rust through a checked slice.

`first_byte.rs`

```rust
#![deny(unsafe_op_in_unsafe_fn)]

/// Reads one byte.
///
/// # Safety
///
/// The pointer must be valid for a read of one initialized byte.
/// No other thread may write that byte during the read.
unsafe fn read_byte(ptr: *const u8) -> u8 {
    // SAFETY: The caller guarantees a valid read. A byte has alignment one.
    unsafe { ptr.read() }
}

fn first(bytes: &[u8]) -> Option<u8> {
    if bytes.is_empty() {
        return None;
    }
    // SAFETY: The live shared slice contains at least one initialized byte.
    // Its first byte stays readable and immutable throughout the call.
    Some(unsafe { read_byte(bytes.as_ptr()) })
}

fn main() {
    println!("{:?}", first(b"tea")); // => Some(116)
    println!("{:?}", first(b"")); // => None
}
```

For production code use `bytes.first().copied()`. It already
expresses the contract. Replacing a bounds check with a raw
read would need both a proof of validity and a measured benefit.

**Is a non-null check enough?** A non-null pointer can still be
dangling, out of bounds, misaligned for its type or invalid for
the access we want. Even a pointer from a live vector can become
stale after [reallocation](./19-vectors-and-queues.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Borrowing a different view

A device buffer holds two-byte samples. We can inspect their
native representation without allocating a second buffer.

`sample_bytes.rs`

```rust
use std::mem::size_of_val;
use std::slice;

fn bytes(samples: &[u16]) -> &[u8] {
    let ptr = samples.as_ptr().cast::<u8>();
    // SAFETY: Any nonempty slice lies in one allocation. Each u16 has
    // two initialized bytes with no padding. The pointer is non-null
    // and aligned for u8 even for an empty slice. The shared borrow
    // covers exactly these bytes for the lifetime of the result.
    unsafe { slice::from_raw_parts(ptr, size_of_val(samples)) }
}

fn main() {
    let samples = [0x0101, 0x0202];
    println!("{:?}", bytes(&samples)); // => [1, 1, 2, 2]
    assert!(bytes(&[]).is_empty());
}
```

The input slice already limits the byte span to `isize::MAX`.
The return lifetime comes from the input. These samples use
identical bytes in each pair so the output is independent of
[byte order](./8-stack-heap-and-memory-layout.md#choosing-a-byte-order). To serialize arbitrary
samples choose the byte order explicitly.

Don't generalize this function to arbitrary `T`. Padding may be
uninitialized. Reversing the cast could also produce a misaligned
pointer or an invalid value of the destination type.

<details>
<summary><strong>Under the hood</strong> · What does a pointer remember?</summary>

**Provenance** relates a pointer to the storage and accesses it
came from. Matching an address numerically doesn't establish
permission to access the memory. Derive a pointer from the live
allocation and respect the [operation's contract](https://doc.rust-lang.org/stable/std/ptr/index.html).
Two adjacent allocations still can't form one slice.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reviewing a safe wrapper

A wrapper is **sound** when every allowed use from safe code
upholds the required safety conditions. Review all paths,
including errors and panics.

- Check alignment, initialization, size arithmetic, bounds and
  lifetime before forming a reference. `from_raw_parts` requires
  a non-null aligned pointer even for zero elements.
- Preserve exclusivity for mutable references. Account for
  concurrent accesses and callbacks into the same object.
- Give each owned resource one release path. A bitwise read of
  a non-`Copy` owner can leave two apparent owners of one buffer.
  Avoid relying on a [destructor always running](./12-drop-and-resource-management.md).
- Keep fields that establish invariants private. Recheck the
  argument when a safe method can change those fields.

[Undefined behavior](https://doc.rust-lang.org/stable/reference/behavior-considered-undefined.html)
invalidates ordinary reasoning about the program. Passing tests
can't establish soundness for all inputs.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [36. Futures and async/await](./36-futures-and-async-await.md) · [Contents](./README.md#contents) · [38. Foreign function interfaces](./38-foreign-function-interfaces.md) →
