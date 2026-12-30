<a id='top'></a>

## Modules and mixins

A **module** can group related constants and methods or share behavior
across classes. Classes can include several modules while inheriting
from a single superclass.

### Namespaces

A **namespace** gives related names a common prefix. Use `::` to
select a constant inside a module. Classes and modules also have
constant names.

```ruby
# Groups time conversions and their constants.
module Units
  SECONDS_PER_MINUTE = 60

  def self.seconds(minutes)
    minutes * SECONDS_PER_MINUTE
  end
end

p Units::SECONDS_PER_MINUTE # => 60
p Units.seconds(2)          # => 120
```

In the module body, `self` is the module object. The definition
`def self.seconds` makes `seconds` callable on `Units` itself.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Mixins

A module used to share instance methods is a **mixin**. Its methods
run with the receiving object as `self`, so they can call methods
provided by that object's class.

```ruby
# Computes the squared length from two coordinates.
module Magnitude
  def squared_length
    (x * x) + (y * y)
  end
end

Vector = Struct.new(:x, :y) do
  include Magnitude
end

p Vector.new(3, 4).squared_length # => 25
```

`Magnitude` supplies the calculation. Any class that includes it must
provide suitable `x` and `y` methods. Here `Struct` generates both readers.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### `include`, `prepend` and `extend`

All three use the module's **instance methods**. The difference is
where those methods enter the
[lookup order](./20-method-lookup.md#ancestor-chain).

| Call | Where Ruby looks for the methods |
|---|---|
| `include M` | After the class, before its superclass. |
| `prepend M` <sup>Ruby 2.0</sup> | Before the class. |
| `obj.extend(M)` | In the singleton class's ancestor chain for `obj`. |

Use `prepend` to wrap a method and [`super`](./20-method-lookup.md#super)
to continue the call. Use `extend` for behavior specific to one object.

```ruby
# Marks an object as local.
module Identified
  def identifier
    :local
  end
end

one = Object.new
two = Object.new
one.extend(Identified)

p one.identifier               # => :local
p two.respond_to?(:identifier) # => false
```

Inside a class body, `extend M` uses the class itself as the receiver.
That makes the module's instance methods available as class methods.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Module functions

`module_function :name` copies an existing instance method onto the
module object and makes the instance version private.

```ruby
# Exposes arithmetic helpers as module functions.
module Numbers
  def double(num)
    num * 2
  end

  module_function :double
end

p Numbers.double(4)                        # => 8
p Numbers.private_method_defined?(:double) # => true
```

An including class can call the private version internally. Redefining
the instance method later leaves the copy on the module unchanged.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [18. Classes and objects](./18-classes-and-objects.md) ·
[Contents](./README.md#contents) ·
[20. Method lookup](./20-method-lookup.md) →
