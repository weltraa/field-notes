<a id="readme-top"></a>

## Vectors and queues

Orders arrive one by one. A **vector** keeps the elements next
to each other and lets us grow the list. For a line where the
first customer leaves first, a queue avoids shifting the rest.

### Length and capacity

`packing_list.rs`

```rust
fn main() {
    let mut orders = Vec::with_capacity(4);
    orders.push("tea");
    orders.extend(["mint", "coffee"]);
    println!("{orders:?}"); // => ["tea", "mint", "coffee"]
    println!("{}", orders.len()); // => 3
    let capacity = orders.capacity();
    orders.clear();
    println!("{} {}", orders.len(), orders.capacity() == capacity); // => 0 true
}
```

`len` counts initialized elements. `capacity` counts how many
can fit before the buffer needs to grow. Reserving four slots
doesn't make `orders[0]` valid. Use `vec![0; 4]` to start with
four actual zeros.

| Operation | Work for *n* elements |
|---|---|
| `v.get(i)`, `v.last()` | O(1), borrow an element if present. |
| `v.push(x)` | Amortized O(1). A growth can move O(n) elements. |
| `v.pop()` | O(1), return the last value as an `Option`. |
| `v.insert(i, x)`, `v.remove(i)` | Shift the tail, O(n) in the worst case. |
| `v.swap_remove(i)` | O(1), fill the gap with the last element. Order can change. |
| `v.retain(test)` | Visit each element once, keeping the relative order of survivors. |
| `v.clear()` | Drop all elements, retaining the buffer. |

These costs assume constant-time element operations. Dropping
an element can release a whole tree of its own.

<details>
<summary><strong>Under the hood</strong> · How much does a vector grow?</summary>

The [standard library](https://doc.rust-lang.org/stable/std/vec/struct.Vec.html#guarantees)
guarantees amortized constant-time pushes. The growth factor can
change. `reserve(k)` requests space for `k` **additional** elements.
Use `try_reserve` if the caller can handle a capacity or allocation
error. `shrink_to_fit` may leave some extra capacity.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Removing elements

`completed.rs`

```rust
fn main() {
    let mut tickets = vec![4, 2, 4, 3, 2];
    tickets.sort_unstable();
    tickets.dedup();
    println!("{tickets:?}"); // => [2, 3, 4]
    println!("{:?}", tickets.binary_search(&3)); // => Ok(1)
    let last = tickets.try_remove(3);
    println!("{last:?}"); // => None
}
```

`dedup` removes adjacent duplicates. Sort first when order
doesn't matter, or use a [set](./20-maps-sets-and-heaps.md) to track the keys already
seen. Binary search needs the same ordering we used to sort.
`try_remove` handles a missing index. `remove` panics there.

Use a stable sort such as `sort_by_key` to keep equal keys in their
original order. `sort_unstable` sorts in place without allocating
and may reorder ties. Both have O(n log n) worst-case time.
A binary search uses O(log n) comparisons.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Serving a queue

`waiting.rs`

```rust
use std::collections::VecDeque;

fn main() {
    let mut line = VecDeque::from(["Ada", "Rae"]);
    line.push_back("Bo");
    println!("{:?}", line.pop_front()); // => Some("Ada")
    println!("{:?}", line.front()); // => Some("Rae")
}
```

`VecDeque` uses a ring buffer. Adding or removing at either end
costs amortized O(1). Its logical sequence can span two physical
slices. `as_slices` borrows both. `make_contiguous` may move
elements to produce one mutable slice.

For a last-in, first-out stack, `Vec::push` and `Vec::pop` already
work at the same end.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [18. Result and error handling](./18-result-and-error-handling.md) · [Contents](./README.md#contents) · [20. Maps, sets and heaps](./20-maps-sets-and-heaps.md) →
