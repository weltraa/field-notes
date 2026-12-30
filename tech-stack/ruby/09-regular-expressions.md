<a id='top'></a>

## Regular expressions

A `Regexp` describes a pattern to find in a string. Write the pattern
between slashes and place any options after the closing slash.

### Testing and finding matches

Use `match?` <sup>Ruby 2.4</sup> for a boolean result. The `=~`
operator returns the first matching character index or `nil`.
A match at index zero counts as [truthy][truthiness].

```ruby
p /blue/i.match?('Blue') # => true
p 'blue' =~ /b/          # => 0
p 'blue' =~ /x/          # => nil
p 'blue' !~ /x/          # => true
```

`=~` and `match` update the current match information available
through `Regexp.last_match` and `$~`. `match?` leaves it unchanged.

[truthiness]: ./02-objects-and-data-types.md#booleans-nil-and-truthiness

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Patterns and anchors

| Part | Meaning |
|---|---|
| `\A` and `\z` | Start and end of the entire string |
| `^` and `$` | Start and end of a line |
| `[A-Z]{2}` | Exactly two uppercase ASCII letters |
| `\d{3}` | Exactly three ASCII digits |
| `\d+` | One or more ASCII digits |
| `(?<name>...)` | Capture a match under the given name |
| `/blue/i` | Ignore case |

Use `\A` and `\z` to validate a complete string. A line anchor can
match before or after a newline inside the input.

```ruby
text = "AB-042\nextra"

p text.match?(/^[A-Z]{2}-\d{3}$/)   # => true
p text.match?(/\A[A-Z]{2}-\d{3}\z/) # => false
```

Here `$` matches after `2`, while `\z` can match only after `extra`.
In Ruby the `m` option lets `.` match newlines. The line anchors
work independently of that option.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Captures

`match` returns a `MatchData` object or `nil`. Check for a match before
reading captures. Index `0` holds the whole match. A named group
can be read with a symbol or a string.

```ruby
pattern = /\A(?<section>[A-Z]{2})-(?<number>\d{3})\z/
match = pattern.match('AB-042')

if match
  p match[0]                  # => "AB-042"
  p match[:section]           # => "AB"
  p match[:number]            # => "042"
  p match.integer_at(:number) # => 42
end
```

`MatchData#integer_at` <sup>Ruby 4.1</sup> reads an integer from
a capture in base ten by default. It accepts a numeric prefix like
`String#to_i`. Here the pattern requires all three digits.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Extracting and replacing text

`scan` collects successive matches. Use `sub` to replace the first
match or `gsub` to replace every match. A block can compute a
replacement from each matched string.

```ruby
text = 'x=12 y=3'

p text.scan(/\d+/)                    # => ["12", "3"]
p text.sub(/\d+/, '?')                # => "x=? y=3"
p text.gsub(/\d+/) { |n| n.to_i * 2 } # => "x=24 y=6"
```

To match variable text literally, escape it before interpolation,
as in `/#{Regexp.escape(text)}/`. Use `Regexp.new` to compile a
pattern from a string. Direct instances of `Regexp`, including
those created with `Regexp.new`, are frozen <sup>Ruby 4.1</sup>.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [08. Symbols](./08-symbols.md) ·
[Contents](./README.md#contents) ·
[10. Arrays and ranges](./10-arrays-and-ranges.md) →
