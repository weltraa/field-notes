<a id='top'></a>

## Unordered containers

An **unordered container** <sup>C++11</sup> uses a hash function to
locate a bucket and an equality predicate to identify a key. Iteration
order is unspecified and can change after an insertion.

### Choosing a hash table

| Key policy | Sets | Maps |
|---|---|---|
| Unique | `std::unordered_set` | `std::unordered_map` |
| Repeated | `std::unordered_multiset` | `std::unordered_multimap` |

Use `<unordered_set>` for sets and `<unordered_map>` for maps.
`std::unordered_map` shares the [lookup and update operations][map] of
`std::map`, but has no `lower_bound`. With repeated keys, `equal_range`
gives all matches.

[map]: ./34-associative-containers.md#reading-and-updating-a-map

Finding a key or inserting one element takes constant time on average
and linear time in the worst case. The cost of computing a hash also
matters. Hashing a long string can require reading every character.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Hashing and equality

Equivalent keys must produce equal hashes. Distinct keys can share a
hash, a **collision** that the equality test resolves. When customizing
equality, use a matching hash function. Both must remain consistent
while the keys are stored.

```cpp
#include <print>
#include <string>
#include <unordered_map>

int main()
{
    std::unordered_map<std::string, int> ids;
    ids.reserve(2);
    ids.try_emplace("left", 1);
    ids.try_emplace("right", 2);

    if (const auto it = ids.find("right"); it != ids.end()) {
        std::println("{}", it->second); // => 2
    }
    std::println("{}", ids.contains("center")); // => false
}
```

`std::string` keys own their characters. A `std::string_view` key
borrows text that must stay alive and unchanged. Reusing a buffer can
change the key's hash or leave the view dangling.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Buckets and rehashing

The **load factor** is the number of elements divided by the number
of buckets. As a table grows, it may **rehash** to keep the load factor
within its limit.

- `reserve(n)` requests enough buckets for `n` elements at the current
  maximum load factor. Call it before a large batch of insertions.
- `rehash(n)` requests at least `n` buckets and enough for the current
  elements. Rebuilding the table takes linear time on average and
  quadratic time in the worst case.
- Rehashing invalidates iterators. Pointers and references to surviving
  elements remain valid. Erasing a single element invalidates handles
  to that element only.

Save iterators after reserving and reacquire them if a later insertion
causes another rehash.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [34. Associative containers](./34-associative-containers.md) ·
[Contents](./README.md#contents) ·
[36. Container adaptors](./36-container-adaptors.md) →
