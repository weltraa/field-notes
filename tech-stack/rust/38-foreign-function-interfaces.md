<a id="readme-top"></a>

## Foreign function interfaces

A **foreign function interface** (FFI) lets Rust and another
language call each other. Both sides need to agree on the calling
convention, the representation of each argument and who owns
the memory after the call.

### Calling C from Rust

The C library function `strlen` reads up to a terminating zero
byte. Its C declaration is `size_t strlen(const char *s);`.
Here we target a Linux system with the usual C library, where
`size_t` corresponds to `usize`.

`length.rs`

```rust
use std::ffi::{CStr, CString, NulError, c_char};

unsafe extern "C" {
    fn strlen(s: *const c_char) -> usize;
}

fn byte_count(text: &CStr) -> usize {
    // SAFETY: CStr supplies a live, NUL-terminated byte sequence.
    // strlen only reads it and keeps no pointer after the call.
    unsafe { strlen(text.as_ptr()) }
}

fn main() -> Result<(), NulError> {
    let drink = CString::new("café")?;
    println!("{}", byte_count(&drink)); // => 5
    println!("{}", byte_count(c"tea")); // => 3
    println!("{}", CString::new("a\0b").is_err()); // => true
    Ok(())
}
```

`unsafe extern` places responsibility for the declaration on us.
The compiler can't check a C header against this signature.
`extern "C"` selects the target's C application binary interface
(**ABI**). A safe wrapper supplies the evidence the call requires.

| Type | What can cross the boundary? |
|---|---|
| `&CStr` | Use `as_ptr()` for a borrowed, read-only C string. |
| `CString` | Own a terminated buffer. Construction checks for interior zeros. |
| `*const c_char` | A raw pointer. Check the foreign contract before using `CStr::from_ptr`. |
| `&str` | Pass bytes and a length if the C function accepts that pair. Rust text needn't have a terminator. |

`c"tea"` is a borrowed C string literal. Avoid keeping
`CString::new("tea")?.as_ptr()` in a variable by itself. The
temporary owner could disappear at the end of the statement.
Keep the `CString` alive through the last foreign use. For an
existing `CStr`, `text.to_bytes().len()` already gives the
length in Rust.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Calling Rust from C

The following pair builds on x86-64 Linux with a C compiler.
Save both files in one directory. The exported function handles
every `u32` input and keeps no caller-owned data.

`counter.rs`

```rust
// SAFETY: This library reserves the unique symbol bakery_bags_for
// in the final program. The C declaration uses the same ABI and widths.
#[unsafe(no_mangle)]
pub extern "C" fn bakery_bags_for(rolls: u32) -> u32 {
    rolls.div_ceil(6)
}
```

`client.c`

```c
#include <inttypes.h>
#include <stdint.h>
#include <stdio.h>

extern uint32_t bakery_bags_for(uint32_t rolls);

int main(void)
{
    printf("%" PRIu32 "\n", bakery_bags_for(14)); /* => 3 */
    return 0;
}
```

```sh
rustc --edition=2024 --crate-type=staticlib counter.rs
cc client.c libcounter.a -lgcc_s -lutil -lrt -lpthread -lm -ldl -lc -o client
./client
```

`staticlib` packages Rust code for a native linker. For a shared
library used from another language, look at `cdylib`. Library
names and native link flags vary by target. Use
`rustc --edition=2024 --crate-type=staticlib --print native-static-libs counter.rs`
to ask the compiler which native libraries to link.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Agreeing on layout

| Need | Agreement |
|---|---|
| A record shared with C | Use `#[repr(C)]` and matching field types on both sides. Check size, alignment and offsets. |
| A wrapper with the ABI of a single field | Use `#[repr(transparent)]` with a single nontrivial field and only allowed extra marker fields. |
| A foreign status code | Accept an integer and validate it before constructing an enum. |
| An opaque resource | Publish create and destroy functions. Keep allocation and release in the same library. |
| A callback with context | Specify the ABI, lifetime, threads, reentrancy and when callbacks have stopped. |

`repr(C)` on an outer struct doesn't change the representation of
its fields. Keep `String`, `Vec` and trait objects behind the
boundary. A C integer can contain a value outside a Rust enum's
valid variants. Creating the invalid enum first and checking it
later is already too late.

<details>
<summary><strong>Under the hood</strong> · Who frees a returned string?</summary>

`CString::into_raw` hands ownership to a raw pointer. Arrange
for that exact pointer to return to Rust once through
`CString::from_raw` with the original string length preserved.
C mustn't call `free` on it. Conversely, release a string
allocated by a C library with the function that library specifies.
For a borrowed pointer, neither side acquires a new owner.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Keeping failures inside the boundary

Return a documented status code for ordinary errors. Validate
lengths and nullability before constructing a slice. A C API
that permits a null pointer with length zero needs a separate
empty case on the [Rust side](./37-unsafe-rust.md#reviewing-a-safe-wrapper).

An unwinding Rust panic reaching a non-unwinding `extern "C"`
boundary aborts the process. A foreign exception entering Rust
across that boundary causes undefined behavior. Catch foreign
exceptions on their own side. Rust's `catch_unwind` can handle
some panics before they reach the boundary, never an abort.
See [FFI and unwinding](https://doc.rust-lang.org/stable/nomicon/ffi.html#ffi-and-unwinding).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [37. Unsafe Rust](./37-unsafe-rust.md) · [Contents](./README.md#contents) · [39. Designing idiomatic APIs](./39-designing-idiomatic-apis.md) →
