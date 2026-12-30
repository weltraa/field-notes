<a id='top'></a>

## Variables and scope

A *variable* holds a reference to an object. Its **scope** determines
where we can use that name.

### Names and assignment

| Name | Kind | Scope |
|---|---|---|
| `count` | Local variable | Current local scope and nested blocks |
| `@count` | Instance variable | Current object (`self`) |
| `@@count` | Class variable | Shared across a class hierarchy |
| `$debug_mode` | Global variable | Throughout the program |
| `MAX_SIZE` | Constant | Resolved by nesting, ancestry or a qualified path |

Use `snake_case` for variables, parameters and methods. Prefer local
state when possible. Changing a class or global variable can affect
code far from the assignment.

```ruby
width = 3
area = width * 2
width += 1

p width # => 4
p area  # => 6
```

Ruby evaluates `width * 2` once and assigns the result to `area`.
Changing `width` later leaves that result alone. Two variables can
also [refer to the same object](./04-identity-and-mutability.md).

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Multiple assignment

Ruby can unpack an array into several variables. A `*` collects the
remaining elements into a new array. Without it, Ruby discards extra
values. Missing values become `nil`.

```ruby
first, *rest = %w[red green blue]
p first # => "red"
p rest  # => ["green", "blue"]

left = 2
right = 5
left, right = right, left
p [left, right] # => [5, 2]
```

The swap works because Ruby reads both values on the right before
assigning either variable on the left.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Local variables and method calls

A bare name can refer to a local variable or a method. Once the
parser sees an assignment in the current scope, it treats subsequent
bare uses of that name as local variable reads.

```ruby
def limit
  10
end

enabled = false
limit = 5 if enabled
p limit   # => nil
p limit() # => 10
```

The assignment never runs, so the local variable has value `nil`.
Parentheses make `limit()` an explicit method call.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Blocks and methods

An `if` or `while` shares the surrounding local scope. A
[block](./15-blocks-and-closures.md) can read and update existing
locals. Block parameters and new locals stay inside the block.

```ruby
total = 0
sums = [2, 3].map do |n|
  total += n
  label = "sum=#{total}"
  label
end

p sums  # => ["sum=2", "sum=5"]
p total # => 5
```

Here `n` and `label` are local to the block. A name after a semicolon
in the parameter list, as in `|n; label|`, stays local even if an outer
`label` exists.

A `def`, `class` or `module` body starts a new local scope. Pass
outer values into a method as arguments.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Constants and instance variables

Class and module names are constants. Write them in `PascalCase`
and use `SCREAMING_SNAKE_CASE` for other constants. Use `::` to
look up a constant through a class or module.

```ruby
# Tracks a position along the horizontal axis.
class Cursor
  AXES = %i[x y].freeze

  def initialize
    @x = 0
  end

  def advance
    @x += 1
  end
end

cursor = Cursor.new
p cursor.advance     # => 1
p cursor.advance     # => 2
p Cursor.new.advance # => 1
p Cursor::AXES       # => [:x, :y]
```

Each instance has its own `@x`. Reading an uninitialized instance
variable gives `nil`. In the class body, `self` is `Cursor`, so an
instance variable assigned there belongs to the class object.

Reassigning a constant normally produces a warning. The object it
names can still change. Here `freeze` protects the array of
[symbols](./08-symbols.md).

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [02. Objects and data types](./02-objects-and-data-types.md) ·
[Contents](./README.md#contents) ·
[04. Identity and mutability](./04-identity-and-mutability.md) →
