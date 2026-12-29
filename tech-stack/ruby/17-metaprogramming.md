<a id="readme-top"></a>

## Reflection and metaprogramming

**Reflection** lets us ask an object about itself while the program
runs. **Metaprogramming** lets us use code to define behavior, as
Ruby does when `attr_reader` creates a method for us.

### Inspecting an object

Suppose we have an order and want to find out where its `status`
method comes from. Save this class in `order.rb`.

```ruby
# frozen_string_literal: true

# Tracks an order through the warehouse.
class Order
  attr_reader :status

  def initialize(status)
    @status = status
  end
end
```

Start `example.rb` in the same directory. We'll keep this order
around for the rest of the chapter.

```ruby
# frozen_string_literal: true

require_relative 'order'

order = Order.new(:packed)
p order.respond_to?(:status)   # => true
p order.method(:status).owner  # => Order
p Order.instance_methods(false) # => [:status]
```

| Question | Expression |
|---|---|
| Which class created this instance? | `order.class` |
| What is the [lookup order](./13-modules-and-method-lookup.md) for the class? | `Order.ancestors` |
| Which instance variables exist on this order? | `order.instance_variables` |
| Which private methods does the class define directly? | `Order.private_instance_methods(false)` |
| Which classes or modules have `Order` in their ancestors? | `Order.descendants` <sup>Ruby 4.1</sup> |

In `instance_methods(false)`, `false` excludes ancestors. The list
contains public and protected methods, so `initialize` is missing
because it's private.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Defining methods from a list

We want a yes-or-no question for each status. Reopening `Order`
in `example.rb` lets us add methods to the class, even for orders
we already created.

```ruby
# Adds a predicate for each stage.
class Order
  %i[pending packed shipped].each do |stage|
    define_method("#{stage}?") { status == stage }
  end
end

p order.packed?  # => true
p order.shipped? # => false
```

<details>
<summary><strong>Under the hood</strong> · Why does each method remember a different stage?</summary>

The loop runs when Ruby executes the class body. Each block passed
to `define_method` is a [closure](./10-blocks-and-closures.md#closures)
that keeps its own iteration's `stage`. Later, calling
`order.packed?` runs that block with `order` as `self`, so it compares
the order's current status with `:packed`.

</details>

Reopening a class changes it everywhere in the program. A method
with the same name as an existing one can replace it.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Calling a method by name

When a menu selects an action, map each choice to an allowed method.

```ruby
checks = { 'ready' => :packed?, 'sent' => :shipped? }
choice = 'ready'
p order.public_send(checks.fetch(choice)) # => true
```

- `public_send` calls public methods. `send` can call private methods
  too. Keep the list of allowed actions even with `public_send`.
- `method_missing` runs when ordinary lookup cannot handle a call.
  If we implement it, handle only the names we recognize and call
  `super` for the rest.
- Implement `respond_to_missing?` alongside `method_missing` so
  `respond_to?` gives callers the same answer. For a fixed list
  like our stages, `define_method` already takes care of this.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Refinements

A **refinement** lets us add behavior for a limited part of the
source code. Suppose only the packing slip needs a special label.
Save this module in `slip_labels.rb`.

```ruby
# frozen_string_literal: true

require_relative 'order'

# Formats order statuses for a packing slip.
module SlipLabels
  refine Order do
    def slip_label
      status.to_s.upcase
    end
  end
end
```

Back in `example.rb`, loading the module makes the refinement
available. We choose where to activate it.

```ruby
require_relative 'slip_labels'

p order.respond_to?(:slip_label) # => false

using SlipLabels

puts order.slip_label # => PACKED
```

`refine` <sup>Ruby 2.0</sup> defines the change. `using` activates
it from that line to the end of the file or, inside a class or
module <sup>Ruby 2.1</sup>, to the end of that body. Methods
defined before `using` keep their original lookup rules, even if
we call them later. Put `using` outside method definitions.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [16. Input and output](./16-input-and-output.md) · [Contents](./README.md#contents) · [18. Concurrency](./18-concurrency.md) →
