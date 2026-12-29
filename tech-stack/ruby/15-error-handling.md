<a id="readme-top"></a>

## Error handling

An **exception** interrupts the current operation. Ruby looks for
a matching `rescue` in the current method, then works back through
its callers. If nobody handles it, the exception escapes.

### Raising and rescuing

Suppose a customer enters a quantity. `Integer` can check the
format, but we also need to reject zero and negative amounts.

```ruby
# frozen_string_literal: true

def read_quantity(text)
  amount = Integer(text, 10)
  raise ArgumentError, 'Quantity must be positive' unless amount.positive?

  amount
end

begin
  p read_quantity('3') # => 3
  read_quantity('0')
rescue ArgumentError => e
  puts e.message # => Quantity must be positive
end
```

`raise` stops the method at that line. `rescue ArgumentError => e`
handles an `ArgumentError` or one of its subclasses and lets us
inspect the exception through `e`.

| What happened? | Common exception |
|---|---|
| An argument has an invalid value | `ArgumentError` |
| An object has the wrong type for an operation | `TypeError` |
| A method call fails because the method is missing or inaccessible | `NoMethodError` |
| `Hash#fetch` cannot find a required key | `KeyError` |
| A file we tried to open doesn't exist | `Errno::ENOENT` |

A bare `rescue` catches `StandardError` and its subclasses. Prefer
the specific exceptions we can handle. Rescuing `Exception` also
catches signals such as `Interrupt` and requests to exit the program.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Success, cleanup and retries

A method body already acts like a `begin` block.

```ruby
def check_order(text)
  amount = read_quantity(text)
rescue ArgumentError
  puts 'Check the quantity'
else
  puts "Ordering #{amount}"
ensure
  puts 'Check complete'
end

check_order('2')
# => Ordering 2
# => Check complete

check_order('zero')
# => Check the quantity
# => Check complete
```

| Clause | When does it run? |
|---|---|
| `rescue` | When an exception matches. Put specific errors before broader ones. |
| `else` | When the protected code finishes normally. Errors here escape the preceding `rescue` clauses. |
| `ensure` | On the way out, even after a `return` or an unhandled exception. |

Use `ensure` to release a resource. A `return` there can hide an
exception. For [files](./16-input-and-output.md#files-and-directories),
`File.open` with a block handles closing for us.

Inside `rescue`, `retry` starts the protected code again.
Limit the attempts and retry only if something can change, such as
a temporary connection failure.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Custom errors and their causes

If the caller needs to distinguish an invalid order from other
argument errors, give it a specific exception to rescue.

```ruby
# The order contains an invalid quantity.
class InvalidQuantity < StandardError
end

def order_quantity(text)
  read_quantity(text)
rescue ArgumentError
  raise InvalidQuantity, 'Enter a positive whole number'
end

begin
  order_quantity('many')
rescue InvalidQuantity => e
  puts e.message  # => Enter a positive whole number
  p e.cause.class # => ArgumentError
end
```

<details>
<summary><strong>Under the hood</strong> · Where did the original error go?</summary>

Raising another exception while handling the first records the
original as `cause` <sup>Ruby 2.1</sup>. Use `e.backtrace` to see
the calls that led to an error or `e.full_message`
<sup>Ruby 2.5</sup> for a formatted report.

If we only need to log the error and let the caller handle it,
use `raise` without arguments inside `rescue` to raise it again.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Leaving nested loops

`catch` and `throw` let us leave several levels of code with a
value. For example, we can stop searching all the shelves as soon
as we find the first item with a matching label.

```ruby
shelves = [%w[tea rice], %w[oats oil]]
item = catch(:found) do
  shelves.each do |shelf|
    shelf.each do |name|
      throw :found, name if name.start_with?('o')
    end
  end
  nil
end

p item # => "oats"
```

`throw` jumps to the matching `catch`. Reaching the final `nil`
means the search found nothing. A missing `catch` raises
`UncaughtThrowError`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [14. Identity and mutability](./14-identity-and-mutability.md) · [Contents](./README.md#contents) · [16. Input and output](./16-input-and-output.md) →
