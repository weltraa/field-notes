<a id="readme-top"></a>

## Shared state, Send and Sync

Two workers each see one ticket left. If both check before either
subtracts, both may sell it. We need one operation that checks
the count and changes it together.

### Reading the thread bounds

`Send` means we can safely transfer a value to another thread.
`Sync` means we can safely share references to it across threads.
More precisely, `T: Sync` exactly when `&T: Send`.

| Type | `Send` | `Sync` |
|---|---|---|
| `String` | Yes | Yes |
| `Rc<u32>` | No | No |
| `Cell<u32>`, `RefCell<u32>` | Yes | No |
| `Arc<RefCell<u32>>` | No | No |
| `Mutex<T>` | If `T: Send` | If `T: Send` |
| `Arc<T>` with the default allocator | If `T: Send + Sync` | If `T: Send + Sync` |

These are **auto traits**. Rust usually derives them from the
fields. `Arc` synchronizes its reference count. The contained
value still needs its own protection. An explicit unsafe
implementation needs a [safety argument](./37-unsafe-rust.md) for all safe uses.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Protecting an invariant

`last_ticket.rs`

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn sell(stock: &Mutex<u32>) -> bool {
    let mut left = stock.lock().expect("inventory should be consistent");
    if *left == 0 {
        return false;
    }
    *left -= 1;
    true
}

fn main() {
    let stock = Arc::new(Mutex::new(1));
    let other = Arc::clone(&stock);
    let worker = thread::spawn(move || sell(&other));
    let here = sell(&stock);
    let there = worker.join().expect("the sale should finish");
    println!("{} sold", u8::from(here) + u8::from(there)); // => 1 sold
}
```

The `MutexGuard` keeps the lock from the test through the update.
Returning from `sell` [drops the guard](./12-drop-and-resource-management.md). We know how many
tickets were sold even though we can't predict who bought one.

- A panic while holding a standard mutex can **poison** it.
  `lock` then reports an error containing the guard. Repair or
  validate the state before continuing. Poisoning is advisory.
- Keep the critical section short. Move printing, blocking calls
  and callbacks outside it. Acquire multiple locks in a consistent
  order to avoid cycles of waiting.
- `RwLock` permits concurrent readers or one writer. Consider it
  when reads dominate and last long enough to justify its extra
  coordination. Scheduling fairness depends on the implementation.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Counting events

A counter with no other state to publish can often use a single
atomic read-modify-write operation.

`visitors.rs`

```rust
use std::sync::atomic::{AtomicUsize, Ordering};
use std::thread;

fn main() {
    let visits = AtomicUsize::new(0);
    thread::scope(|scope| {
        for _ in 0..2 {
            scope.spawn(|| {
                for _ in 0..100 {
                    visits.fetch_add(1, Ordering::Relaxed);
                }
            });
        }
    });
    println!("{}", visits.load(Ordering::Relaxed)); // => 200
}
```

The scope joins both workers before the final load. `fetch_add`
updates the counter atomically and returns its previous value.
A separate load followed by a store can lose increments, even
if both operations are atomic. Integer `fetch_add` wraps on overflow.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing an ordering

| Ordering | Use |
|---|---|
| `Relaxed` | Atomicity of this operation suffices. |
| `Release` | Publish earlier work through a store. |
| `Acquire` | Observe published work when the load reads from the corresponding release or its release sequence. |
| `AcqRel` | Both directions for a read-modify-write operation. |
| `SeqCst` | Also put sequentially consistent operations in a single total order. |

A relaxed counter doesn't tell us when some other buffer is
ready. If correctness depends on several fields, start with a
lock or a [channel](./34-threads-and-channels.md). See the [atomic ordering rules](https://doc.rust-lang.org/stable/std/sync/atomic/enum.Ordering.html)
before building a synchronization protocol.

<details>
<summary><strong>Under the hood</strong> · Why can an atomic counter slow down?</summary>

On a multicore machine, competing writes can move the cache line
between cores. Even independent counters on the same line can
interfere, a cost called *false sharing*. Count locally and
combine the partial totals after joining if nobody needs live
updates.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [34. Threads and channels](./34-threads-and-channels.md) · [Contents](./README.md#contents) · [36. Futures and async/await](./36-futures-and-async-await.md) →
