<a id="readme-top"></a>

## Collections

| Use | When we need | Example |
|---|---|---|
| `Range` | The bounds of an interval | `1..5` |
| `Array` | Items in order, including duplicates | `%w[tea tea milk]` |
| `Hash` | A value for each key | `{ tea: 2, milk: 1 }` |
| `Set` | Distinct items | `Set[:tea, :milk]` |

### Ranges

Two dots include the end. Three dots leave it out. Both include
the start when we give one.

```ruby
# frozen_string_literal: true

p (1..4).to_a       # => [1, 2, 3, 4]
p (1...4).to_a      # => [1, 2, 3]
p (1..4).cover?(4)  # => true
p (1...4).cover?(4) # => false
```

| Range | Meaning | Example |
|---|---|---|
| `18..` <sup>Ruby 2.6</sup> | From 18 onward | `(18..).cover?(21)` |
| `..17` <sup>Ruby 2.7</sup> | Up to and including 17 | `(..17).cover?(12)` |

**Which test?** `cover?` checks the bounds. With strings, `include?`
checks the sequence of values. The string `'bat'` sorts between `'a'`
and `'z'`, yet stepping from `'a'` to `'z'` only visits single letters.

```ruby
letters = 'a'..'z'
p letters.cover?('bat')   # => true
p letters.include?('bat') # => false
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Arrays

Indexes start at `0`. A negative index counts from the end, so
`-1` means the last item. Use `%w[tea milk]` as shorthand for
`['tea', 'milk']` and `%i[tea milk]` <sup>Ruby 2.0</sup> for
`[:tea, :milk]`.

```ruby
menu = %w[tea milk coffee]
p menu[0]                  # => "tea"
p menu[-1]                 # => "coffee"
p menu[1..]                # => ["milk", "coffee"]
p menu[9]                  # => nil
p menu.fetch(9, 'unknown') # => "unknown"
```

Use `fetch(9)` without a fallback to raise `IndexError` if the
index is out of bounds.

| Operation | At the beginning | At the end |
|---|---|---|
| Add an item | `menu.unshift('water')` | `menu << 'water'` |
| Remove and return an item | `menu.shift` | `menu.pop` |

<details>
<summary><strong>Under the hood</strong> · Why did changing one row change every row?</summary>

`Array.new(2, [])` builds one inner array and puts a reference to it
in both slots. Give `Array.new` a block to create a fresh array for
each slot.

```ruby
rows = Array.new(2) { [] }
rows[0] << 'tea'
p rows # => [["tea"], []]
```

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Hashes

A hash looks up values by key and iterates in insertion order.
The shorthand `tea: 2` uses the [symbol](./7-strings-symbols-and-regexp.md#symbols)
`:tea` as its key.

```ruby
order = { tea: 2, milk: nil, customer: { name: 'Ada' } }
p order[:tea]                 # => 2
p order['tea']                # => nil
p order.key?(:milk)           # => true
p order.fetch(:milk, 0)       # => nil
p order.fetch(:coffee, 0)     # => 0
p order.dig(:customer, :name) # => "Ada"
```

- `fetch` uses its fallback only for a **missing key**. Without
  one, a missing key raises `KeyError`.
- `dig` <sup>Ruby 2.3</sup> follows a path through nested hashes and
  arrays. A `nil` along the way ends the search. Trying to dig into
  a number raises `TypeError`.
- `order[:tea] = 3` updates the order. `order.merge(tea: 3)` builds
  a new hash with the change.

For a counter, `Hash.new(0)` lets us start every count at zero.
Reading a missing key returns the default. Assignment stores the count.

```ruby
counts = Hash.new(0)
counts[:tea] += 1
p counts[:tea] # => 1
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Sets

A set keeps each distinct item once. `Set` is part of Ruby's core
<sup>Ruby 4.0</sup>. Before Ruby 3.2, use `require 'set'` to load it.

```ruby
hot = Set[:tea, :coffee]
cold = Set[:tea, :water]
hot.add(:tea)

p hot.size             # => 2
p hot.include?(:water) # => false
p (hot & cold).to_a    # => [:tea]
p (hot - cold).to_a    # => [:coffee]
```

Use `&` for the items in both sets, `|` for all items in either set
and `-` for the items only in the first set. Use `add` or `delete` to
change an existing set.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [7. Strings, symbols and regular expressions](./7-strings-symbols-and-regexp.md) · [Contents](./README.md#contents) · [9. Methods and arguments](./9-methods-and-arguments.md) →
