<a id='top'></a>

## Blocks and closures

A **block** is code passed to a method. The method controls when the
block runs, how often and which values it receives.

### Writing a block

Use braces for a short block and `do` with `end` for a longer one.
Write parameters between vertical bars.

```ruby
nums = [2, 3]
p(nums.map { |n| n * 2 }) # => [4, 6]

nums.each do |n|
  p n * n
end
# => 4
# => 9
```

`map` collects the results into an array. `each` visits the elements
and lets the block perform an action for each one.

| Block | Parameter style |
|---|---|
| `{ \|n\| n * 2 }` | Explicit name. |
| `{ _1 * 2 }` <sup>Ruby 2.7</sup> | Numbered. `_2` would be the second. |
| `{ it * 2 }` <sup>Ruby 3.4</sup> | One implicit parameter. |

Choose one style per block. Braces bind more tightly than `do...end`.
Use parentheses around calls to make clear which method gets the block.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Calling a block with `yield`

Inside a method, `yield(value)` passes `value` to the caller's block
and produces its result. Calling `yield` without a block raises
`LocalJumpError`. Use `block_given?` when the block is optional.

```ruby
def transform(value)
  return value unless block_given?

  yield(value)
end

p transform(3)                # => 3
p(transform(3) { |n| n * 2 }) # => 6
```

To store a block for later, [capture it as a `Proc`][proc].

[proc]: ./16-procs-and-lambdas.md#capturing-and-passing-blocks

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Closures

A **closure** retains access to the local variables where it was
created. It can read and update those variables after the original
method has returned.

```ruby
def counter
  n = 0
  -> { n += 1 }
end

a = counter
b = counter

p a.call # => 1
p a.call # => 2
p b.call # => 1
```

Each call to `counter` creates a new `n`. The first lambda shares its
variable across calls. The second lambda has a separate variable.

A block parameter [shadows an outer variable][scope] with the same
name. In `counter`, the lambda has no parameter named `n`, so it
updates the outer variable.

[scope]: ./03-variables-and-scope.md#blocks-and-methods

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [14. Methods and arguments](./14-methods-and-arguments.md) ·
[Contents](./README.md#contents) ·
[16. Procs and lambdas](./16-procs-and-lambdas.md) →
