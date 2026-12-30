<a id='top'></a>

## Enumerable and Enumerator

`Enumerable` provides methods for processing a sequence of items.
An `Enumerator` represents an iteration and lets the caller request
the next item.

### Choosing an iterator

Arrays, hashes, ranges and sets include `Enumerable`. Each method
uses the values the collection yields.

| Method | Result |
|---|---|
| `each` | Visits every item for its side effects. |
| `map` | One block result per item. |
| `find` | First matching item, or `nil` by default. |
| `select`, `reject` | Items that pass or fail the test, respectively. |
| `any?`, `all?` | Whether any or all items pass. |
| `group_by` | A hash grouping items by the block result. |
| `tally` <sup>Ruby 2.7</sup> | A hash of occurrence counts. |
| `sum` <sup>Ruby 2.4</sup> | Sum of the items or block results. |
| `reduce` | An accumulated result. |

```ruby
nums = [5, 2, 5, 3]

p nums.find(&:odd?)   # => 5
p nums.select(&:odd?) # => [5, 5, 3]
p nums.map(&:odd?)    # => [true, false, true, true]
p nums.tally          # => {5 => 2, 2 => 1, 3 => 1}
p nums.reduce(1, :*)  # => 150
```

`filter_map` <sup>Ruby 2.7</sup> collects only truthy block results.
To keep `false` and discard just `nil`, use `map` followed by `compact`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Adding enumeration to a class

Include `Enumerable` and define `each` to
[yield](./15-blocks-and-closures.md#calling-a-block-with-yield) the
items in order. Without a block, `enum_for(__method__)` returns an
enumerator for the current method.

```ruby
# Visits the integer positions from zero up to the given limit.
class Positions
  include Enumerable

  def initialize(limit)
    @limit = limit
  end

  def each(&)
    return enum_for(__method__) unless block_given?

    @limit.times(&)
    self
  end
end

positions = Positions.new(4)
p positions.find(&:odd?) # => 1
p positions.each.to_a    # => [0, 1, 2, 3]
```

`find` calls `each` with a block. The anonymous `&` <sup>Ruby 3.1</sup>
forwards the block to `times`. The test fails at `0` and succeeds at
`1`, so `find` stops before the remaining positions are visited.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Enumerators

Calling `each` without a block on an array gives an `Enumerator`.
`peek` previews the next item and `next` consumes it.

```ruby
items = %i[x y]
cursor = items.each

p cursor.peek # => :x
p cursor.next # => :x
p cursor.next # => :y

cursor.rewind
p cursor.next # => :x
p items.each_with_index.to_a # => [[:x, 0], [:y, 1]]
```

After the last item, `next` raises `StopIteration`. `rewind` restarts
the iteration. To visit items together with their zero-based indexes,
use `each_with_index`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Lazy evaluation

`lazy` <sup>Ruby 2.0</sup> delays work until the caller requests items.
This lets us process an endless [range](./10-arrays-and-ranges.md#ranges)
one value at a time.

```ruby
squares = (1..).lazy.select(&:even?).map { |n| n * n }
p squares.take(3).force # => [4, 16, 36]
```

`take(3)` limits the output and `force` collects it into an array.
Here the search stops at `6`. A filter that never finds enough matches
can still run forever on an endless input.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [16. Procs and lambdas](./16-procs-and-lambdas.md) ·
[Contents](./README.md#contents) ·
[18. Classes and objects](./18-classes-and-objects.md) →
