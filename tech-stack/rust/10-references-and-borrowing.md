<a id="readme-top"></a>

## References and borrowing

A clerk needs to read a label. The printer needs to change it.
We can lend each one access while the same variable owns the
string throughout. This is **borrowing**.

### Shared and exclusive access

`price_tag.rs`

```rust
fn show(tag: &str) {
    println!("{tag}");
}

fn discount(cents: &mut u32) {
    *cents = cents.saturating_sub(25);
}

fn main() {
    let tag = String::from("tea");
    let mut price = 150;
    show(&tag); // => tea
    discount(&mut price);
    println!("{tag} {price}"); // => tea 125
}
```

| Expression | Meaning |
|---|---|
| `&price` | Borrow for shared access. Other readers can coexist. |
| `&mut price` | Borrow for exclusive access. We can modify the value. |
| `*cents` | Follow the reference to the integer it refers to. |
| `cents.saturating_sub(25)` | Method lookup can follow the reference for us. |

For the same data we can have several active shared borrows or
one exclusive borrow. The owner can't move or drop the value while
a borrow still needs it. [Interior mutability](./28-interior-mutability.md) gives certain
types a controlled way to change through shared access.

`&tag` is a `&String`. The call can coerce it to `&str`, so `show`
also accepts a literal or part of a string.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Finding the last use

`edit_label.rs`

```rust
fn main() {
    let mut label = String::from("tea");
    let first = &label;
    let second = &label;
    println!("{first} {second}"); // => tea tea

    let editor = &mut label;
    editor.push('!');
    println!("{label}"); // => tea!
}
```

Move the first `println!` below `editor.push('!')` and the shared
borrows would cross the edit (`E0502`). Print first or borrow
again after editing. To keep the old text too we need a snapshot.

<details>
<summary><strong>Under the hood</strong> · Why don't we need another pair of braces?</summary>

The compiler tracks where each reference might still be used,
including uses on different branches. These **non-lexical
lifetimes** let the shared borrows end before the enclosing block
does. A [guard with a destructor](./12-drop-and-resource-management.md) may still need its borrow
when the guard is dropped.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Passing a mutable reference again

A mutable reference doesn't implement `Copy`. When a function
expects `&mut T`, passing an existing mutable reference can create
a shorter borrow of its target.

`refill.rs`

```rust
fn add_one(count: &mut u32) {
    *count += 1;
}

fn main() {
    let mut stock = 0;
    let bin = &mut stock;
    add_one(bin);
    add_one(bin);
    println!("{bin}"); // => 2
}
```

Read the first call as `add_one(&mut *bin)`. Access through `bin`
resumes once the shorter borrow ends. By contrast, an unannotated
`let other = bin;` moves the reference into `other`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Borrowing separate parts

The compiler can see that two different struct fields are disjoint.
For a slice it may have no way to prove that two indices differ.

`transfer.rs`

```rust
fn main() {
    let mut bins = [8, 2, 5];
    let (left, right) = bins.split_at_mut(1);
    left[0] -= 1;
    right[0] += 1;
    println!("{bins:?}"); // => [7, 3, 5]
}
```

`split_at_mut` proves the two ranges don't overlap. It creates
two views in constant time without copying elements. The split
point can equal the length. Use `split_at_mut_checked` when it
might exceed it.

**Why can't we keep `&items[0]` across `items.push(x)`?** A push
needs exclusive access to the vector and might relocate the buffer.
Finish using the reference first or keep a valid index and look up
the element again after the push.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [9. Ownership and move semantics](./9-ownership-and-move-semantics.md) · [Contents](./README.md#contents) · [11. Lifetimes](./11-lifetimes.md) →
