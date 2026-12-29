<a id="readme-top"></a>

## Control flow

Control flow determines which expressions run, how often they run
and when we stop. Most of these choices also give us a value.

### `if`, `elsif` and `unless`

Ruby runs the first branch whose condition is [truthy](./2-objects-and-data-types.md#booleans-nil-and-truthiness).
The last expression in that branch becomes the result. If no branch
runs and we omit `else`, the result is `nil`.

```ruby
# frozen_string_literal: true

minutes = 12
status = if minutes.zero?
           'Ready'
         elsif minutes <= 5
           'Almost ready'
         else
           'In progress'
         end

puts status # => In progress
```

For a short action, put the condition at the end. Use `unless` for
a simple negative condition, as in `puts 'Ready' unless busy`.
Prefer `if` when there is an `else` branch.

A **guard clause** lets us leave a method early and keeps the usual
path easy to read.

```ruby
def receipt(items)
  return 'Empty cart' if items.empty?

  items.join(', ')
end

puts receipt([])          # => Empty cart
puts receipt(%w[tea pie]) # => tea, pie
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### `case` and `when`

Use `case` to compare one value against several choices. Ruby stops
at the first matching `when`. No `break` is needed.

```ruby
cups = 4
box = case cups
      when 1, 2
        :small
      when 3..6
        :medium
      else
        :large
      end

p box # => :medium
```

| Choice | What matches? |
|---|---|
| `when :tea, :coffee` | Either symbol |
| `when 3..6` | A number from 3 through 6, inclusive |
| `when /tea/i` | Text containing “tea” in any letter case |
| `when Integer` | An integer |

Each test works like `choice === value`. In our example,
`(3..6) === cups` returns `true`. The range performs the check.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Pattern matching

Use `case` with `in` when we need to check the **shape** of a value
and pull out some of its parts. This syntax was experimental in
<sup>Ruby 2.7</sup> and became stable in <sup>Ruby 3.0</sup>.

```ruby
order = { drink: 'tea', count: 2, paid: true }

case order
in { drink: String => name, count: Integer => quantity } if quantity.positive?
  puts "#{quantity} cups of #{name}" # => 2 cups of tea
else
  puts 'Invalid order'
end
```

The pattern checks two keys and stores their values in `name` and
`quantity`. The `if` guard then checks the quantity. Extra keys such
as `:paid` are allowed. Add `**nil` inside the braces to reject them.

| Pattern | What does it do? |
|---|---|
| `[first, last]` | Match exactly two elements and bind both names |
| `[first, *rest]` | Match at least one element and collect the rest |
| `{ drink: }` | Require `:drink` and bind its value to `drink` |
| `{ drink: ^favorite }` | Compare with the existing value of `favorite` |

**What if nothing matches?** A `case/in` without `else` raises
`NoMatchingPatternError`. The one-line forms became stable in
<sup>Ruby 3.1</sup>. Use `(order in { paid: true })` for a boolean
or `order => { drink: }` to extract `drink` and raise on failure.

<details>
<summary><strong>Under the hood</strong> · Can a pattern match a custom object?</summary>

An array pattern asks the object for `deconstruct`. A hash pattern
asks for `deconstruct_keys`. A class can implement these methods to
expose selected values for matching. For example, a point can offer
`[x, y]` for positional matching and `{ x: x, y: y }` for named fields.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Loops and early exits

| Form | When should we use it? |
|---|---|
| `items.each { \|item\| ... }` | Visit every item |
| `3.times { \|i\| ... }` | Repeat three times with indices `0`, `1` and `2` |
| `while condition` | Repeat while the condition is truthy |
| `until condition` | Repeat while the condition is falsy |
| `loop do ... end` | Decide inside the loop when to leave |

**Which order can we serve next?** Skip cancelled orders and stop
as soon as we find one we can serve. `queue.shift` removes and
returns the first order. It returns `nil` when the queue is empty.

```ruby
queue = %i[cancelled tea coffee]

drink = loop do
  next_order = queue.shift
  break if next_order.nil?
  next if next_order == :cancelled

  break next_order
end

p drink # => :tea
p queue # => [:coffee]
```

| Keyword | Effect in a loop |
|---|---|
| `next` | Skip the rest of this iteration |
| `break value` | Leave the loop and return `value` from it |
| `redo` | Restart this iteration without advancing or retesting |
| `return value` | Leave the enclosing method |

Prefer [`each`](./11-enumeration.md) over `for item in items`. A
`for` loop leaves its loop variable in the surrounding scope. A
block parameter belongs to the block.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [4. Operators and expressions](./4-operators-and-expressions.md) · [Contents](./README.md#contents) · [6. Numbers and arithmetic](./6-numbers-and-arithmetic.md) →
