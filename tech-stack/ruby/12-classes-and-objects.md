<a id="readme-top"></a>

## Classes and objects

A *class* defines the methods its **instances** share. Each instance
can keep its own state in variables that start with `@`.

### Creating an instance

Suppose we time two races. Both timers count seconds the same way,
but ticking one should leave the other alone. Save the class in
`timer.rb`.

```ruby
# frozen_string_literal: true

# Counts elapsed seconds.
class Timer
  attr_reader :seconds

  def initialize(seconds = 0)
    @seconds = seconds
  end

  def tick
    @seconds += 1
  end

  def read
    "#{seconds} s"
  end
end
```

Put the remaining examples in `example.rb` next to `timer.rb`.
Run `ruby example.rb` as we go.

```ruby
# frozen_string_literal: true

require_relative 'timer'

sprint = Timer.new
relay = Timer.new(30)
sprint.tick

puts sprint.read # => 1 s
puts relay.read  # => 30 s
```

Inside `initialize`, `seconds` is a parameter. `@seconds` belongs to
the new timer and stays with it when the method finishes.

<details>
<summary><strong>Under the hood</strong> · What does <code>new</code> return?</summary>

`Timer.new(30)` allocates a timer, calls its private `initialize`
method with `30` and returns the timer. The last expression in
`initialize` evaluates to `30`, but `new` returns the instance.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Attributes and access control

`sprint.seconds` calls a method. We can ask Ruby to write the
simplest versions of these methods for us.

| Declaration | Methods it defines | Example |
|---|---|---|
| `attr_reader :seconds` | `seconds` | `sprint.seconds` |
| `attr_writer :seconds` | `seconds=` | `sprint.seconds = 10` |
| `attr_accessor :seconds` | Both | Read and write |

Our timer only has a reader. We can still change `@seconds` from
`tick`, but `sprint.seconds = 10` raises `NoMethodError`.

| Visibility | Who can call the method? |
|---|---|
| `public` | Any caller. The usual default in a class. |
| `protected` | Code running on an instance of the defining class or a subclass can call it on another such instance. |
| `private` | The current object, usually with the receiver omitted. An explicit `self` also works <sup>Ruby 2.7</sup>. |

Put `private` or `protected` on its own line. It sets the visibility
of the following method definitions. An instance variable like
`@seconds` always refers to the current object's own state.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Inheritance and polymorphism

`LapTimer < Timer` makes `LapTimer` a **subclass** of `Timer`.
It inherits `tick` and provides its own version of `read`.

```ruby
# Labels the time for a single lap.
class LapTimer < Timer
  def read
    "Lap time is #{super}"
  end
end

lap = LapTimer.new(12)
p lap.is_a?(Timer)          # => true
p [sprint, lap].map(&:read) # => ["1 s", "Lap time is 12 s"]
```

`super` calls the next implementation of the same method in the
[lookup order](./13-modules-and-method-lookup.md). It forwards the
current arguments. Use `super()` to pass no arguments. Here `read`
takes none, so both calls work. In a subclass's `initialize`,
`super(10)` would ask `Timer#initialize` to start at ten seconds.

Calling `read` on each object and letting it decide how to answer
is **polymorphism**. An unrelated object with a compatible `read`
method would work here too.

If a base class leaves a method for subclasses to implement, the
method body can `raise AbstractMethodError` <sup>Ruby 4.1</sup>.
The error appears only if something calls that implementation.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Records with `Struct` and `Data`

When all we need is a few named values, Ruby can define the class,
initializer and readers in one call.

```ruby
Score = Struct.new(:runner, :seconds, keyword_init: true)
Result = Data.define(:runner, :seconds)

score = Score.new(runner: 'Ana', seconds: 14)
score.seconds = 13

result = Result.new(runner: score.runner, seconds: score.seconds)
corrected = result.with(seconds: 12)
p [result.seconds, corrected.seconds] # => [13, 12]
```

- `Struct` gives us writers too. With `keyword_init: true`
  <sup>Ruby 2.5</sup> we name the fields when creating a record.
  Omitted fields default to `nil`.
- `Data` <sup>Ruby 3.2</sup> requires every field by default and
  freezes the record. `with` lets us keep the original result.
  A [mutable object](./14-identity-and-mutability.md) inside a field
  can still change.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [11. Enumeration](./11-enumeration.md) · [Contents](./README.md#contents) · [13. Modules and method lookup](./13-modules-and-method-lookup.md) →
