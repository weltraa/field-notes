<a id="readme-top"></a>

## Methods and arguments

In `'tea'.upcase`, the string is the **receiver** and `upcase` is
the **method** we call on it. When we call a method without writing
a receiver, Ruby uses the current object, `self`.

### Defining and calling a method

A **parameter** names an input in the definition. An **argument**
is the value we pass in a call. Here `cups` is a parameter and `2`
is an argument.

```ruby
# frozen_string_literal: true

def cup_label(cups)
  return 'No cups' if cups.zero?

  cups == 1 ? '1 cup' : "#{cups} cups"
end

p cup_label(0) # => "No cups"
p cup_label(2) # => "2 cups"
```

Ruby returns the last expression the method evaluates. An explicit
`return` lets us leave early. A bare `return` gives the caller `nil`.

| Convention | Example | What it tells us |
|---|---|---|
| `snake_case` | `cup_label` | Separate words with underscores. |
| `?` | `empty?` | Ask a question. |
| `!` | `sort!` | A riskier variant. Here `sort!` changes the array in place. |
| `=` | `price=` | Assign through a [writer method](./12-classes-and-objects.md). |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Positional and keyword arguments

**Positional** arguments go by order. **Keyword** arguments
<sup>Ruby 2.0</sup> go by name. Here we can swap the positions of
`size:` and `drink:` and get the same ticket.

```ruby
def ticket(number, copies = 1, drink:, size: 'small')
  "##{number} · #{copies} × #{size} #{drink}"
end

p ticket(7, drink: 'tea')                    # => "#7 · 1 × small tea"
p ticket(8, 2, size: 'large', drink: 'milk') # => "#8 · 2 × large milk"
```

| Parameter | Meaning |
|---|---|
| `number` | Required positional argument |
| `copies = 1` | Optional positional argument, defaults to `1` |
| `drink:` <sup>Ruby 2.1</sup> | Required keyword |
| `size: 'small'` | Optional keyword, defaults to `'small'` |

Missing `drink:` raises `ArgumentError`. Passing `size: nil` supplies a
value, so Ruby skips the default.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Collecting and expanding arguments

In a definition, `*` collects the remaining positional arguments
into an array and `**` collects the remaining keywords into a hash.

```ruby
def receipt(*items, **options)
  [items, options]
end

p receipt('tea', 'milk', paid: true) # => [["tea", "milk"], {paid: true}]
```

At the call site, the same operators expand collections into
individual arguments.

```ruby
numbers = [9, 2]
details = { drink: 'tea', size: 'large' }
p ticket(*numbers, **details) # => "#9 · 2 × large tea"
```

<details>
<summary><strong>Under the hood</strong> · Why does a hash sometimes count as one argument?</summary>

Ruby separates positional and keyword arguments <sup>Ruby 3.0</sup>.
In `ticket(9, details)`, the hash fills the `copies` slot. Ruby still
needs the `drink:` keyword, so the call fails. In `ticket(9, **details)`,
Ruby reads the keys as keyword names and `copies` keeps its default.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Forwarding arguments

Use `...` <sup>Ruby 2.7</sup> when a method passes all its positional
arguments, keywords and [block](./10-blocks-and-closures.md) along to
another method.

```ruby
def preview(...)
  "Preview · #{ticket(...)}"
end

p preview(10, drink: 'coffee') # => "Preview · #10 · 1 × small coffee"
```

If we need to handle one value ourselves, `def preview(prefix, ...)`
<sup>Ruby 3.0</sup> keeps the first argument in `prefix` and forwards
the rest with `ticket(...)`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [8. Collections](./8-collections.md) · [Contents](./README.md#contents) · [10. Blocks and closures](./10-blocks-and-closures.md) →
