<a id="readme-top"></a>

## Operators and expressions

An **expression** produces a value. In `3 * 2`, the `*` is the
**operator**, `3` and `2` are its **operands**, and the result is `6`.

### Common operators

Many operators are methods. The object on the left decides what
`*` means in each expression.

```ruby
# frozen_string_literal: true

p 3 * 2      # => 6
p 'ha' * 2   # => "haha"
p [3] * 2    # => [3, 3]
```

| Operation | Operators | Example | Result |
|---|---|---|---|
| [Arithmetic](./6-numbers-and-arithmetic.md) | `+`, `-`, `*`, `/`, `%`, `**` | `2 ** 3` | `8` |
| Equality | `==`, `!=` | `7 == 7.0` | `true` |
| Ordering | `<`, `<=`, `>`, `>=` | `4 >= 5` | `false` |
| Three-way comparison | `<=>` | `4 <=> 5` | `-1` |
| Case equality | `===` | `(1..5) === 4` | `true` |
| Pattern search | `=~`, `!~` | `'tea' =~ /ea/` | `1` |
| Bitwise operations | `&`, `\|`, `^`, `~` | `5 & 3` | `1` |
| Bit shifts | `<<`, `>>` | `3 << 1` | `6` |
| Indexing | `[]`, `[]=` | `'tea'[1]` | `"e"` |

For numbers, `<=>` returns `-1`, `0` or `1` for less than, equal to
or greater than. It can also return `nil` for incomparable values
such as `4 <=> '5'`.

A successful `=~` returns the starting index, including `0`.
A failed search returns `nil`. Use `match?` <sup>Ruby 2.4</sup> when
you only need a boolean.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Short-circuiting and defaults

`&&` and `||` stop as soon as they know the result. They return the
last operand they evaluated, which can be any object.

| Expression | When does Ruby evaluate `b`? | Example | Result |
|---|---|---|---|
| `a && b` | `a` is truthy | `nil && 7` | `nil` |
| `a \|\| b` | `a` is falsy | `0 \|\| 7` | `0` |
| `!a` | No second operand | `!nil` | `true` |
| `test ? a : b` | `test` is falsy | `4.even? ? :even : :odd` | `:even` |

**Safe navigation** (`&.`) <sup>Ruby 2.3</sup> skips a method call
when its receiver is `nil`. It still calls the method on `false`.

```ruby
profile = { name: 'Ada', alerts: false }

p profile[:name]&.upcase   # => "ADA"
p profile[:city]&.upcase   # => nil
p profile[:alerts]&.to_s   # => "false"
```

One `&.` guards one call. If the next result might also be `nil`,
guard the next call too, as in `profile[:city]&.strip&.upcase`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Assignment and precedence

Each row starts with `count = 3`. An assignment also produces the
assigned value.

| Expression | What does Ruby do? | Final `count` |
|---|---|---|
| `count = 7` | Assign `7` | `7` |
| `count += 1` | Add one and assign the result | `4` |
| `count *= 2` | Double the value | `6` |
| `count \|\|= 7` | Assign only if the current value is falsy | `3` |
| `count &&= 7` | Assign only if the current value is truthy | `7` |

Use `+= 1` or `-= 1` to change a counter. Ruby has no `++` or `--`
update operators. A `||=` default will replace both `nil` and `false`.

**Which operation comes first?** Read down the table from stronger
to weaker binding. Parentheses let us choose a different grouping.

| Higher to lower precedence | Operators in each group |
|---|---|
| Logical negation, bitwise complement, unary plus | `! ~ +` |
| Powers, then negation | `**` then unary `-` |
| Multiplication, then addition | `* / %` then `+ -` |
| Shifts, then bitwise operations | `<< >>` then `&` then `\| ^` |
| Order, then equality and matching | `> >= < <=` then `<=> == === != =~ !~` |
| Logical operations | `&&` then `\|\|` |
| Ranges, then the conditional operator | `.. ...` then `? :` |
| Assignment | `= += -=` and other assignments |
| Low-precedence keywords | `not` then `and or` |

For example, `-2**2` gives `-4` and `(-2)**2` gives `4`.
Prefer `&&` and `||` in expressions. In `result = a or b`, Ruby
assigns `a` first, even if it later evaluates `b`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Type conversions

**Are we reading a number or accepting a numeric prefix?** Use
`Integer` or `Float` to check a whole string. String methods such
as `to_i` and `to_f` stop at the first invalid character.

```ruby
p Integer('42', 10)                     # => 42
p Integer('42px', 10, exception: false) # => nil
p '42px'.to_i                           # => 42
p 'tea'.to_i                            # => 0
p Float('1.25')                         # => 1.25
p 42.to_s                               # => "42"
```

`Integer('42px')` raises `ArgumentError`. Use `exception: false`
<sup>Ruby 2.6</sup> to get `nil` on invalid input. A base of `10`
keeps a leading zero in `'010'` from changing the base to octal.

| Target | Explicit conversion | Method Ruby can ask for implicitly |
|---|---|---|
| String | `to_s` | `to_str` |
| Integer | `to_i` | `to_int` |
| Array | `to_a` | `to_ary` |
| Hash | `to_h` | `to_hash` |

For example, `'ID ' + 42` raises `TypeError`. String concatenation
expects a string or an object that implements `to_str`. Use
`"ID #{42}"` to insert a number into text.

<details>
<summary><strong>Under the hood</strong> · Why does mixing integers and floats work?</summary>

Ruby supports mixed arithmetic such as `3 + 2.5`. When a numeric
method needs help with an unfamiliar operand, it can call `coerce`
on the right operand and retry with a compatible pair. For example,
`2.5.coerce(3)` returns `[3.0, 2.5]`. Built-in numbers also have
shortcuts for common combinations.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [3. Variables and scope](./3-variables-and-scope.md) · [Contents](./README.md#contents) · [5. Control flow](./5-control-flow.md) →
