<a id='top'></a>

## Pattern matching

### Matching and binding

`case` with `in` checks the structure of a value and binds matching
parts to local variables. This syntax was experimental in
<sup>Ruby 2.7</sup> and became stable in <sup>Ruby 3.0</sup>.

```ruby
data = { x: 3, y: 4, label: 'A' }

case data
in { x: Integer => x, y: Integer => y } if x.positive?
  p [x, y] # => [3, 4]
else
  puts 'No match'
end
```

`Integer => x` checks the value against `Integer` and binds it to `x`.
The `if` **guard** runs after the pattern matches. If the guard fails,
Ruby tries the next branch. With no matching branch and no `else`,
Ruby raises `NoMatchingPatternError`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Array and hash patterns

| Pattern | Meaning |
|---|---|
| `[first, last]` | Match exactly two elements and bind both. |
| `[first, *rest]` | Bind the first element and collect the rest. |
| `{ x: }` | Require the symbol key `:x` and bind its value to `x`. |
| `{ x: ^target }` | Match against the existing value of `target`. |
| `{ x:, **rest }` | Collect all other entries in `rest`. |
| `{ x:, **nil }` | Require `:x` and reject any additional keys. |

A nonempty hash pattern allows extra keys by default. The empty
pattern `{}` matches only an empty hash. Use `^` to **pin** an
existing variable. A plain variable name would bind the incoming value.

The standalone forms became stable in <sup>Ruby 3.1</sup>. Use `in`
for a boolean test and `=>` to extract values or raise on failure.

```ruby
target = 3
point = { x: 3, y: 4 }

p (point in { x: ^target }) # => true
point => { y: }
p y # => 4
```

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Matching custom objects

An array pattern asks an object for `deconstruct`, which must return
an array. A hash pattern calls `deconstruct_keys(keys)`, which must
return a hash. These methods control which parts of an object a
pattern can inspect.

```ruby
# Exposes coordinates for positional and named patterns.
class Point
  def initialize(horizontal, vertical)
    @x = horizontal
    @y = vertical
  end

  def deconstruct
    [@x, @y]
  end

  def deconstruct_keys(keys)
    fields = { x: @x, y: @y }
    keys ? fields.slice(*keys) : fields
  end
end

point = Point.new(3, 4)
p (point in Point[3, 4])     # => true
p (point in Point(x: 3))     # => true
p (point in { x: 3, **nil }) # => false
```

Ruby passes an array of requested keys when it can. It passes `nil`
when it needs all keys, including for `**rest` and `**nil`. An explicit
class such as `Point` adds a `Point === point` check before deconstruction.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [12. Control flow](./12-control-flow.md) ·
[Contents](./README.md#contents) ·
[14. Methods and arguments](./14-methods-and-arguments.md) →
