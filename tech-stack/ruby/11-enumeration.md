<a id="readme-top"></a>

## Enumeration

**Iteration** means visiting items one at a time. Use `each` when
we have work to do for every item, `map` when we want one result
per item and `find` when the first match is enough.

### Choosing an iterator

The `Enumerable` module gives arrays, hashes, ranges and other
[collections](./8-collections.md) a common set of methods.

```ruby
# frozen_string_literal: true

prices = [5, 2, 5, 3]

p prices.find(&:odd?)   # => 5
p prices.select(&:odd?) # => [5, 5, 3]
p prices.map(&:odd?)    # => [true, false, true, true]
p prices.tally          # => {5 => 2, 2 => 1, 3 => 1}
```

| Goal | Method | Result for `prices` |
|---|---|---|
| Test whether any item is even | `any?(&:even?)` | `true` |
| Test whether all are even | `all?(&:even?)` | `false` |
| Drop even items | `reject(&:even?)` | `[5, 5, 3]` |
| Group by the result of a test | `group_by(&:even?)` | `{false => [5, 5, 3], true => [2]}` |
| Add the items | `sum` <sup>Ruby 2.4</sup> | `15` |
| Multiply, starting from `1` | `reduce(1, :*)` | `150` |

`tally` <sup>Ruby 2.7</sup> counts occurrences. `filter_map`
<sup>Ruby 2.7</sup> collects the block results and skips `nil`
and `false`. Here the `if` returns `nil` for prices below `5`.

```ruby
discounted = prices.filter_map { |price| price - 1 if price >= 5 }
p discounted # => [4, 4]
```

If `false` is a result we need, use `map` and remove just the
`nil` values with `compact`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Adding enumeration to a class

Suppose a queue should serve tickets in order. Define `each` to
[yield](./10-blocks-and-closures.md#calling-a-block-with-yield) each
ticket and include `Enumerable` to get methods like `find`.

```ruby
# Issues consecutive ticket numbers.
class TicketQueue
  include Enumerable

  def initialize(first, last)
    @numbers = first..last
  end

  def each(&)
    return enum_for(__method__) unless block_given?

    @numbers.each(&)
    self
  end
end

queue = TicketQueue.new(41, 43)
p queue.find(&:even?) # => 42
p queue.to_a          # => [41, 42, 43]
```

- With a block, `&` <sup>Ruby 3.1</sup> passes it directly to the
  range's `each`. After visiting every number, we return the queue.
- Without a block, `enum_for(__method__)` returns an `Enumerator`
  for the current method, `each`.

<details>
<summary><strong>Under the hood</strong> · How does <code>find</code> know which tickets to check?</summary>

`Enumerable#find` calls our `each` with a block. When `each` yields
`41`, the test fails. At `42` it succeeds, so `find` ends the search
before `each` reaches `43`. The same search works on any collection
that yields its items this way.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Enumerators

An `Enumerator` lets the caller decide when to ask for another
item. `peek` shows the next value without consuming it.

```ruby
tickets = queue.each
p tickets.peek # => 41
p tickets.next # => 41
p tickets.next # => 42

tickets.rewind
p tickets.next # => 41
```

Once we have read `43`, another `next` raises `StopIteration`.
If we just need every item and its position, use `each_with_index`.
The index starts at zero.

```ruby
p queue.each_with_index.to_a # => [[41, 0], [42, 1], [43, 2]]
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Lazy evaluation

Suppose we need the squares of the first three even numbers.
An endless range has no last item, so an ordinary `select` would
keep looking forever.

```ruby
squares = (1..).lazy.select(&:even?).map { |number| number * number }
p squares.take(3).force # => [4, 16, 36]
```

1. `lazy` <sup>Ruby 2.0</sup> delays the work until we request items.
2. `select` passes on even numbers and `map` squares them.
3. `take(3)` limits the output. `force` collects it into an array.

Here the search stops at `6`. A limit on results can still leave
us waiting forever if the filter can never find enough matches.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [10. Blocks and closures](./10-blocks-and-closures.md) · [Contents](./README.md#contents) · [12. Classes and objects](./12-classes-and-objects.md) →
