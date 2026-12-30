<a id='top'></a>

## Hashes and sets

### Hashes

A **hash** associates each key with a value and iterates in insertion
order. The shorthand `x: 3` uses the symbol `:x` as its key.

```ruby
point = { x: 3, y: nil, style: { color: 'blue' } }

p point[:x]                 # => 3
p point['x']                # => nil
p point.key?(:y)            # => true
p point.fetch(:y, 0)        # => nil
p point.fetch(:z, 0)        # => 0
p point.dig(:style, :color) # => "blue"
```

- `key?` tests whether the key exists, even when its value is `nil`.
- `fetch` uses its fallback only for a missing key. Without a fallback
  or block, a missing key raises `KeyError`.
- `dig` <sup>Ruby 2.3</sup> follows keys or indexes through nested
  collections. It stops at `nil`. Trying to dig further into a value
  without a `dig` method raises `TypeError`.

`point[:x] = 4` updates the hash. `point.merge(x: 4)` returns a new hash
with the replacement. `merge!` updates the receiver.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Default values

`Hash.new(0)` returns zero for a missing key. Reading the default leaves
the hash unchanged. An assignment such as `counts[:a] += 1` stores the
new value.

A mutable default such as `Hash.new([])` is shared across missing keys.
Use a block to create and store a separate value for each new key.

```ruby
groups = Hash.new { |hash, key| hash[key] = [] }
groups[:odd] << 3
groups[:even] << 4

p groups[:odd]  # => [3]
p groups[:even] # => [4]
```

`fetch` ignores the hash's default value and default block.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Sets

A **set** keeps each distinct element once. `Set` became a core class
in <sup>Ruby 4.0</sup>. Before Ruby 3.2, load it with `require 'set'`.

```ruby
a = Set[1, 2]
b = Set[2, 3]
a.add(2)

p a.size            # => 2
p a.include?(3)     # => false
p (a & b).to_a      # => [2]
p (a | b).to_a.sort # => [1, 2, 3]
p (a - b).to_a      # => [1]
```

`&` gives the intersection, `|` the union and `-` the difference.
Use `add` and `delete` to change an existing set.

Sets and hashes use [`hash` and `eql?`][equality] by default.
Keep an object's hash value stable while it serves as a key or set
element.

[equality]: ./04-identity-and-mutability.md#identity-and-equality

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [10. Arrays and ranges](./10-arrays-and-ranges.md) ·
[Contents](./README.md#contents) ·
[12. Control flow](./12-control-flow.md) →
