<a id='top'></a>

## Identity and mutability

Two variables can refer to the **same object**. Two distinct objects
can also represent the **same value**. The difference matters when
one of them changes.

### Identity and equality

```ruby
first = [1, 2]
shared = first
other = [1, 2]

p first == other       # => true
p first.equal?(other)  # => false
p first.equal?(shared) # => true
```

| Test | What does Ruby check? |
|---|---|
| `a.equal?(b)` | Identity. Both references have the same `object_id`. |
| `a == b` | Value equality, defined by the receiver's class. |
| `a.eql?(b)` | Equality used by ordinary hash keys. |

Arrays compare elements in order with `==`. Numerically, `1 == 1.0`
is `true`, while `1.eql?(1.0)` is `false`. A [hash](./11-hashes-and-sets.md)
can therefore store both as separate keys.

If we define `eql?` for a class, define `hash` using the same fields.
Keys that are `eql?` must have equal hash values. Avoid changing
those fields while an object serves as a key.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Mutation and reassignment

**Mutation** changes the object itself. **Reassignment** changes
which object a variable refers to.

```ruby
nums = [1]
shared = nums

shared << 2
p nums   # => [1, 2]

shared += [3]
p shared # => [1, 2, 3]
p nums   # => [1, 2]
```

`Array#<<` appends in place. In `shared += [3]`, Ruby evaluates
`shared + [3]` to produce a new array, then assigns it to `shared`.
The variable `nums` still refers to the original array.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Copying and freezing

`freeze` prevents changes to an object. Trying to append to a
frozen array raises `FrozenError` <sup>Ruby 2.5</sup>.

| Operation on an ordinary array | Result |
|---|---|
| `copy = rows` | Another reference to the same array |
| `rows.dup` | Unfrozen copy without the original's singleton methods |
| `rows.clone` | Copy preserving frozen state and singleton methods |
| `rows.clone(freeze: false)` <sup>Ruby 2.4</sup> | Unfrozen clone |

Both copying methods make **shallow copies**. Freezing is shallow
too. A frozen outer array can still refer to a mutable inner array.

```ruby
rows = [[1, 2]].freeze
copy = rows.dup

p copy.frozen?                  # => false
p rows.clone.frozen?            # => true
p copy.first.equal?(rows.first) # => true

copy.first << 3
p rows # => [[1, 2, 3]]

separate = rows.map(&:dup)
separate.first << 4
p rows # => [[1, 2, 3]]
```

`map(&:dup)` copies each row as well. Objects inside those rows
remain shared. Copy or freeze each layer that needs protection.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [03. Variables and scope](./03-variables-and-scope.md) ·
[Contents](./README.md#contents) ·
[05. Expressions and operators](./05-expressions-and-operators.md) →
