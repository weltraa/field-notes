<a id="readme-top"></a>

## Drop and resource management

A clerk checks out a key for a shift. We want to return the key
even if the shift ends early. Give the responsibility to a value
whose lifetime covers the work. This pattern is called **RAII**
(resource acquisition is initialization).

### Watching cleanup

`keys.rs`

```rust
struct Key(&'static str);

impl Drop for Key {
    fn drop(&mut self) {
        println!("Return {}", self.0);
    }
}

fn shift(closed: bool) {
    let _front = Key("front");
    let _back = Key("back");
    if closed {
        return;
    }
    println!("Open");
}

fn main() {
    shift(true);
    // => Return back
    // => Return front
}
```

The [`Drop` trait](./22-traits-and-bounds.md) lets us supply a destructor. Here printing
makes the order visible. A real guard could return the key to a
pool. Avoid work that might panic during cleanup.

| What is leaving its scope? | Order |
|---|---|
| Local variables in one block | Reverse declaration order |
| A struct with `Drop` | Run its `drop` method, then drop the fields in declaration order. |
| A tuple | From the first field to the last |
| A moved-out variable | Its old value belongs to the destination. |

Fields such as `String` and `Vec<T>` already manage their buffers.
A struct holding them usually needs no `Drop` implementation.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Releasing something early

`checkout.rs`

```rust
use std::sync::Mutex;

fn main() {
    let stock = Mutex::new(4);
    let mut guard = stock.lock().expect("no thread has panicked");
    *guard -= 1;
    drop(guard);

    let left = stock.lock().expect("no thread has panicked");
    println!("{left} left"); // => 3 left
}
```

`std::mem::drop` is in the prelude. It takes ownership of its
argument and lets it go out of scope. Passing `&guard` would only
discard a copy of the reference. Calling `Drop::drop` directly
is forbidden. A small block around the first lock works too.

**Does `let _ = ...;` keep a guard alive?** The wildcard binds
nothing. A newly returned guard can be dropped immediately.
`let _guard = ...;` creates a real binding that lives to the end
of its scope. See [shared state](./35-shared-state-send-and-sync.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Taking a field

We can move a buffer out through `&mut` if we leave a valid
value for the caller.

`dispatch.rs`

```rust
use std::mem;

fn dispatch(outbox: &mut Vec<String>) -> Vec<String> {
    mem::take(outbox)
}

fn main() {
    let mut outbox = vec![String::from("ready")];
    let sent = dispatch(&mut outbox);
    println!("{} pending, {} sent", outbox.len(), sent.len()); // => 0 pending, 1 sent
}
```

`mem::take` leaves `Default::default()`, an empty vector here.
The old capacity travels with `sent`. Use `mem::replace` to
supply a particular replacement, `mem::swap` to exchange values
or `Option::take` to leave `None`.

<details>
<summary><strong>Under the hood</strong> · Can we rely on every destructor running?</summary>

Returning normally and unwinding a panic run cleanup for live
locals on the way out. Aborting the process skips it. Safe code
can also leak a value with `mem::forget` or a reference cycle.
[Unsafe code](./37-unsafe-rust.md) must stay sound even in those cases.

`drop` returns `()`. If finishing a write can fail, expose a
fallible operation such as [`flush`](./31-input-output-and-files.md) and check its result
while the caller can still act on it.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [11. Lifetimes](./11-lifetimes.md) · [Contents](./README.md#contents) · [13. Tuples, arrays and slices](./13-tuples-arrays-and-slices.md) →
