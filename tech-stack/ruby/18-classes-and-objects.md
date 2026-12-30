<a id='top'></a>

## Classes and objects

A *class* defines methods shared by its **instances**. Each instance
can keep its own state in variables whose names start with `@`.

### Creating an instance

```ruby
# Tracks an independent count for each instance.
class Counter
  attr_reader :value

  def initialize(value = 0)
    @value = value
  end

  def increment
    @value += 1
  end
end

a = Counter.new
b = Counter.new(5)
a.increment
p [a.value, b.value] # => [1, 5]
```

`Counter.new(5)` allocates an instance, calls its private `initialize`
method with `5` and returns the instance. The return value of
`initialize` is ignored.

Inside `initialize`, `value` is a local parameter. The instance
variable `@value` belongs to the current object, `self`, and remains
available to its other methods.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Attributes

An **attribute** exposes state through methods. Ruby can generate
readers and writers that use the matching instance variable.

| Declaration | Methods defined | Use |
|---|---|---|
| `attr_reader :x` | `x` | `point.x` |
| `attr_writer :x` | `x=` | `point.x = 3` |
| `attr_accessor :x` | `x` and `x=` | Read and write |

A reader alone still lets other methods change the instance variable.
If no writer exists, `point.x = 3` normally raises `NoMethodError`.
Inside a method, `self.x = 3` calls the writer. Writing `x = 3` assigns
a local variable.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Method visibility

`public`, `protected` and `private` set the visibility of subsequent
instance method definitions in the current class or module body.
Passing a name, as in `private :reset`, changes an existing method.

- **Public** methods are available to any caller. This is the usual
  default for instance methods.
- **Private** methods can be called without a receiver or with a
  literal `self` <sup>Ruby 2.7</sup>. A variable holding the same
  object cannot stand in for `self` in that call.
- **Protected** methods allow a call on another instance when both
  `self` and the receiver belong to the defining class or its subclasses.

```ruby
# Compares ranks without exposing their numeric values.
class Rank
  def initialize(value)
    @value = value
  end

  def higher_than?(other)
    value > other.value
  end

  protected

  attr_reader :value
end

p Rank.new(3).higher_than?(Rank.new(2)) # => true
```

The comparison can read both ranks. Calling `Rank.new(3).value` from
outside the class raises `NoMethodError`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Inheritance and polymorphism

`class Triangle < Shape` makes `Triangle` a **subclass** of `Shape`.
It inherits methods and can override them with its own definitions.

```ruby
# Groups shapes that report their number of sides.
module Geometry
  # Subclasses supply their own implementation.
  class Shape
    def sides
      raise AbstractMethodError
    end
  end

  # A shape with three sides.
  class Triangle < Shape
    def sides
      3
    end
  end
end

triangle = Geometry::Triangle.new
p triangle.is_a?(Geometry::Shape) # => true
p triangle.sides                  # => 3
```

Both classes belong to the [namespace](./19-modules-and-mixins.md#namespaces)
`Geometry`. Ruby allows `Geometry::Shape.new`. The exception
`AbstractMethodError` <sup>Ruby 4.1</sup> signals an unimplemented
method only if a call reaches the base definition of `sides`.

**Polymorphism** lets different objects answer the same call in their
own way. For example, `shapes.map(&:sides)` works with any objects
that provide a compatible public `sides` method. A subclass can call
the next implementation with [`super`](./20-method-lookup.md#super).

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Records with `Struct` and `Data`

Both create classes with named members, an initializer and readers.

```ruby
Position = Struct.new(:x, :y, keyword_init: true)
Point = Data.define(:x, :y)

pos = Position.new(x: 1)
p pos.y # => nil
pos.y = 2

point = Point.new(x: pos.x, y: pos.y)
moved = point.with(x: 4)
p [point.x, moved.x] # => [1, 4]
```

- `Struct` also provides writers. With `keyword_init: true`
  <sup>Ruby 2.5</sup>, we pass members by name. Omitted members
  default to `nil`.
- `Data` <sup>Ruby 3.2</sup> requires every member by default and
  freezes the record. Use `with` to obtain an updated copy. A mutable
  object stored in a member can still change.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [17. Enumerable and Enumerator](./17-enumerable-and-enumerator.md) ·
[Contents](./README.md#contents) ·
[19. Modules and mixins](./19-modules-and-mixins.md) →
