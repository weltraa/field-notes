<a id='top'></a>

## Procs and lambdas

A `Proc` is a callable object. Use `proc { ... }` to make a regular
proc or `-> { ... }` to make a **lambda**. Both keep access to their
surrounding [variables](./15-blocks-and-closures.md#closures).

### Capturing and passing blocks

In a parameter list, `&block` captures the caller's block as a `Proc`.
It receives `nil` when there is no block. In a call, `&` passes a
callable back as the method's block.

```ruby
def capture(&block)
  block
end

double = capture { |n| n * 2 }
p double.call(3)        # => 6
p [1, 2].map(&double)   # => [2, 4]
p %w[a b].map(&:upcase) # => ["A", "B"]
```

The `&` prefix calls `to_proc` on objects that need conversion.
For [a symbol](./08-symbols.md#symbols-as-method-names), the resulting
proc calls the named method on its first argument.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Argument counts

**Arity** describes how many arguments a callable takes. A lambda
checks its arguments like a method. A regular proc is more lenient
with positional arguments.

```ruby
pair = proc { |a, b| [a, b] }
add = ->(a, b) { a + b }

p pair.call(3)       # => [3, nil]
p pair.call([3, 5])  # => [3, 5]
p pair.call(3, 5, 8) # => [3, 5]
p add.call(3, 5)     # => 8
p add.lambda?        # => true
```

Both callables report an `arity` of `2`. The regular proc fills a
missing argument with `nil`, unpacks a single array and ignores extra
values. The lambda raises `ArgumentError` for each of those three calls.
Use `add.call(*[3, 5])` to expand the array into two arguments.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Returning from a callable

A `return` in a lambda leaves only the lambda. In a regular proc
defined inside a method, `return` exits that method, even if a
different method calls the proc.

```ruby
def from_lambda
  action = lambda do |n|
    return :early if n.zero?

    n
  end
  action.call(0)
  :finished
end

def from_proc
  action = proc do |n|
    return :early if n.zero?

    n
  end
  action.call(0)
  :finished
end

p from_lambda # => :finished
p from_proc   # => :early
```

If the defining method has already returned, a regular proc that tries
to return from it raises `LocalJumpError`. Use `next value` to finish
the current block invocation with a result.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [15. Blocks and closures](./15-blocks-and-closures.md) ·
[Contents](./README.md#contents) ·
[17. Enumerable and Enumerator](./17-enumerable-and-enumerator.md) →
