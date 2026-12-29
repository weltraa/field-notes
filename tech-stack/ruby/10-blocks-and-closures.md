<a id="readme-top"></a>

## Blocks and closures

A **block** is a piece of code we pass to a method. The method
decides when to run it, how often and which values to pass in.

### Writing a block

Use braces for a short block and `do` and `end` for multiple lines.
Write the names of the values we receive between `|` characters.

```ruby
# frozen_string_literal: true

prices = [3, 5]
doubled = prices.map { |price| price * 2 }
p doubled # => [6, 10]

prices.each do |price|
  puts "Price: #{price}"
  # => Price: 3
  # => Price: 5
end
```

`map` collects the results of the block. `each` runs the block for
each item, which is useful when we just want to print something.

| Block | How it reads |
|---|---|
| `{ \|price\| price * 2 }` | Name the parameter explicitly. |
| `{ _1 * 2 }` <sup>Ruby 2.7</sup> | Use the first parameter. `_2` would be the second. |
| `{ it * 2 }` <sup>Ruby 3.4</sup> | Use a single implicit parameter. |

Choose one style per block. A descriptive name helps when the
block gets longer or contains another block.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Calling a block with `yield`

Inside a method, `yield(value)` runs the caller's block and returns
its result. `block_given?` lets us provide a fallback.

```ruby
def total(price)
  return price unless block_given?

  yield(price)
end

p total(10)                        # => 10
p(total(10) { |price| price - 2 }) # => 8
```

Here `yield(10)` gives `10` to the block. The block returns `8`,
which becomes the result of `total`. Calling `yield` without a
block raises `LocalJumpError`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Procs and lambdas

To keep a block for later, capture it as a `Proc` with `&`.
Use `call` to run it.

```ruby
def save_discount(&discount)
  discount
end

coupon = save_discount { |price| price - 2 }
p coupon.call(10) # => 8
```

We can also build a `Proc` directly. A **lambda** is a kind of
`Proc` that follows method-like rules for arguments and `return`.

```ruby
pair = proc { |left, right| [left, right] }
add = ->(left, right) { left + right }

p pair.call(3)      # => [3, nil]
p pair.call([3, 5]) # => [3, 5]
p add.call(3, 5)    # => 8
p add.lambda?       # => true
```

| With two required positional parameters | Regular proc | Lambda |
|---|---|---|
| One number | Fills the missing slot with `nil` | Raises `ArgumentError` |
| One array such as `[3, 5]` | Unpacks the two elements | Raises `ArgumentError` |
| Three arguments | Ignores the extra value | Raises `ArgumentError` |
| `return` | Exits the enclosing method where the proc was defined | Exits the lambda |

If the enclosing method has already finished, a regular proc that
tries to `return` from it raises `LocalJumpError`.

<details>
<summary><strong>Under the hood</strong> · How does <code>map(&:upcase)</code> work?</summary>

At the call site, `&` asks Ruby to use a value as a block. For a
symbol, Ruby calls `Symbol#to_proc`. The resulting proc calls the
named method on the first value it receives.

```ruby
p %w[tea milk].map(&:upcase) # => ["TEA", "MILK"]
```

Here each string receives `upcase`, just as in
`map { |drink| drink.upcase }`.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Closures

A **closure** keeps access to the local variables in the scope
where we created it. This lets us keep a running count even after
the method that set it up has finished.

```ruby
def ticket_counter
  number = 0
  -> { number += 1 }
end

front = ticket_counter
drive_through = ticket_counter

p front.call         # => 1
p front.call         # => 2
p drive_through.call # => 1
```

Each call to `ticket_counter` creates a fresh `number`. The first
lambda updates its own variable twice. The second starts from zero.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [9. Methods and arguments](./9-methods-and-arguments.md) · [Contents](./README.md#contents) · [11. Enumeration](./11-enumeration.md) →
