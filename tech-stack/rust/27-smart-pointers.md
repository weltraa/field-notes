<a id="readme-top"></a>

## Smart pointers

A reference lets us use someone else's value. A **smart pointer**
can also own the value, share its lifetime or make a copy only
when we need to change it.

### Choosing an owner

| Type | Use it for | Cost of duplication |
|---|---|---|
| `Box<T>` | One owner and separate storage | Moving transfers the pointer. Cloning a box clones its contents. |
| `Rc<T>` | Several owners on one thread | A non-atomic reference count increment |
| `Arc<T>` | Shared ownership across threads when `T` permits it | An atomic reference count increment |
| `Weak<T>` | Observe a value that may disappear | Update a weak count without keeping the value alive. |
| `Cow<'a, str>` | Borrowed text or an owned `String` | Cloning the borrowed case copies a reference. The owned case copies text. |

If the caller already controls the lifetime and we just read
the value, accept `&T`. The caller can pass a borrow from any
of the first three owners.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Giving a recursive type a size

`chain.rs`

```rust
struct Stop {
    name: &'static str,
    next: Option<Box<Stop>>,
}

fn main() {
    let route = Stop {
        name: "Mill",
        next: Some(Box::new(Stop {
            name: "Shop",
            next: None,
        })),
    };
    if let Some(end) = route.next.as_deref() {
        println!("{} to {}", route.name, end.name); // => Mill to Shop
    }
}
```

An inline `Option<Stop>` would require room for another `Stop`
inside each stop, with no finite size. The box has a fixed size
independent of the rest of the route. `as_deref` borrows the
next stop through the box.

For a long sequence, [`Vec`](./19-vectors-and-queues.md) can avoid a separate allocation
per link, improve locality and avoid deeply recursive destruction.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Sharing a snapshot

`snapshot.rs`

```rust
use std::rc::Rc;

fn main() {
    let menu = Rc::new(String::from("Spring"));
    let archive = Rc::downgrade(&menu);
    let printer = Rc::clone(&menu);
    drop(menu);
    println!("Printing {printer}"); // => Printing Spring
    drop(printer);
    println!("{}", archive.upgrade().is_none()); // => true
}
```

`Rc::clone` adds an owner of the same string. `upgrade` tries to
acquire another strong owner and returns `None` once the last one
is gone. `Arc` has corresponding operations in `std::sync`.
Its atomic counter protects ownership. Changing the payload across
threads needs a [suitable synchronization strategy](./35-shared-state-send-and-sync.md).

**What if only the editor should see a change?** With a mutable
`Rc` handle, `Rc::get_mut` gives exclusive access when no other
strong or weak pointers exist. `Rc::make_mut` can clone the
value when there are other strong owners. If there are only
weak observers besides us, it disconnects them instead of cloning
the value. `Arc` has corresponding methods.

<details>
<summary><strong>Under the hood</strong> · Why can two owners leak memory?</summary>

If a parent owns a child through `Rc` and the child owns its
parent the same way, both counts can stay positive after all
outside owners disappear. Make the back link a `Weak`.
The last strong owner drops the value. Weak pointers can still
keep the allocation used for bookkeeping alive.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Copying only on a change

`normalize.rs`

```rust
use std::borrow::Cow;

fn normalized(name: &str) -> Cow<'_, str> {
    let mut text = Cow::Borrowed(name.trim());
    if text.bytes().any(|b| b.is_ascii_uppercase()) {
        text.to_mut().make_ascii_lowercase();
    }
    text
}

fn main() {
    let plain = normalized(" tea ");
    let changed = normalized("MINT");
    println!("{plain} {changed}"); // => tea mint
    println!("{}", matches!(plain, Cow::Borrowed(_))); // => true
}
```

Trimming only adjusts the view. If we find an uppercase ASCII
letter, `to_mut` obtains an owned string, copying once if the
value was borrowed. Further changes can reuse it. `into_owned`
moves out an owned string or copies borrowed text.

The extra scan pays off when most inputs already have the right
case. If every caller needs an owned string, returning `String`
directly may be simpler.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [26. Iterators and functional programming](./26-iterators-and-functional-programming.md) · [Contents](./README.md#contents) · [28. Interior mutability](./28-interior-mutability.md) →
