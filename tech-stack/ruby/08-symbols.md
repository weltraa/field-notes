<a id='top'></a>

## Symbols

A `Symbol` is an immutable name. Repeating the same symbol refers
to the same object. Symbols work well for identifiers, field names
and a fixed set of choices.

### Symbols as keys

`:name` and `'name'` are distinct [hash keys](./11-hashes-and-sets.md).
The shorthand `name:` in a hash literal creates a symbol key.

```ruby
record = { name: 'Ada' }

p record[:name]       # => "Ada"
p record['name']      # => nil
p :name.equal?(:name) # => true
p :name == 'name'     # => false
```

Use a quoted symbol such as `:'full name'` when the name contains
spaces. `%i[x y]` builds `[:x, :y]`. The uppercase form `%I[...]`
also supports interpolation.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Converting between symbols and strings

`String#to_sym` returns the corresponding symbol. `Symbol#name`
<sup>Ruby 3.0</sup> returns a frozen string. `Symbol#to_s` also
returns a frozen string starting in <sup>Ruby 4.1</sup>.

```ruby
field = :width
name = field.to_s

p name         # => "width"
p name.to_sym  # => :width
p name.frozen? # => true

label = name.dup
label << ' (px)'
p label # => "width (px)"
```

Use `dup` for a mutable copy when we need to edit the text.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Symbols as method names

Methods such as `respond_to?` accept symbols that name other methods.
In a call, `&:method_name` uses `Symbol#to_proc` to supply a block.
The first argument yielded to the block becomes the receiver.

```ruby
p 'abc'.respond_to?(:upcase) # => true
p %w[ab cd].map(&:upcase)    # => ["AB", "CD"]
p [1, 2, 3].select(&:odd?)   # => [1, 3]
```

Here `map(&:upcase)` means `map { |word| word.upcase }`. Any extra
arguments yielded by the iterator are passed to the named method.
See [procs and lambdas](./16-procs-and-lambdas.md).

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [07. Strings and encoding](./07-strings-and-encoding.md) ·
[Contents](./README.md#contents) ·
[09. Regular expressions](./09-regular-expressions.md) →
