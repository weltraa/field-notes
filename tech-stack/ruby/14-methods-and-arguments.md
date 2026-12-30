<a id='top'></a>

## Methods and arguments

In `'abc'.upcase`, the string is the **receiver** and `upcase` is the
**method**. When a call omits the receiver, Ruby uses the current
object, `self`.

### Defining and calling a method

A **parameter** names an input in a definition. An **argument** is
the value supplied in a call.

```ruby
def square(num)
  num * num
end

p square(4) # => 16
```

`num` is the parameter and `4` is the argument. Ruby returns the last
expression the method evaluates. An explicit `return` exits early.
A bare `return` gives the caller `nil`.

| Naming convention | Meaning |
|---|---|
| `snake_case` | Separate words with underscores. |
| `empty?` | Ask a question. |
| `sort!` | Signal a riskier variant. Here it sorts in place. |
| `size=` | Define a writer called through `obj.size = value`. |

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Positional and keyword arguments

**Positional arguments** match parameters in order. **Keyword arguments**
<sup>Ruby 2.0</sup> match by name, so their order can change.

```ruby
def measure(value, factor = 1, unit:, offset: 0)
  [(value * factor) + offset, unit]
end

p measure(4, unit: :cm)               # => [4, :cm]
p measure(4, 2, offset: 1, unit: :cm) # => [9, :cm]
```

| Parameter | Meaning |
|---|---|
| `value` | Required positional argument. |
| `factor = 1` | Optional positional argument. |
| `unit:` <sup>Ruby 2.1</sup> | Required keyword. |
| `offset: 0` | Optional keyword. |

Omitting a required argument raises `ArgumentError`. A default applies
only when the argument is omitted. Passing `nil` supplies a value.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Collecting and expanding arguments

In a definition, `*args` collects positional arguments into an array
and `**options` collects keywords into a hash. In a call, `*` and `**`
expand those collections.

```ruby
def collect(*args, **options)
  [args, options]
end

nums = [3, 4]
opts = { round: true }

p collect(*nums, **opts) # => [[3, 4], {round: true}]
p collect(nums, opts)    # => [[[3, 4], {round: true}], {}]
```

Ruby separates positional and keyword arguments <sup>Ruby 3.0</sup>.
When a method declares keywords, a positional hash stays positional.
If a method declares no keywords, Ruby can pass keywords as a final
positional hash. Use `**nil` to reject keywords explicitly.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Forwarding arguments

`...` <sup>Ruby 2.7</sup> forwards positional arguments, keywords and
the caller's [block](./15-blocks-and-closures.md).

```ruby
def transform(value, factor: 1)
  yield(value * factor)
end

def apply(...)
  transform(...)
end

p(apply(3, factor: 2) { |n| n + 1 }) # => 7
```

A leading parameter, as in `def apply(label, ...)` <sup>Ruby 3.0</sup>,
keeps the first argument in `label` and forwards the rest. To forward
only the block, use `&` <sup>Ruby 3.1</sup> in both the definition and
the call. To reject a block, use `&nil` <sup>Ruby 4.1</sup> in the
definition. Passing one then raises `ArgumentError`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [13. Pattern matching](./13-pattern-matching.md) ·
[Contents](./README.md#contents) ·
[15. Blocks and closures](./15-blocks-and-closures.md) →
