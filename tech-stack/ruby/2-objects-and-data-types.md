<a id="readme-top"></a>

## Objects and data types

Every value in Ruby is an **object**. Even `7`, `false` and `nil` have a
class and methods we can call.

### Values and literals

A **literal** lets us write a value directly in the source code.
Use `.class` to ask an object which class it belongs to.

```ruby
# frozen_string_literal: true

p 7.class       # => Integer
p '7'.class     # => String
p nil.class     # => NilClass
p Integer.class # => Class
```

| Value | Class | What does it represent? |
|---|---|---|
| `7`, `-12` | `Integer` | A whole number |
| `1.5`, `2e3` | `Float` | A floating-point number |
| `0.25r`, `4i` <sup>Ruby 2.1</sup> | `Rational`, `Complex` | An exact fraction or an imaginary number |
| `'coffee'` | `String` | Text |
| `:price` | `Symbol` | A name |
| `/coffee/i` | `Regexp` | A pattern to match against text |
| `[3, 5, 7]` | `Array` | An ordered list |
| `{ price: 5 }` | `Hash` | Key-value pairs |
| `1..5`, `1...5` | `Range` | A range that includes or excludes the end |
| `true`, `false` | `TrueClass`, `FalseClass` | The two boolean values |
| `nil` | `NilClass` | The absence of a value |

**What about sets?** Some values have no special literal syntax.
For example, `Set[3, 5]` calls a method on the `Set` class to build
a [collection of unique elements](./8-collections.md#sets).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Dynamic typing

A variable can refer to objects of different classes over time.
Ruby checks whether the object can perform an operation when we
reach that line.

```ruby
order = 'tea'
p order.upcase # => "TEA"

order = %w[tea coffee]
p order.first # => "tea"
```

`%w[tea coffee]` builds an [array of strings](./8-collections.md#arrays).
Calling `order.upcase` after the second assignment would raise
`NoMethodError`. An array has no `upcase` method.

| Question | Expression | Result |
|---|---|---|
| What is its class? | `7.class` | `Integer` |
| Is it exactly a `Numeric`? | `7.instance_of?(Numeric)` | `false` |
| Does it belong to the `Numeric` family? | `7.is_a?(Numeric)` | `true` |
| Does it expose this method? | `7.respond_to?(:even?)` | `true` |

**Duck typing** means we rely on what an object can do. Here the
same method works with a string or an array because both understand
`empty?`.

```ruby
def ready_to_print?(content)
  !content.empty?
end

p ready_to_print?('Receipt') # => true
p ready_to_print?([])        # => false
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Booleans, `nil` and truthiness

Only `false` and `nil` are **falsy**. Everything else is **truthy**,
including `0`, `''`, `[]` and `{}`. An empty cart still counts as true
in `if cart`.

| What do we want to know? | Test |
|---|---|
| Is a value missing? | `cart.nil?` |
| Is an existing collection empty? | `cart.empty?` |
| Is a number zero? | `count.zero?` |
| Is a setting present, even if disabled? | `settings.key?(:alerts)` |

**Should a missing setting default to true?** A fallback with
`||` would also replace an explicit `false`. Use `fetch` to apply the
default only when the key is missing.

```ruby
settings = { alerts: false }

p settings.fetch(:alerts, true)   # => false
p settings.fetch(:receipts, true) # => true
```

<details>
<summary><strong>Under the hood</strong> · Why does a missing value sometimes turn into zero?</summary>

A missing key in an ordinary hash returns `nil`. Calling `to_i` on
that object runs `NilClass#to_i`, which returns `0`. If the difference
between “missing” and “zero” matters, check the key before
[converting the value](./4-operators-and-expressions.md#type-conversions).

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [1. Program structure](./1-program-structure.md) · [Contents](./README.md#contents) · [3. Variables and scope](./3-variables-and-scope.md) →
