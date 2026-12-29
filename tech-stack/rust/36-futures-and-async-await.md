<a id="readme-top"></a>

## Futures and async/await

A receipt printer may be busy. A thread can block until it is
ready, or a task can give control back so another task gets a
turn. A **future** describes a calculation that may finish later.

### Calling an async function

Calling an `async fn` produces a future. Its body starts when
the future is polled. `.await` polls a future in an async context
and yields control if the answer is still pending.

`ready.rs`

```rust
use std::future::{Future, ready};
use std::pin::pin;
use std::task::{Context, Poll, Waker};

async fn receipt(count: u32) -> u64 {
    let price = ready(125_u64).await;
    price * u64::from(count)
}

fn main() {
    let mut bill = pin!(receipt(3));
    let mut context = Context::from_waker(Waker::noop());
    if let Poll::Ready(cents) = bill.as_mut().poll(&mut context) {
        println!("{cents} cents"); // => 375 cents
    }
}
```

This example awaits an already available price. We know the first
poll completes, so a no-op waker suffices. A real I/O operation
might need many polls. Ignoring `Pending` there would abandon the job.

| Part | Responsibility |
|---|---|
| `Future<Output = T>` | Eventually produce a `T` or stay pending. |
| `Poll::Ready(value)` | Hand back the result. Stop polling this future. |
| `Poll::Pending` | Return promptly and arrange a wake-up when progress is possible. |
| `Waker` | Tell the executor a task can be polled again. |
| Executor | Schedule tasks and poll their futures. |
| Runtime | Often supplies an executor, timers and I/O event handling. |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Waking a waiting task

Here a small future deliberately yields once. We send a wake-up
through a channel so the caller knows when to poll again.
Everything runs on one thread.

`wake.rs`

```rust
use std::future::{Future, poll_fn};
use std::pin::pin;
use std::sync::{Arc, mpsc};
use std::task::{Context, Poll, Wake, Waker};

struct Bell(mpsc::SyncSender<()>);

impl Wake for Bell {
    fn wake(self: Arc<Self>) {
        let _ = self.0.try_send(());
    }
}

async fn ticket() -> u32 {
    let mut first = true;
    poll_fn(|cx| {
        if first {
            first = false;
            cx.waker().wake_by_ref();
            Poll::Pending
        } else {
            Poll::Ready(7)
        }
    })
    .await
}

fn main() {
    let (send, receive) = mpsc::sync_channel(1);
    let waker = Waker::from(Arc::new(Bell(send)));
    let mut context = Context::from_waker(&waker);
    let mut job = pin!(ticket());
    loop {
        match job.as_mut().poll(&mut context) {
            Poll::Pending => {
                println!("Waiting"); // => Waiting
                receive.recv().expect("the task rang the bell");
            }
            Poll::Ready(number) => {
                println!("Ticket {number}"); // => Ticket 7
                break;
            }
        }
    }
}
```

The first poll queues a notification before returning `Pending`.
The driver receives it and tries again. A full channel already
holds a notification, so the waker never needs to block. Real
I/O futures register the current waker with an event source.
Use a runtime for many tasks, timers or network operations.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Keeping state across a wait

<details>
<summary><strong>Under the hood</strong> · What survives a suspension?</summary>

Think of an async block as a state machine. Locals needed after
an `.await` can become fields in the future. Large buffers can
therefore make the future large. The exact layout is a compiler
detail. Creating an async block alone requires no separate heap
allocation.

A future can contain references into its own state once polled.
`poll` takes `Pin<&mut Self>` so address-sensitive data can stay
in place. For `Unpin` types this adds no movement restriction.
`pin!` pins a local value. `Box::pin` provides owned pinned
storage. Moving the box handle leaves the pinned value in place.

</details>

`async move` takes captures by value. A borrowed capture still
has a lifetime. A task that may migrate between threads needs a
[`Send`](./35-shared-state-send-and-sync.md) future. Check both its captures and what it keeps
across suspension points. To store different future types behind
one interface, use `Pin<Box<dyn Future<Output = T> + Send + 'a>>`
when those bounds are needed.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Choosing how to wait

| Situation | Approach |
|---|---|
| One request needs the previous answer | Await them in order. |
| Several independent requests spend time waiting | Use a runtime's join operation or schedule tasks concurrently. |
| A long calculation or a blocking library call | Use a worker thread or the runtime's blocking pool. |
| An operation may time out | Decide which partial effects are safe to leave behind. |

Awaiting two calls in sequence doesn't start two concurrent tasks.
`.await` may complete immediately. A long loop with no opportunity
to yield can monopolize an executor thread.

Dropping an unfinished future stops polling it and drops its
state. A write that already reached a server isn't undone.
Spawned tasks can have different cancellation rules. Check the
runtime's handle contract. Release synchronous lock guards before
awaiting to avoid blocking the very task that would let us resume.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [35. Shared state, Send and Sync](./35-shared-state-send-and-sync.md) · [Contents](./README.md#contents) · [37. Unsafe Rust](./37-unsafe-rust.md) →
