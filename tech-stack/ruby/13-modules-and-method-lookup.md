<a id="readme-top"></a>

## Modules and method lookup

A *module* can group related names or share methods across classes.
We'll keep the modules in their own files. Put the calls and our
`SaleLabel` class in `example.rb` in the same directory.

### Namespaces and mixins

Suppose our shop and our shipping provider both have a `Label` class.
A **namespace** lets us refer to ours as `Shop::Label`. Save the
following module in `shop.rb`.

```ruby
# frozen_string_literal: true

# Groups the shop's labels and formatting helpers.
module Shop
  # Formats the amount supplied by a cents method.
  module Priced
    def price
      "#{cents} cents"
    end
  end

  # Shows the price of an item.
  class Label
    include Priced

    attr_reader :cents

    def initialize(cents)
      @cents = cents
    end
  end
end
```

Start `example.rb` with a regular label.

```ruby
# frozen_string_literal: true

require_relative 'shop'

label = Shop::Label.new(80)
puts label.price # => 80 cents
```

`include Priced` makes the module's instance methods available to
labels. We call a module used this way a **mixin**. Inside `price`,
`self` is the label, so `cents` calls the label's reader.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### `include`, `prepend` and `extend`

| Call | Where do the module's instance methods go? |
|---|---|
| `include Priced` | After the class in the lookup order for instances. |
| `prepend Sale` <sup>Ruby 2.0</sup> | Before the class. Useful for wrapping an existing method. |
| `special.extend(Printable)` | On that one object. The other labels stay the same. |

In `sale.rb`, define a module that adds a message to the price.

```ruby
# frozen_string_literal: true

# Adds a sale notice to the existing price.
module Sale
  def price
    "Sale! #{super}"
  end
end
```

Back in `example.rb`, prepend `Sale` to a subclass. Regular labels
keep their usual price format.

```ruby
require_relative 'sale'

# Marks every label in this batch as discounted.
class SaleLabel < Shop::Label
  prepend Sale

  def self.from_dollars(amount)
    new(amount * 100)
  end
end

special = SaleLabel.new(50)
puts special.price            # => Sale! 50 cents
p SaleLabel.ancestors.take(4) # => [Sale, SaleLabel, Shop::Label, Shop::Priced]
```

Read `ancestors` from left to right. Ruby finds `Sale#price`
first. Its `super` continues the search until `Shop::Priced#price`.
Both methods run with `special` as `self`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Singleton methods and class methods

A **singleton method** belongs to one object. We can add one
directly or use `extend` to add several from a module. Save this
module in `printable.rb`.

```ruby
# frozen_string_literal: true

# Formats an object for a small label printer.
module Printable
  def print_line
    "[#{price}]"
  end
end
```

Append the remaining examples to `example.rb`. Only `special`
needs a printable line and a product code.

```ruby
require_relative 'printable'

special.extend(Printable)
puts special.print_line          # => [Sale! 50 cents]
p label.respond_to?(:print_line) # => false

def special.code
  'A1'
end

puts special.code # => A1
```

A class is an object too. Inside the `SaleLabel` class body,
`self` is the class. That makes `def self.from_dollars` a method
we call on `SaleLabel`. It converts dollars to cents before `new`
creates a label.

```ruby
puts SaleLabel.from_dollars(2).price # => Sale! 200 cents
```

<details>
<summary><strong>Under the hood</strong> · Where does Ruby look first?</summary>

For `special`, the search starts at its **singleton class**. That's
where Ruby finds `code`. The module added with `extend` comes next,
then the chain we saw in `SaleLabel.ancestors`.

```ruby
p special.method(:code).owner == special.singleton_class # => true
p special.method(:print_line).owner                      # => Printable
p special.method(:price).owner                           # => Sale
```

A class method works the same way. Ruby stores `from_dollars` on
the singleton class of `SaleLabel`.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [12. Classes and objects](./12-classes-and-objects.md) · [Contents](./README.md#contents) · [14. Identity and mutability](./14-identity-and-mutability.md) →
