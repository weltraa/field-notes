<a id='top'></a>

## Expressions and operators

An *expression* produces a value. In `3 * 2`, the `*` is the
**operator**, `3` and `2` are its **operands**, and the result is `6`.

### Common operators

Many Ruby operators are methods. In `a * b`, Ruby calls `a.*(b)`.
The receiver determines what the operation means.

```ruby
p 3 * 2    # => 6
p 'ab' * 2 # => "abab"
p [3] * 2  # => [3, 3]
```

| Operation | Operators | Example | Result |
|---|---|---|---|
| Arithmetic | `+`, `-`, `*`, `/`, `%`, `**` | `2 ** 3` | `8` |
| Equality | `==`, `!=` | `7 == 7.0` | `true` |
| Ordering | `<`, `<=`, `>`, `>=` | `4 >= 5` | `false` |
| Three-way comparison | `<=>` | `4 <=> 5` | `-1` |
| Case equality | `===` | `(1..5) === 4` | `true` |
| Pattern search | `=~`, `!~` | `'blue' =~ /lu/` | `1` |
| Bitwise operations | `&`, `\|`, `^`, `~` | `5 & 3` | `1` |
| Bit shifts | `<<`, `>>` | `3 << 1` | `6` |
| Indexing | `[]`, `[]=` | `'blue'[1]` | `"l"` |

- For numbers, `<=>` returns `-1`, `0` or `1` for less than, equal
  to or greater than. Incomparable values can give `nil`, as in
  `4 <=> '5'`.
- In [`case`](./12-control-flow.md), `when pattern` tests
  `pattern === value`. A range checks membership and a class checks
  whether the value belongs to its hierarchy.
- A [regular expression](./09-regular-expressions.md) search with
  `=~` gives the starting index or `nil`. An index of `0` is truthy.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Short-circuiting and defaults

`&&` and `||` stop as soon as they know the result. They return the
last operand evaluated, which can be any object.

| Expression | Evaluation | Example | Result |
|---|---|---|---|
| `a && b` | Evaluate `b` if `a` is truthy | `nil && 7` | `nil` |
| `a \|\| b` | Evaluate `b` if `a` is falsy | `0 \|\| 7` | `0` |
| `!a` | Negate truthiness | `!nil` | `true` |
| `test ? a : b` | Choose one branch | `3.odd? ? :odd : :even` | `:odd` |

**Safe navigation** (`&.`) <sup>Ruby 2.3</sup> skips a method call
and its argument evaluation when the receiver is `nil`. A receiver
of `false` still gets the call.

```ruby
settings = { mode: 'auto', alerts: false }

p settings[:mode]&.upcase         # => "AUTO"
p settings[:label]&.strip&.upcase # => nil
p settings[:alerts]&.to_s         # => "false"
```

Each `&.` guards a single call. Guard the next call too if the
intermediate result can be `nil`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Assignment

Assignment produces the assigned value. Each row starts with
`count = 3`.

| Expression | Effect | Final `count` |
|---|---|---|
| `count = 7` | Assign 7 | `7` |
| `count += 1` | Add one and assign the result | `4` |
| `count *= 2` | Double the value | `6` |
| `count \|\|= 7` | Assign if the current value is falsy | `3` |
| `count &&= 7` | Assign if the current value is truthy | `7` |

Use `+= 1` or `-= 1` to change a counter. Ruby has no `++` or `--`
update operators. A `||=` default replaces both `nil` and `false`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Precedence

Read from stronger to weaker binding. Operators in the same row
have the same precedence. Parentheses make the grouping explicit.

| Group | Operators |
|---|---|
| Constant lookup | `::` |
| Indexing | `[]` |
| Negation, complement and unary plus | `!`, `~`, unary `+` |
| Exponentiation | `**` |
| Unary minus | `-` |
| Multiplication, division and modulo | `*`, `/`, `%` |
| Addition and subtraction | `+`, `-` |
| Shifts | `<<`, `>>` |
| Bitwise AND | `&` |
| Bitwise OR and exclusive OR | `\|`, `^` |
| Ordering | `>`, `>=`, `<`, `<=` |
| Comparison and matching | `<=>`, `==`, `===`, `!=`, `=~`, `!~` |
| Logical AND | `&&` |
| Logical OR | `\|\|` |
| Ranges | `..`, `...` |
| Conditional | `? :` |
| Rescue modifier | `rescue` |
| Assignment | `=`, `+=`, `-=` and other assignments |
| Definition test | `defined?` |
| Keyword negation | `not` |
| Keyword conjunction and disjunction | `and`, `or` |
| Conditional and loop modifiers | `if`, `unless`, `while`, `until` |

`-2**2` gives `-4` and `(-2)**2` gives `4`. Prefer `&&` and `||` in
expressions. Ruby reads `result = a or b` as `(result = a) or b`,
so `result` holds `a` even if Ruby also evaluates `b`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Type conversions

Use `Integer` or `Float` to check a whole numeric string. `to_i`
and `to_f` accept a numeric prefix and return zero if they find none.

```ruby
p Integer('010', 10)                    # => 10
p Integer('42px', 10, exception: false) # => nil
p '42px'.to_i                           # => 42
p 'abc'.to_i                            # => 0
p Float('1.25')                         # => 1.25
p '1.25px'.to_f                         # => 1.25
p 42.to_s                               # => "42"
```

`Integer('42px')` raises `ArgumentError`. Use `exception: false`
<sup>Ruby 2.6</sup> to get `nil` for invalid input. Passing base
`10` keeps a leading zero from selecting octal.

| Target | Explicit conversion | Implicit conversion hook |
|---|---|---|
| String | `to_s` | `to_str` |
| Integer | `to_i` | `to_int` |
| Array | `to_a` | `to_ary` |
| Hash | `to_h` | `to_hash` |

String concatenation with `+` expects a string or an object that
implements `to_str`. Thus `'ID ' + 42` raises `TypeError`.
Interpolation handles the conversion in `"ID #{42}"`.

For [mixed arithmetic](./06-numbers-and-arithmetic.md), a numeric method
can call `coerce` on the right operand and retry with a compatible
pair. For example, `2.5.coerce(3)` returns `[3.0, 2.5]`. Built-in
numbers can handle common combinations directly.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [04. Identity and mutability](./04-identity-and-mutability.md) ·
[Contents](./README.md#contents) ·
[06. Numbers and arithmetic](./06-numbers-and-arithmetic.md) →
