<a id='top'></a>

## Error handling

An **exception** interrupts the current operation. Ruby looks for a
matching `rescue` in the current method and then in its callers.

### Raising and rescuing

`raise` creates or re-raises an exception. A `rescue` clause handles
the named class and its subclasses. The first matching clause runs,
so put specific errors before broader ones.

```ruby
def parse_limit(text)
  limit = Integer(text, 10)
  raise ArgumentError, 'Negative limit' if limit.negative?

  limit
end

begin
  parse_limit('-1')
rescue ArgumentError => e
  puts e.message # => Negative limit
end
```

`Integer` rejects malformed text. The explicit `raise` checks a
separate rule about the allowed range. The variable `e` holds the
exception object in either case.

| Exception | Common cause |
|---|---|
| `ArgumentError` | An argument has an invalid value. |
| `TypeError` | An operation requires a different type. |
| `NoMethodError` | A method is missing or inaccessible. |
| `KeyError` | `Hash#fetch` cannot find a required key. |
| `Errno::ENOENT` | A file or directory does not exist. |

A bare `rescue` catches `StandardError` and its subclasses. Rescuing
`Exception` also catches `Interrupt` and `SystemExit`. Restrict each
handler to failures the program can actually handle.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Success, cleanup and retries

The body of a method can have its own `rescue`, `else` and `ensure`
clauses without an explicit `begin`.

- `else` runs when the protected code finishes normally. Exceptions
  raised in `else` escape the preceding `rescue` clauses.
- `ensure` runs on the way out, even after a `return` or an unhandled
  exception. A `return` inside `ensure` can hide an exception.
- `retry` inside `rescue` restarts the protected code. Initialize the
  attempt count outside that code so the limit survives each retry.

```ruby
attempts = 0

begin
  attempts += 1
  raise IOError, 'Temporary failure' if attempts == 1
rescue IOError
  retry if attempts < 2
  raise
else
  puts 'Done' # => Done
ensure
  p attempts # => 2
end
```

Retry only when another attempt can succeed. For
[open files](./22-input-and-output.md#files-and-directories), a block
passed to `File.open` handles cleanup even if the block raises.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Custom errors and their causes

Subclass `StandardError` when callers need to distinguish a specific
failure. Raising a new exception inside `rescue` records the original
exception as its `cause` <sup>Ruby 2.1</sup>.

```ruby
class InvalidPort < StandardError; end

def parse_port(text)
  Integer(text, 10)
rescue ArgumentError
  raise InvalidPort, 'Expected an integer'
end

begin
  parse_port('abc')
rescue InvalidPort => e
  puts e.message  # => Expected an integer
  p e.cause.class # => ArgumentError
end
```

Use `e.backtrace` to inspect the calls that led to the failure or
`e.full_message` <sup>Ruby 2.5</sup> for a formatted report. To let
the caller handle the original exception after logging it, use
`raise` without arguments inside `rescue`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Leaving nested loops

`throw` transfers control and a value to the nearest active `catch`
with a matching tag. This lets us leave several loops at once.

```ruby
rows = [[1, 3], [5, 8], [2, 4]]
found = catch(:even) do
  rows.each do |row|
    row.each { |num| throw :even, num if num.even? }
  end
  nil
end

p found # => 8
```

If the search finishes normally, `catch` returns the block's final
value, here `nil`. A `throw` without a matching `catch` raises
`UncaughtThrowError`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [20. Method lookup](./20-method-lookup.md) ·
[Contents](./README.md#contents) ·
[22. Input and output](./22-input-and-output.md) →
