<a id="readme-top"></a>

## Identity and mutability

Two shopping lists can contain the same items. If we add milk to
one, should it appear on the other? That depends on whether we
have two lists or two names for the same list.

### Identity and equality

```ruby
# frozen_string_literal: true

groceries = ['bread']
shared = groceries
other = ['bread']

p groceries == other       # => true
p groceries.equal?(other)  # => false
p groceries.equal?(shared) # => true
```

| Question | Expression | What Ruby checks |
|---|---|---|
| Is it the same object? | `a.equal?(b)` | Identity. The two references have the same `object_id`. |
| Are the values equal? | `a == b` | The class decides. Arrays compare elements in order. |
| Would they match as ordinary hash keys? | `a.eql?(b)` | Key equality. Equal keys must also have matching `hash` values. |

For example, `1 == 1.0` is `true`, but `1.eql?(1.0)` is `false`.
An ordinary hash can store them as separate keys. If we define
`eql?` for our own class, define `hash` using the same fields.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Changing an object or replacing it

```ruby
shared << 'milk'
p groceries # => ["bread", "milk"]
p other     # => ["bread"]

shared += ['tea']
p shared    # => ["bread", "milk", "tea"]
p groceries # => ["bread", "milk"]
```

`<<` changes the array in place. Here `shared += ['tea']` means
`shared = shared + ['tea']`. The `+` builds another array and the
assignment makes `shared` point to it.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Copying and freezing

`freeze` prevents changes to an object. Trying to append to a
frozen array raises `FrozenError` <sup>Ruby 2.5</sup>.

```ruby
menu = [%w[tea coffee]].freeze
copy = menu.dup

p copy.frozen?       # => false
p menu.clone.frozen? # => true

copy.first << 'milk'
p menu.first # => ["tea", "coffee", "milk"]
```

| Operation | What happens with an ordinary array? |
|---|---|
| `copy = menu` | Both names refer to the same array. |
| `menu.dup` | A new, unfrozen array without the original's singleton methods. |
| `menu.clone` | A new array that preserves the frozen state and singleton methods. |
| `menu.clone(freeze: false)` <sup>Ruby 2.4</sup> | An unfrozen clone. |

<details>
<summary><strong>Under the hood</strong> · How did milk get onto a frozen menu?</summary>

Both `dup` and `clone` make a **shallow copy**. The outer arrays
are separate, but their first elements point to the same inner
array. Only the outer `menu` was frozen.

```ruby
p copy.first.equal?(menu.first) # => true

independent = menu.map(&:dup)
independent.first << 'juice'
p menu.first.include?('juice') # => false
```

Here `map(&:dup)` copies each row too. Objects inside those rows
are still shared. Copy or freeze each layer that needs protection.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [13. Modules and method lookup](./13-modules-and-method-lookup.md) · [Contents](./README.md#contents) · [15. Error handling](./15-error-handling.md) →
