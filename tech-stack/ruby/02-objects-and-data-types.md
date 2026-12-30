<a id='top'></a>

## Objects and data types

Every value in Ruby is an **object**. A method call sends a message
to a receiver. In `7.even?`, the receiver is the integer `7` and
the method returns `false`.

### Values and literals

A *literal* writes a value directly in the source code.

| Value | Class | Meaning |
|---|---|---|
| `7`, `-12` | `Integer` | Whole number |
| `1.5`, `2e3` | `Float` | Floating-point number |
| `0.25r` | `Rational` | Exact fraction |
| `4i` | `Complex` | Number with an imaginary component |
| `'blue'` | `String` | Text |
| `:color` | `Symbol` | Name |
| `/blue/i` | `Regexp` | Pattern |
| `[3, 5, 7]` | `Array` | Ordered sequence |
| `{ x: 5 }` | `Hash` | Key-value pairs |
| `1..5`, `1...5` | `Range` | Include or exclude the end |
| `true`, `false` | `TrueClass`, `FalseClass` | Boolean values |
| `nil` | `NilClass` | Absence of a value |

The `r` and `i` suffixes <sup>Ruby 2.1</sup> create
[numeric values](./06-numbers-and-arithmetic.md). Some objects have
no literal syntax. For example, `Set[3, 5]` calls the `[]` method
on the [`Set` class](./11-hashes-and-sets.md).

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Classes and modules

Use `class` to ask an ordinary object which class it belongs to.
Use `superclass` on a class to find the class it inherits from.

```ruby
p 7.class                # => Integer
p Integer.superclass     # => Numeric
p Integer.class          # => Class
p Class.class            # => Class
p Class.superclass       # => Module
p Module.superclass      # => Object
p Object.superclass      # => BasicObject
p BasicObject.superclass # => nil
```

- `BasicObject` sits at the root of the class hierarchy. Its instances
  have a minimal set of methods and lack even `class`.
- `Object` is the default superclass for a new class. It includes
  `Kernel` in its [method lookup](./20-method-lookup.md) chain,
  making methods such as `class` and `puts` available.
- `Module` is the class of [modules](./19-modules-and-mixins.md)
  such as `Kernel`. Modules group names and share behavior.
- `Class` inherits from `Module`. [Classes](./18-classes-and-objects.md)
  are objects too, and can create instances with `new`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Dynamic typing

A variable can refer to objects of different classes over time.
Ruby looks up a method on the receiver when the call runs.

```ruby
value = 'blue'
p value.upcase # => "BLUE"

value = %w[blue green]
p value.first  # => "blue"
```

Calling `value.upcase` after the second assignment would raise
`NoMethodError` because an array has no `upcase` method.

| Expression | Question | Result |
|---|---|---|
| `7.instance_of?(Numeric)` | Is its exact class `Numeric`? | `false` |
| `7.is_a?(Numeric)` | Is `Numeric` in its ancestry? | `true` |
| `7.respond_to?(:even?)` | Is `even?` available here? | `true` |

**Duck typing** means relying on the behavior an object supplies.
Any object with a suitable `empty?` method works here.

```ruby
def blank?(value)
  value.empty?
end

p blank?('text') # => false
p blank?([])     # => true
```

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Booleans, `nil` and truthiness

Only `false` and `nil` are **falsy**. Everything else is **truthy**,
including `0`, `''`, `[]` and `{}`. Use a test that matches the question.

| Test | What does it check? |
|---|---|
| `value.nil?` | Is the value `nil`? |
| `values.empty?` | Does the collection have no elements? |
| `count.zero?` | Is the number zero? |
| `settings.key?(:alerts)` | Is the key present, even if its value is false? |

`||` supplies a fallback for both `false` and `nil`. Use `fetch` on a
hash to supply a default only when the key is absent.

```ruby
settings = { alerts: false }

p settings.fetch(:alerts, true) # => false
p settings.fetch(:sound, true)  # => true
p settings[:limit]              # => nil
p settings[:limit].to_i         # => 0
```

By default, a missing hash key yields `nil`. The last call runs
`NilClass#to_i`, which returns zero. If absence and zero have different
meanings, check the key before
[converting](./05-expressions-and-operators.md#type-conversions).

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [01. Program structure](./01-program-structure.md) ·
[Contents](./README.md#contents) ·
[03. Variables and scope](./03-variables-and-scope.md) →
