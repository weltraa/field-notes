<a id="readme-top"></a>

## Ecosystem and tooling

Suppose another program sends us `tea,3` as a line of CSV. We need
to turn it into JSON, check that the quantity is a number and make
the same tools available to everyone working on the project.

### Core, standard library and gems

A **gem** is a versioned Ruby package. Some libraries ship with Ruby
as gems. Here is where to find the tools we need in Ruby 4.1.0.

| Where it comes from | Examples | How to use it |
|---|---|---|
| Core | `Array`, `Hash`, `Integer` | Available when Ruby starts. |
| Standard library, default gem | `json` | Load with `require 'json'`. We can update it separately. |
| Standard library, bundled gems | `csv`, `minitest`, `debug` | Shipped with Ruby. List the ones we use in the project's `Gemfile` under Bundler. |
| Other gems | `rubocop`, `steep` | Add them to the project and install them. |

**RubyGems** handles packages. Try `gem list` to see what's
installed or `gem which json` to locate a library on disk.
**Bundler** selects a compatible set of versions for a project.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Setting up a project

In an empty directory, create a file named `Gemfile`.

```ruby
# frozen_string_literal: true

source 'https://rubygems.org'

ruby '4.1.0'

gem 'csv'
gem 'json'

group :development, :test do
  gem 'debug'
  gem 'minitest'
  gem 'rubocop', require: false
end
```

Run `bundle install` in that directory. The `ruby` line checks the
interpreter version. It doesn't install Ruby for us.

| File or command | Purpose |
|---|---|
| `Gemfile` | Names the dependencies and any version constraints. |
| `Gemfile.lock` | Records the selected versions. Commit it with the application. |
| `bundle exec` | Runs a command with the project's gems. |
| `bundle update csv` | Resolves a new version of `csv` and its dependencies within the constraints. Review the lockfile changes. |

<details>
<summary><strong>Under the hood</strong> · Does installing a gem run its code in our script?</summary>

Installation makes the files available. When we use `bundle exec`,
Bundler sets up the versions our program can load. An explicit
`require 'csv'` loads the library into the running program.
`require: false` tells `Bundler.require` to skip automatic loading
for a tool like RuboCop.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### From CSV to JSON

Save this file as `order.rb` next to `Gemfile`. Run it with
`bundle exec ruby order.rb`.

```ruby
# frozen_string_literal: true

require 'csv'
require 'json'

# Converts one order line into a JSON document.
module Order
  def self.export(line)
    item, quantity = CSV.parse_line(line)
    JSON.generate(item: item, quantity: Integer(quantity, 10))
  end
end

puts Order.export('tea,3') if __FILE__ == $PROGRAM_NAME # => {"item":"tea","quantity":3}
```

`CSV.parse_line` understands quoted fields containing commas.
`Integer` converts the quantity before `JSON.generate` writes it.
That is why the JSON contains `3` instead of `"3"`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Tests and debugging

Save this as `order_test.rb`. Run `bundle exec ruby order_test.rb`
to let Minitest find and run the methods starting with `test_`.

```ruby
# frozen_string_literal: true

require 'minitest/autorun'
require_relative 'order'

# Checks the data another program will receive.
class OrderTest < Minitest::Test
  def test_quantity_is_a_number
    data = JSON.parse(Order.export('tea,3'))
    assert_equal 3, data.fetch('quantity')
  end

  def test_invalid_quantity
    assert_raises(ArgumentError) { Order.export('tea,three') }
  end
end
```

The first test reads the JSON back. This lets us check the value
without depending on spaces or the order of the fields. The second
checks which exception a bad quantity raises.

To inspect the conversion, run `bundle exec rdbg order.rb`.
Use `break order.rb:9` to stop at `CSV.parse_line`, then `continue`
to reach it. Step over the assignment with `next`. At this point
`p quantity` shows `"3"`. Use `continue` again to finish.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Style and type checks

**RuboCop** checks Ruby code for style, likely bugs and other
issues. Save these settings as `.rubocop.yml` to use Ruby 4.1
syntax and enable new checks as they become available.

```yaml
AllCops:
  TargetRubyVersion: 4.1
  NewCops: enable
```

- `bundle exec rubocop` reports issues with their file and line.
- `bundle exec rubocop -a` applies corrections classified as safe.
  Review the diff and rerun the tests.
- `bundle exec rubocop --show-cops Style/StringLiterals` explains
  the rule behind a particular suggestion.

For optional static typing, **RBS** describes method signatures.
For example, `sig/order.rbs` can describe our method like this.

```rbs
module Order
  def self.export: (String line) -> String
end
```

A type checker such as **Steep** can compare the implementation
with the signature. Ruby still runs the same `order.rb`. Both
`'tea,3'` and `'tea,three'` are strings. We need the check inside
`export` to decide which quantity we can use.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [19. Runtime and memory](./19-runtime-and-memory.md) · [Contents](./README.md#contents)
