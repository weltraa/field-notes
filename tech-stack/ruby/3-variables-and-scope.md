<a id="readme-top"></a>

## Variables and scope

A **variable** gives an object a name. Its **scope** tells us where
we can use that name. In Ruby, the first character gives us a clue.

### Names and assignment

| Name | Kind | Where can we read it? |
|---|---|---|
| `item_count` | Local variable | In the current local scope and blocks inside it |
| `@items` | Instance variable | On the current object (`self`) |
| `@@total` | Class variable | Shared across a class and its subclasses |
| `$debug_mode` | Global variable | Throughout the program |
| `MAX_ITEMS` | Constant | Through its enclosing class or module, or by a qualified name |

Use `snake_case` for local variables, parameters and methods.
Prefer local state when possible. A change to a class or global
variable can affect code far from the assignment.

```ruby
# frozen_string_literal: true

price = 250
cups = 2
subtotal = price * cups
p subtotal # => 500

cups += 1
p cups     # => 3
p subtotal # => 500
```

**Why is the subtotal still 500?** Ruby evaluates `price * cups`
once and assigns the result to `subtotal`. Changing `cups` later
doesn't recalculate the expression. To see what happens when two
names refer to the same object, see [identity and mutability](./14-identity-and-mutability.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Multiple assignment

We can unpack an array into several variables. A `*` collects the
remaining elements into another array.

```ruby
first, *rest = %w[tea coffee juice]
p first # => "tea"
p rest  # => ["coffee", "juice"]

left = 2
right = 5
left, right = right, left
p [left, right] # => [5, 2]
```

The swap works because Ruby reads both values on the right before
assigning them on the left. Without `*`, extra values are discarded.
Missing values become `nil`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Blocks and methods

An `if` or `while` shares the surrounding local scope. A block can
also read and update an existing local variable, but names it
introduces stay inside the block.

```ruby
ticket = 20

labels = %w[tea coffee].map do |drink|
  ticket += 1
  prefix = "Ticket #{ticket}"
  "#{prefix} - #{drink}"
end

p labels # => ["Ticket 21 - tea", "Ticket 22 - coffee"]
p ticket # => 22
```

Here `ticket` remains available after the block. The parameter
`drink` and the local variable `prefix` only exist inside it.

A method defined with `def` starts a fresh local scope. Pass in the
values it needs, even if the definition is right next to them.

```ruby
def next_ticket(number)
  number + 1
end

p next_ticket(ticket) # => 23
```

<details>
<summary><strong>Under the hood</strong> · How can a skipped assignment leave us with <code>nil</code>?</summary>

When Ruby parses `discount = 10 if member`, it recognizes `discount`
as a local variable from that point on. If `member` is false and
this is the first assignment, a later read returns `nil`. Ruby knew
the name even though it skipped the assignment.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Constants and instance variables

Class and module names are constants too. We write them in
`PascalCase` and use `SCREAMING_SNAKE_CASE` for other constants.
The `%i` below works like `%w` but builds an array of
[symbols](./7-strings-symbols-and-regexp.md#symbols).

```ruby
# Tracks the drinks in one order.
class DrinkOrder
  SIZES = %i[small medium large].freeze

  def initialize
    @items = []
  end

  def add(drink)
    @items << drink
  end

  def size
    @items.size
  end
end

morning = DrinkOrder.new
morning.add(:tea)

p morning.size        # => 1
p DrinkOrder.new.size # => 0
p DrinkOrder::SIZES   # => [:small, :medium, :large]
```

Each order has its own `@items`. Reading an instance variable before
assigning it returns `nil`, so we initialize the array in `initialize`.

**Does a constant freeze its value?** Reassigning a constant normally
produces a warning. The array itself can still change unless we
`freeze` it. Here `DrinkOrder::SIZES` uses `::` to look up the
constant on `DrinkOrder`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [2. Objects and data types](./2-objects-and-data-types.md) · [Contents](./README.md#contents) · [4. Operators and expressions](./4-operators-and-expressions.md) →
