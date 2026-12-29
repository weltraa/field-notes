<a id="readme-top"></a>

## Threads and channels

Two clerks can count orders at the same time. They can return
independent totals, borrow different parts of a list or send
finished orders to one printer. Start by deciding which data
has to cross a thread boundary.

### Starting a worker

`worker.rs`

```rust
use std::thread;

fn main() {
    let orders = vec![3_u32, 5, 2];
    let worker = thread::spawn(move || orders.into_iter().sum::<u32>());
    let total = worker.join().expect("the worker should finish normally");
    println!("{total} rolls"); // => 10 rolls
}
```

`spawn` starts a thread and returns a `JoinHandle`. The
[`move` closure](./25-closures-and-function-pointers.md) takes the vector without cloning its buffer.
`join` waits for completion and returns the result or a panic
payload. Dropping a normal handle detaches the thread. The
process can exit before detached work finishes.

The closure and return value must be [`Send`](./35-shared-state-send-and-sync.md) and
[`'static`](./11-lifetimes.md#reading-lifetime-bounds). Moving a reference into
the closure doesn't extend the lifetime of the data it borrows.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Borrowing from the caller

Suppose the cashier still needs the original list. Both parts
of the calculation can borrow it.

`two_desks.rs`

```rust
use std::thread;

fn large(orders: &[u32]) -> usize {
    orders.iter().filter(|&&n| n >= 3).count()
}

fn main() {
    let orders = [2, 4, 3, 1, 5, 1];
    let (left, right) = orders.split_at(3);
    let count = thread::scope(|scope| {
        let worker = scope.spawn(|| large(left));
        let here = large(right);
        here + worker.join().expect("counting should finish")
    });
    println!("{count} of {}", orders.len()); // => 3 of 6
}
```

`thread::scope` joins any outstanding scoped threads before it
returns. That bound lets workers borrow the caller's locals.
For independent writes use [disjoint mutable slices](./10-references-and-borrowing.md#borrowing-separate-parts).
If an automatically joined thread panics, the scope panics too.

<details>
<summary><strong>Under the hood</strong> · Is a second thread faster?</summary>

Concurrency lets work overlap. Parallel execution requires the
workers to run at the same time. Starting OS threads, scheduling
them and combining results all have costs. Six comparisons are
too little work to justify a worker. For repeated independent
jobs consider a bounded pool and measure the chunk size.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Sending a value

`printing.rs`

```rust
use std::sync::mpsc;
use std::thread;

fn main() {
    let (send, receive) = mpsc::sync_channel(1);
    let worker = thread::spawn(move || {
        for drink in ["tea", "mint"] {
            if send.send(String::from(drink)).is_err() {
                return;
            }
        }
    });

    for label in receive {
        println!("{label}");
        // => tea
        // => mint
    }
    worker.join().expect("the printer should finish");
}
```

`mpsc` means multiple producers and one consumer. Clone the
sender for more producers. A successful send transfers ownership
to the channel. A failed send gives us the unsent value in the
error. One sender preserves its order. Independent senders can
interleave.

| Operation | What can wait? |
|---|---|
| `channel()` | Sends don't wait for capacity. A slow consumer can let memory grow. |
| `sync_channel(n)` | A sender waits when the bounded buffer is full. |
| `sync_channel(0)` | Sender and receiver rendezvous for each value. |
| `recv()` | Wait for a message or disconnection. |
| `try_recv()` | Report a message, an empty queue or disconnection immediately. |

**Why won't the loop end?** It waits until the buffer is empty
and **all** senders are gone. Drop the original sender if only
its clones should remain. Here joining before receiving could
deadlock. The first message fills the queue and the second send
waits for the reader to make room.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [33. Macros](./33-macros.md) · [Contents](./README.md#contents) · [35. Shared state, Send and Sync](./35-shared-state-send-and-sync.md) →
