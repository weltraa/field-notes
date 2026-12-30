<a id='top'></a>

## Testing and tooling

These examples use the [`Gemfile` and `point.rb`](./26-gems-and-bundler.md)
from the previous chapter. Run commands in the directory containing
the `Gemfile`.

### Minitest

Minitest runs methods whose names start with `test_`. Each test
checks an observable result or an expected failure.

**`point_test.rb`**

```ruby
# frozen_string_literal: true

require 'minitest/autorun'
require_relative 'point'

# Checks the coordinates received by a JSON consumer.
class PointTest < Minitest::Test
  def test_coordinates_are_numbers
    data = JSON.parse(Point.export('3,4'))
    assert_equal 3, data.fetch('x')
    assert_equal 4, data.fetch('y')
  end

  def test_invalid_coordinate
    assert_raises(ArgumentError) { Point.export('3,abc') }
  end
end
```

Run `bundle exec ruby point_test.rb`. The first test parses the result
so whitespace and key order have no effect. The second verifies which
exception a bad coordinate raises.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Debugging

The `debug` gem provides the `rdbg` debugger. Start it with
`bundle exec rdbg point.rb`. At the first prompt, enter the following
commands one at a time.

| Command | Effect |
|---|---|
| `break point.rb:9` | Set a breakpoint on the CSV assignment. |
| `continue` | Run until the breakpoint. |
| `next` | Execute the assignment and stop at the next line. |
| `p [x, y]` | Inspect the fields before conversion. |
| `continue` | Finish the program. |

After `next`, the debugger stops at line 10. Inspecting the fields
shows `["3", "4"]`. Both are still strings because the calls to
`Integer` have yet to run.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### RuboCop

RuboCop checks style and flags potential bugs. Save this configuration
beside the `Gemfile`. `TargetRubyVersion` selects the Ruby syntax to
check. `NewCops` enables newly introduced rules.

**`.rubocop.yml`**

```yaml
AllCops:
  TargetRubyVersion: 4.1
  NewCops: enable
```

- `bundle exec rubocop` reports offenses with file and line numbers.
- `bundle exec rubocop --show-cops Style/StringLiterals` explains one rule.
- `bundle exec rubocop -a` applies corrections marked safe. Review the
  changes and run the tests again.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### RBS and static checks

**RBS** describes Ruby interfaces in separate signature files. For
example, the signature below says that the module method `Point.export`
accepts one string and returns a string.

**`sig/point.rbs`**

```rbs
module Point
  def self.export: (String line) -> String
end
```

A type checker such as **Steep** can compare an implementation with its
signature. Ruby runs `point.rb` independently of the signature. Both
`'3,4'` and `'3,abc'` are strings, so the implementation still needs to
check that each field represents an integer.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [26. Gems and Bundler](./26-gems-and-bundler.md) ·
[Contents](./README.md#contents)
