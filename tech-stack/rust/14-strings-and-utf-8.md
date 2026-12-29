<a id="readme-top"></a>

## Strings and UTF-8

The label `"café"` looks four letters long. Rust reports a
length of five. Which count should we use when writing a file
or taking a piece of the label?

### Counting text

`accent.rs`

```rust
fn main() {
    let label = "café";
    println!("{}", label.len()); // => 5
    println!("{}", label.chars().count()); // => 4
    println!("{:?}", label.get(..4)); // => None
    println!("{:?}", label.get(3..)); // => Some("é")
}
```

| Operation | Unit | Cost |
|---|---|---|
| `s.len()` | UTF-8 bytes | Constant time |
| `s.bytes()` | One `u8` at a time | Linear for a full pass |
| `s.chars()` | Unicode scalar values | Linear for a full pass |
| `s.char_indices()` | Byte offsets paired with scalar values | Linear for a full pass |
| `s.get(a..b)` | A borrowed range on valid byte boundaries | Constant time |

The last letter takes two bytes. `&label[..4]` would panic in
the middle of it. A single integer index like `label[3]` doesn't
compile. Use `chars().nth(3)` to walk to the fourth scalar value.
Repeatedly starting at the beginning can make a whole scan quadratic.

<details>
<summary><strong>Under the hood</strong> · Does one <code>char</code> always print as one character?</summary>

An `e` followed by a combining acute accent can look like `é`.
The first spelling has two scalar values. The second has one.
Rust compares strings by their contents without normalizing them.
Use Unicode grapheme segmentation when cursor movement should
follow user-perceived characters.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing who owns the bytes

`menu_label.rs`

```rust
fn first_word(text: &str) -> &str {
    text.split_whitespace().next().unwrap_or("")
}

fn main() {
    let mut menu = String::from("mint tea");
    let word = first_word(&menu);
    let saved = word.to_owned();
    menu.clear();
    menu.push_str("coffee");
    println!("{saved} / {menu}"); // => mint / coffee
}
```

`str` is a dynamically sized sequence of valid UTF-8 bytes.
`&str` borrows such a sequence. `String` owns growable UTF-8
storage. `saved` needs its own bytes because we reuse the original
buffer. `clear` resets the length and keeps the capacity.

| Starting with | To get | Use |
|---|---|---|
| `String` | `&str` | `s.as_str()` or a coercion from `&s` |
| `&str` | `String` | `s.to_owned()` to copy the text |
| `String` | `Vec<u8>` | `s.into_bytes()` to transfer the buffer |
| `&[u8]` | `Result<&str, _>` | `str::from_utf8(bytes)` to validate and borrow |
| `Vec<u8>` | `Result<String, _>` | `String::from_utf8(bytes)` to validate and reuse the vector |
| `&[u8]` | `Cow<'_, str>` | `String::from_utf8_lossy(bytes)` if replacement characters are acceptable |

For arbitrary binary input keep the bytes. For operating system
paths use [`Path` and `PathBuf`](./31-input-output-and-files.md).

**Can an iterator keep the string?** `chars()` borrows the
text. Use `into_chars()` to hand the string to the iterator
when we have no further use for the original.

`letters.rs`

```rust
fn main() {
    let mut letters = String::from("café").into_chars();
    println!("{:?}", letters.next()); // => Some('c')
    println!("{}", letters.count()); // => 3
}
```

The iterator owns its input and decodes each scalar as needed.
We don't have to collect a `Vec<char>` to keep iterating after
the statement that made the string.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Building a string

`receipt_line.rs`

```rust
use std::fmt::Write;

fn main() -> std::fmt::Result {
    let mut line = String::with_capacity(24);
    line.push_str("tea");
    line.push(' ');
    write!(line, "{} cents", 150)?;
    println!("{line}"); // => tea 150 cents
    Ok(())
}
```

`push` takes a `char`. `push_str` appends borrowed text.
`format!` produces a new `String`. `write!` can append to a
buffer we already have. Rebuilding the entire prefix with
`format!("{old}{next}")` on each pass copies it again and again.

If an operation usually leaves the text alone, consider
[`Cow<str>`](./27-smart-pointers.md) to pay for a copy only on the path that needs it.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [13. Tuples, arrays and slices](./13-tuples-arrays-and-slices.md) · [Contents](./README.md#contents) · [15. Structs and methods](./15-structs-and-methods.md) →
