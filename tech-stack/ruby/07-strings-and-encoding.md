<a id='top'></a>

## Strings and encoding

A `String` holds bytes and an encoding that tells Ruby how to
interpret them. Ruby source files use UTF-8 by default.

### String literals and interpolation

Single quotes preserve most characters as written. Use `\'` for a
single quote and `\\` for a backslash. Double quotes interpret
escapes such as `\n` and `\t` and support **interpolation** with
`#{...}`.

```ruby
name = 'Ada'
p "Hi, #{name}" # => "Hi, Ada"
p 'a\nb'.length # => 4
p "a\nb".length # => 3
```

`%q(...)` and `%Q(...)` follow the single- and double-quote rules,
respectively. Use `%w[red green]` for an array of words and `%W[...]`
when the words need interpolation.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Indexing and transforming text

For these expressions, `word = 'hello'`. Indices start at zero.
A negative index counts backward from the end.

| Expression | Result |
|---|---|
| `word[0]`, `word[-1]` | `"h"`, `"o"` |
| `word[1, 3]` | `"ell"` |
| `word[1...4]` | `"ell"` |
| `word.include?('ll')` | `true` |
| `word.upcase` | `"HELLO"` |
| `' hello '.strip` | `"hello"` |
| `'red,blue'.split(',')` | `["red", "blue"]` |
| `word.sub('l', 'x')` | `"hexlo"` |
| `word.gsub('l', 'x')` | `"hexxo"` |

`word[start, length]` takes a character count as its second argument.
A [range](./10-arrays-and-ranges.md) supplies endpoints. `sub`
replaces the first match and `gsub` replaces all matches. Both also
accept [regular expressions](./09-regular-expressions.md).

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Mutable strings

With frozen string literals enabled, use unary `+` to get a mutable
string. It copies a frozen string and returns an already mutable
string unchanged. Use `dup` when the copy must be independent.

```ruby
text = +'ab'
text << 'c'
p text.upcase  # => "ABC"
p text         # => "abc"
p text.upcase! # => "ABC"
p text.upcase! # => nil
```

`<<` appends in place. A trailing `!` conventionally flags a riskier
variant of a method. Here `upcase!` changes the receiver and returns
it, or returns `nil` if nothing changed. Calling it on a frozen
string raises `FrozenError`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Encoding and length

For valid UTF-8, `bytesize` counts bytes and `length` counts Unicode
code points. Several code points can form a single visible character.

```ruby
text = "e\u0301"

p text.encoding.name            # => "UTF-8"
p text.bytesize                 # => 3
p text.length                   # => 2
p text.grapheme_clusters.size   # => 1
p text == 'é'                   # => false
p text.unicode_normalize == 'é' # => true
```

The letter `e` takes one byte and the combining accent takes two.
`grapheme_clusters` <sup>Ruby 2.5</sup> groups them together.
`unicode_normalize` uses Unicode Normalization Form C by default,
combining this pair into a single code point.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Converting encodings

`encode` converts the bytes to represent the same text in another
encoding. `force_encoding` changes only the label on the receiver.

```ruby
text = 'é'.encode('ISO-8859-1')
p text.bytes                 # => [233]
p text.encode('UTF-8').bytes # => [195, 169]

text.force_encoding('UTF-8')
p text.bytes           # => [233]
p text.valid_encoding? # => false
```

Use `valid_encoding?` to check whether the current bytes are valid
under the assigned encoding. Relabel bytes only when we know the
encoding they actually use.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [06. Numbers and arithmetic](./06-numbers-and-arithmetic.md) ·
[Contents](./README.md#contents) ·
[08. Symbols](./08-symbols.md) →
