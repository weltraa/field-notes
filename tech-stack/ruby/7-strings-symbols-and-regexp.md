<a id="readme-top"></a>

## Strings, symbols and regular expressions

Use a `String` for text, a `Symbol` for a name and a `Regexp` for a
pattern we want to find in text.

### Strings

Single quotes keep most characters as written. Double quotes let
us insert the value of an expression with `#{...}` and interpret
escapes such as `\n` and `\t`.

```ruby
# frozen_string_literal: true

drink = 'coffee'
cups = 2
puts "#{cups} cups of #{drink}" # => 2 cups of coffee
```

| What do we need? | Expression | Result |
|---|---|---|
| First or last character | `drink[0]`, `drink[-1]` | `"c"`, `"e"` |
| Three characters from index 1 | `drink[1, 3]` | `"off"` |
| A substring test | `drink.include?('fee')` | `true` |
| Uppercase text | `drink.upcase` | `"COFFEE"` |
| Remove surrounding whitespace | `' tea '.strip` | `"tea"` |
| Split at each comma | `'tea,milk'.split(',')` | `["tea", "milk"]` |
| Replace the first match | `drink.sub('f', 'x')` | `"coxfee"` |
| Replace all matches | `drink.gsub('f', 'x')` | `"coxxee"` |

The file starts with `# frozen_string_literal: true` <sup>Ruby 2.3</sup>.
It freezes ordinary string literals. Here the leading `+` gives us a
mutable copy so we can append text with `<<`.

```ruby
label = +'Hot '
label << drink
p label # => "Hot coffee"
```

**What does the bang mean?** Here `upcase` returns a new string.
`upcase!` tries to change its receiver and returns `nil` if there was
nothing to change. On a frozen string it can raise `FrozenError`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Encoding and length

A string has **bytes** and an **encoding** that tells Ruby how to
interpret them. For a UTF-8 string, `length` counts code points.
Several code points can form one visible character.

```ruby
accented = "e\u0301"
p accented.encoding.name          # => "UTF-8"
p accented.bytesize               # => 3
p accented.length                 # => 2
p accented.grapheme_clusters.size # => 1
```

The letter `e` takes one byte and the combining accent takes two.
Use `grapheme_clusters` <sup>Ruby 2.5</sup> to work with them together.

| Method | What does it do? |
|---|---|
| `valid_encoding?` | Check whether the bytes form valid text in the current encoding. |
| `encode('UTF-8')` | Convert the text to UTF-8. |
| `force_encoding('UTF-8')` | Change the encoding label in place, leaving the bytes intact. |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Symbols

The name `:price` and the string `'price'` are different
[hash keys](./8-collections.md#hashes). We often use symbols for
field names and strings for the text we display.

```ruby
field = :price
name = field.to_s
p name         # => "price"
p name.to_sym  # => :price
p name.frozen? # => true
```

`Symbol#name` <sup>Ruby 3.0</sup> returns a frozen string.
`Symbol#to_s` now does the same <sup>Ruby 4.1</sup>.
Use `field.to_s.dup` if we need to edit it.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Regular expressions

Suppose a product code must have two uppercase letters, a hyphen
and three digits. Write the pattern between slashes.

```ruby
pattern = /\A(?<section>[A-Z]{2})-(?<number>\d{3})\z/
code = 'TE-042'

p pattern.match?(code)   # => true
p pattern.match?('TE-4') # => false

match = pattern.match(code)
p match[:section] # => "TE"
p match[:number]  # => "042"
```

| Part | Meaning |
|---|---|
| `\A` and `\z` | Start and end of the entire string |
| `^` and `$` | Start and end of a line |
| `[A-Z]{2}` | Exactly two uppercase ASCII letters |
| `\d{3}` | Exactly three digits |
| `(?<number>...)` | Capture the matching text under the name `number` |
| `/tea/i` | Ignore case |

Use `match?` <sup>Ruby 2.4</sup> for a yes-or-no answer. Use `match`
for a `MatchData` object or `nil` on failure. Check for `nil` before
reading captures when the input may be invalid.

<details>
<summary><strong>Under the hood</strong> · Why can a whole-line check accept extra text?</summary>

In `"TE-042\nextra"`, the first line ends just after `2`. The anchor
`$` can match there. The anchor `\z` can only match after `extra`.

```ruby
input = "TE-042\nextra"
p input.match?(/^TE-\d{3}$/) # => true
p pattern.match?(input)      # => false
```

For a field that must contain a single code, use `\A` and `\z`.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [6. Numbers and arithmetic](./6-numbers-and-arithmetic.md) · [Contents](./README.md#contents) · [8. Collections](./8-collections.md) →
