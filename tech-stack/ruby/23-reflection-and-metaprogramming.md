<a id='top'></a>

## Reflection and metaprogramming

**Reflection** lets a program inspect objects and methods at runtime.
**Metaprogramming** lets it define or change behavior, as `attr_reader`
does when it generates a method.

### Inspecting an object

```ruby
# Keeps a single named value.
class Entry
  attr_reader :name

  def initialize(name)
    @name = name
  end
end

entry = Entry.new('Ana')
p entry.respond_to?(:name)     # => true
p entry.method(:name).owner    # => Entry
p Entry.instance_methods(false) # => [:name]
```

`entry.method(:name)` returns a `Method` bound to `entry`. Its `owner`
identifies the class or module that provides the implementation.
Use `call` to invoke the bound method.

| Expression | What it tells us |
|---|---|
| `entry.class` | The class of this instance. |
| `entry.instance_variables` | Which instance variables it holds. |
| `Entry.ancestors` | Where Ruby looks for instance methods. |
| `Entry.instance_methods(false)` | Direct public and protected methods. |
| `Entry.private_instance_methods(false)` | Direct private methods. |

The `false` argument excludes inherited methods. The private
`initialize` appears only in the private list.

`Module#descendants` <sup>Ruby 4.1</sup> lists classes and modules
that have the receiver in their
[ancestor chain](./20-method-lookup.md#ancestor-chain).
It excludes singleton classes and refinements. The order is unspecified.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Defining methods from a list

`define_method` creates an instance method from a name and a block.
It works well when several known names share the same logic.

```ruby
# Tests whether a task is in a particular state.
class Task
  def initialize(state)
    @state = state
  end

  %i[pending running done].each do |state|
    define_method("#{state}?") { @state == state }
  end
end

task = Task.new(:running)
p task.running? # => true
p task.done?    # => false
```

The loop runs when Ruby executes the class body. Each block is a
**closure** that retains its iteration's `state`. When we call
`task.running?`, the block runs with `task` as `self` and compares
its current `@state` with `:running`.

Reopening a class can add or replace methods for existing instances
as well as new ones. For names that depend on the receiver at call
time, see [`method_missing`][missing].

[missing]: ./20-method-lookup.md#method_missing-and-respond_to_missing

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Calling a method by name

`public_send` invokes a public method by name. `send` can also invoke
private and protected methods. When external input selects an operation,
use a fixed set of allowed names even with `public_send`.

```ruby
actions = { 'upper' => :upcase, 'lower' => :downcase }
choice = 'upper'
method_name = actions.fetch(choice)
p 'Ruby'.public_send(method_name) # => "RUBY"
```

`fetch` raises `KeyError` for an unknown choice before Ruby attempts
the call.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Refinements

A **refinement** <sup>Ruby 2.0</sup> changes method lookup within a
limited region of source code. Define it with `refine` inside a module
and activate it with `using`.

```ruby
# Adds a local formatting method to String.
module BracketedText
  refine String do
    def bracketed
      "[#{self}]"
    end
  end
end

p 'abc'.respond_to?(:bracketed) # => false
using BracketedText
p 'abc'.bracketed # => "[abc]"
```

At the top level, `using` applies from that line to the end of the file.
Inside a class or module <sup>Ruby 2.1</sup>, it lasts until the end
of that body. Put `using` outside method definitions.

The scope is **lexical**. Methods defined before `using` keep their
original lookup rules even when called later. Methods defined while
the refinement is active can keep using it outside that scope.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [22. Input and output](./22-input-and-output.md) ·
[Contents](./README.md#contents) ·
[24. Concurrency](./24-concurrency.md) →
