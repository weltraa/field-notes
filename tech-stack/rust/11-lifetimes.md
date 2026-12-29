<a id="readme-top"></a>

## Lifetimes

A receipt borrows the name printed on a label. Can we keep the
receipt after discarding the label? A **lifetime** describes where
a reference must remain valid. A name such as `'a` lets us relate
several uses of that reference.

### Returning a borrowed value

`product.rs`

```rust
fn product(line: &str) -> &str {
    line.split_once(',').map_or(line, |(name, _)| name)
}

fn main() {
    let line = String::from("tea,150");
    let name = product(&line);
    println!("{name}"); // => tea
}
```

`name` views the first three bytes of `line`. It needs no new
string. We could write the signature as
`fn product<'a>(line: &'a str) -> &'a str`. The caller keeps the
input valid while using the result.

**Lifetime elision** lets us omit names in common signatures.

1. Each elided input reference gets its own lifetime.
2. With exactly one input lifetime, Rust uses it for elided
   output lifetimes.
3. In a method with `&self` or `&mut self`, the receiver's lifetime
   supplies elided output lifetimes when there are several inputs.

If these rules can't identify the source of a borrowed result,
write the relationship explicitly.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing between inputs

`short_label.rs`

```rust
fn shorter<'a>(first: &'a str, second: &'a str) -> &'a str {
    if first.len() <= second.len() {
        first
    } else {
        second
    }
}

fn main() {
    let long = String::from("hot chocolate");
    {
        let short = String::from("tea");
        let label = shorter(&long, &short);
        println!("{label}"); // => tea
    }
    println!("{long}"); // => hot chocolate
}
```

Both inputs must be valid for a common period covering the uses
of the result. The two strings can have different lifetimes.
Using `label` after the inner block would fail even if the first
string happened to win. The caller relies on the signature.

**What if we always return part of the first input?** Write
`fn before<'a>(line: &'a str, separator: &str) -> &'a str`.
Giving the separator the same lifetime would keep it borrowed
longer than necessary.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Storing a reference

`line_item.rs`

```rust
struct Item<'a> {
    name: &'a str,
    cents: u32,
}

impl<'a> Item<'a> {
    fn name(&self) -> &'a str {
        self.name
    }
}

fn main() {
    let text = String::from("mint");
    let name = {
        let item = Item {
            name: &text,
            cents: 75,
        };
        println!("{}", item.cents); // => 75
        item.name()
    };
    println!("{name}"); // => mint
}
```

Here `name()` returns a copy of the stored reference. Its explicit
lifetime lets us keep the view after `item` is gone. An elided
`-> &str` would tie the result to the borrow of `item`.

When the record must outlive the input buffer, give it an owned
`String`. A function that builds a local `String` can return that
string by value. Returning a slice of it would dangle (`E0515`).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading lifetime bounds

| Bound or type | What it promises |
|---|---|
| `'a: 'b` | `'a` lasts at least as long as `'b`. |
| `T: 'a` | The lifetime requirements inside `T` allow us to keep it for `'a`. |
| `&'static str` | The referenced text can be used for the rest of the program. A literal works. |
| `T: 'static` | The type carries no dependence on a shorter borrow. Owned `String` qualifies. |

A local `String` can satisfy `T: 'static` and still be dropped at
the end of this block. A reference to that local usually cannot
go into a [thread that may outlive the block](./34-threads-and-channels.md).

<details>
<summary><strong>Under the hood</strong> · Can an annotation keep a value alive?</summary>

Lifetime parameters describe constraints checked at compile time.
They add no counter to a reference and never extend the life of a
local allocation. If a view needs more time, move the owner to an
outer scope or return an owned value.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [10. References and borrowing](./10-references-and-borrowing.md) · [Contents](./README.md#contents) · [12. Drop and resource management](./12-drop-and-resource-management.md) →
