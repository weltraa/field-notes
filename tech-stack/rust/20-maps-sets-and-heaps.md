<a id="readme-top"></a>

## Maps, sets and heaps

Which drink sold most often? Did we already serve this ticket?
Which order is due next? The operation we repeat most often
usually tells us which collection to choose.

### Choosing by key

| Collection | Question | Typical cost |
|---|---|---|
| `HashMap<K, V>` | What value belongs to this key? | Expected O(1) lookup |
| `BTreeMap<K, V>` | Which keys fall in this interval? | O(log n) search, then visit the results in order |
| `HashSet<T>` | Have we seen this value? | Expected O(1) membership |
| `BTreeSet<T>` | Which distinct values occur in sorted order? | O(log n) membership |
| `BinaryHeap<T>` | Which item has the highest priority? | O(1) peek, O(log n) pop |

Here *n* counts entries. A hash lookup can degrade to O(n) if
many keys collide. Hashing or comparing a long string can itself
take time proportional to its length. For a small list, scanning
a [slice](./13-tuples-arrays-and-slices.md) can cost less than
building another index.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Counting with one lookup

`sales.rs`

```rust
use std::collections::HashMap;

fn main() {
    let mut sales = HashMap::new();
    for drink in ["tea", "coffee", "tea"] {
        *sales.entry(drink).or_insert(0_u32) += 1;
    }
    println!("{:?}", sales.get("tea")); // => Some(2)
    println!("{:?}", sales.get("mint")); // => None
}
```

`entry` represents an occupied or vacant slot. `or_insert` returns
a mutable reference to the existing or newly inserted counter.
Use `or_insert_with` to defer expensive construction or
`or_default` when the default is the right initial value.

`HashMap<String, V>` accepts `get("tea")` without allocating a new
key. `entry` takes an owned key because it might insert it. The
two operations have different ownership needs.

<details>
<summary><strong>Under the hood</strong> · Can we print a hash map in a predictable order?</summary>

Its iteration order is unspecified. The current implementation
can visit empty buckets too, making iteration O(capacity).
For occasional reports, sort the keys. If we repeatedly ask for
sorted ranges, use a tree.

Hash keys need [`Eq` and `Hash`](./23-standard-traits-and-conversions.md). Equal keys must hash
equally. Changing the part that determines a stored key's hash
or ordering breaks the collection's assumptions.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reporting distinct values

`visits.rs`

```rust
use std::collections::BTreeSet;

fn main() {
    let mut served = BTreeSet::from([12, 15, 11]);
    println!("{}", served.insert(12)); // => false
    let range: Vec<_> = served.range(11..15).copied().collect();
    println!("{range:?}"); // => [11, 12]
}
```

`insert` on a set tells us whether the value was new.
`intersection`, `union` and `difference` iterate over values
common to both sets, in either set or only in the first.
Here `collect` allocates a vector for display. A loop can visit
the range directly.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Taking the next job

`due.rs`

```rust
use std::cmp::Reverse;
use std::collections::BinaryHeap;

fn main() {
    let mut jobs = BinaryHeap::new();
    jobs.push(Reverse((15, "pack")));
    jobs.push(Reverse((10, "bake")));
    if let Some(Reverse((minute, job))) = jobs.pop() {
        println!("{minute} {job}"); // => 10 bake
    }
}
```

A heap puts the greatest value first. `Reverse` turns the earliest
minute into the highest priority. Ties compare the second field
of the tuple. Use a sequence number there for arrival order.
Iterating over a heap doesn't visit jobs in priority order.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [19. Vectors and queues](./19-vectors-and-queues.md) · [Contents](./README.md#contents) · [21. Generics](./21-generics.md) →
