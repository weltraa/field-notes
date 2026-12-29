<a id="readme-top"></a>

## Associative and unordered containers

A **set** answers “Is this key present?” A **map** also stores a
value for each key. For example, a set can tell us whether tea is
on the menu. A map can tell us how many cups we sold.

### Choosing by key

| Goal | Ordered by key | Hash-based |
|---|---|---|
| Unique keys | `std::set` | `std::unordered_set` |
| Keys and values | `std::map` | `std::unordered_map` |
| Repeated keys | `std::multiset` | `std::unordered_multiset` |
| Repeated key-value entries | `std::multimap` | `std::unordered_multimap` |

Use `<set>`, `<map>`, `<unordered_set>` or `<unordered_map>`.
Each header includes the corresponding `multi` version.

- **Ordered containers** support logarithmic lookup and insertion.
  Use `lower_bound(key)` to find the first key that comes at or
  after a boundary in the container's ordering.
- **Unordered containers** offer constant-time lookup on average
  and linear time in the worst case. Iteration order is unspecified.
- For repeated keys, `equal_range(key)` gives the begin and end
  iterators of the matching group. Visiting every match also costs
  time proportional to the number of matches.

Those bounds count operations such as comparisons. Hashing a long
string can itself require reading all its characters.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Counting orders

A missing counter should start at zero. Here `operator[]` gives us
exactly that behavior, and the ordered map prints a sorted report.

`drink_counts.cpp`

```cpp
#include <array>
#include <map>
#include <print>
#include <string_view>

int main()
{
    using namespace std::literals::string_view_literals;
    constexpr std::array orders{"tea"sv, "coffee"sv, "tea"sv};
    std::map<std::string_view, int> counts;

    for (const auto drink : orders) {
        ++counts[drink];
    }

    for (const auto& [drink, count] : counts) {
        std::println("{} {}", drink, count);
        // => coffee 1
        // => tea 2
    }
}
```

The keys borrow string literals that live for the whole program.
Choose `std::string` keys when a map needs to own text read from
a buffer that will be overwritten or destroyed.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading and updating a map

| Expression | When the key is missing |
|---|---|
| `m.contains(key)` | Returns `false`. |
| `m.find(key)` | Returns `m.end()`. |
| `m.at(key)` | Throws `std::out_of_range`. |
| `m[key]` | Inserts the key and value-initializes the mapped object. |
| `m.try_emplace(key, args...)` | Constructs the value in place. An existing entry stays unchanged. |
| `m.insert_or_assign(key, value)` | Inserts the entry. An existing entry gets the new value. |

If we need the value, use `find` once and read `it->second` after
checking the iterator. Using `contains` followed by `at` searches
twice. Arguments to `try_emplace` are still evaluated before the call,
even if the key exists.

<details>
<summary><strong>Under the hood</strong> · What counts as the same key?</summary>

An ordered map treats two keys as equivalent when neither comes
before the other according to its comparator. An unordered map
uses a hash to pick a bucket and an equality test to distinguish
keys in it. Equivalent keys must give the same hash. Different
keys can share a hash.

Growing the bucket table is called **rehashing**. It invalidates
iterators, while references and pointers to surviving elements
remain valid. Use `reserve` before a large batch of insertions
when we can estimate its size.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Flat containers

`std::flat_map` from `<flat_map>` and `std::flat_set` from
`<flat_set>` keep keys sorted in sequence containers. The default
storage uses vectors. A flat map keeps keys and values in separate
sequences.

These adaptors offer logarithmic search and compact storage.
An insertion in the middle can shift many elements and invalidate
handles. Consider them for a table we build once and search often.
Check library support if the headers are unavailable.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [29. Sequence containers](./29-sequence-containers.md) · [Contents](./README.md#contents) · [31. Container adaptors](./31-container-adaptors.md) →
