<a id='top'></a>

## Associative containers

An **ordered associative container** <sup>C++98</sup> keeps keys in
the order defined by a comparator. A set stores keys. A map associates
each key with a value.

### Choosing by key

| Container | Header | Contents |
|---|---|---|
| `std::set` | `<set>` | Unique keys. |
| `std::multiset` | `<set>` | Keys with repetitions. |
| `std::map` | `<map>` | One value per key. |
| `std::multimap` | `<map>` | Multiple entries per key. |

Two keys are **equivalent** when neither precedes the other under the
comparator. It must define a strict weak ordering and stay consistent
for keys stored in the container.

Finding a key or inserting one element without a hint takes logarithmic
time. `lower_bound(key)` finds the first element that does not precede
the key. `equal_range(key)` gives a pair of iterators spanning all
matches. Visiting those matches adds work proportional to their count.

Insertion preserves iterators and references to existing elements.
Erasing an element invalidates only handles to that element. For
average constant-time lookup without sorted traversal, consider an
[unordered container](./35-unordered-containers.md).

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Reading and updating a map

`operator[]` inserts a missing key and value-initializes its mapped
object. With an integer counter this starts the count at zero.

```cpp
#include <array>
#include <map>
#include <print>

int main()
{
    constexpr std::array nums{3, 1, 3};
    std::map<int, int> counts;

    for (const int n : nums) {
        ++counts[n];
    }

    for (const auto& [key, count] : counts) {
        std::println("{} {}", key, count);
        // => 1 1
        // => 3 2
    }
}
```

| Call | Effect |
|---|---|
| `m.contains(k)` <sup>C++20</sup> | Test membership. |
| `m.find(k)` | Return an iterator or `m.end()`. |
| `m.at(k)` | Throw `std::out_of_range` if absent. |
| `m.try_emplace(k, args...)` <sup>C++17</sup> | Construct only if absent. |
| `m.insert_or_assign(k, v)` <sup>C++17</sup> | Insert or replace a value. |

Use `find` once and check the iterator before reading `it->second`.
`contains` followed by `at` performs two lookups. Arguments to
`try_emplace` are evaluated even when the entry already exists.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Flat containers

`std::flat_map` and `std::flat_set` <sup>C++23</sup> adapt sequence
containers to store sorted keys. Their defaults use vectors. A flat
map keeps keys and values in separate sequences at matching indexes.

```cpp
#include <flat_map>
#include <flat_set>
#include <print>

int main()
{
    const std::flat_map<int, char> labels{{2, 'b'}, {1, 'a'}};
    const std::flat_set<int> ids{3, 1, 2};

    std::println("{}", labels.at(1)); // => a
    std::println("{}", *ids.lower_bound(2)); // => 2
}
```

Lookup takes logarithmic time. Inserting or erasing one element can
take linear time and invalidate existing positions. These adaptors
suit compact tables built once and searched often. The corresponding
`flat_multimap` and `flat_multiset` allow equivalent keys.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [33. Sequence containers](./33-sequence-containers.md) ·
[Contents](./README.md#contents) ·
[35. Unordered containers](./35-unordered-containers.md) →
