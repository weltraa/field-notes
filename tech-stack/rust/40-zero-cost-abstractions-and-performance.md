<a id="readme-top"></a>

## Zero-cost abstractions and performance

A report must total all qualifying orders. Will a chain of
iterator calls create several lists? Will a loop
make it faster? First compare the work and check that both versions
answer the same question.

### Comparing a loop and an iterator

`order_totals.rs`

```rust
fn by_loop(prices: &[u32], budget: u32) -> u64 {
    let mut total = 0;
    for &price in prices {
        if price <= budget {
            total += u64::from(price);
        }
    }
    total
}

fn by_iterator(prices: &[u32], budget: u32) -> u64 {
    prices
        .iter()
        .copied()
        .filter(|&price| price <= budget)
        .map(u64::from)
        .sum()
}

fn main() {
    let prices = [200, 100, 125, 50];
    for limit in [0, 125, 200] {
        assert_eq!(by_loop(&prices, limit), by_iterator(&prices, limit));
    }
    assert_eq!(by_iterator(&[], 200), 0);
    println!("{}", by_iterator(&prices, 125)); // => 275
}
```

Both versions visit *n* prices, use O(1) extra storage and create
no intermediate collection. Both assume the total fits in `u64`.
For unbounded input consider [`try_fold`](./26-iterators-and-functional-programming.md#stopping-on-failure)
with checked addition.

A **zero-cost abstraction** lets us express the same operation
at a higher level without requiring extra runtime machinery.
The compiler can inline the adapters and specialize the closure.
Rust doesn't promise identical machine code or timings.

<details>
<summary><strong>Under the hood</strong> · Which costs can survive optimization?</summary>

A generic iterator carries state, including its position and
captures. In optimized builds that state can stay in registers.
`collect::<Vec<_>>()` asks for an owned collection. A `String`
clone can copy every byte. An indirect call can limit inlining.
Changing the spelling of a loop won't remove work the caller
actually needs.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Spending memory deliberately

| Operation on *n* items | Cost to look for | Alternative when the result permits it |
|---|---|---|
| `names.clone()` for `Vec<String>` | A new element buffer and copies of owned text | Borrow `&[String]` or move the vector. |
| `text.to_owned()` on `&str` | O(n) byte copy for a new string | Return a [slice](./14-strings-and-utf-8.md) or [`Cow`](./27-smart-pointers.md#copying-only-on-a-change). |
| Repeated `Vec::remove(0)` until empty | O(n²) total shifts | Use [`VecDeque`](./19-vectors-and-queues.md#serving-a-queue) or consume an iterator. |
| Sort all entries to find one minimum | O(n log n) worst case | A single `min_by_key` scan takes O(n). |
| Hash lookup for each of many queries | Build and store an index, then hash each key | Compare with a sorted slice and binary search for stable data. |
| One shared atomic update per item | Contention at each update | [Combine local counts](./35-shared-state-send-and-sync.md#choosing-an-ordering) after workers finish. |

Watch retained capacity too. Reusing a large scratch buffer avoids
allocations but can keep the peak request's storage for the life
of a worker. A borrowed substring can keep its entire source alive.
Sometimes copying a small answer lets us free far more memory.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Timing the right work

Suppose a report needs to know whether a particular ticket was
sold. We can time many lookups against one prepared input. Keep
setup and terminal output outside the measured interval.

`lookup.rs`

```rust
use std::hint::black_box;
use std::time::Instant;

fn main() {
    let sold: Vec<u32> = (0..10_000).collect();
    let queries = [0, 9_999, 10_000, 5_000];
    let start = Instant::now();
    let mut hits = 0;
    for _ in 0..1_000 {
        for key in black_box(queries) {
            hits += usize::from(black_box(&sold).binary_search(&key).is_ok());
        }
    }
    let elapsed = start.elapsed();
    println!("{hits} hits"); // => 3000 hits
    eprintln!("4,000 lookups took {elapsed:?}"); // Elapsed time varies.
}
```

Compile with optimization for a first measurement.

```sh
rustc --edition=2024 -O lookup.rs
./lookup
```

`Instant` measures elapsed time. [`black_box`](https://doc.rust-lang.org/stable/std/hint/fn.black_box.html)
discourages the optimizer from precomputing the answer. Its
effect is best effort. One run with four repeated keys can favor
warm caches and predictable branches.

1. Compare answers first, including misses, duplicates and empty
   input. Count the same thing in both versions.
2. Replay representative queries at several sizes and hit rates.
   Time construction separately, then include it if each request
   builds a new index.
3. Use the same [release settings](./2-compilation-and-cargo.md#building-for-speed), machine
   and input. Warm up, repeat and report the spread.
4. Profile where time goes. Count allocations and peak live bytes
   separately from elapsed time. Recheck the end-to-end workload.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Trading build time for runtime

| Choice | Possible benefit | Cost to measure |
|---|---|---|
| [Generics](./21-generics.md) | Specialize and inline calls. | Build time and repeated machine code |
| [Trait objects](./24-trait-objects-and-dispatch.md) | Share one implementation across input types. | Indirect calls and fewer inlining opportunities |
| `#[inline]` | Encourage inlining across a call boundary. | Larger code and instruction cache pressure |
| Link-time optimization in a Cargo profile | Optimize across crate boundaries. | Slower links and more build memory |

Compiler hints are requests. For a specific target we can inspect
assembly with `rustc --edition=2024 -O --emit=asm lookup.rs`.
A missing bounds check in one build is an observation about that
build. Keep safe indexing or iteration unless a measured problem
justifies a carefully reviewed [unsafe boundary](./37-unsafe-rust.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [39. Designing idiomatic APIs](./39-designing-idiomatic-apis.md) · [Contents](./README.md#contents)
