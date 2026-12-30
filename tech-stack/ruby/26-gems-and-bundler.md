<a id='top'></a>

## Gems and Bundler

A **gem** is a versioned Ruby package. **RubyGems** installs and
locates gems. **Bundler** selects compatible versions for a project.

### Core, standard library and gems

Ruby 4.1.0 includes libraries distributed in several ways.

| Distribution | Examples | How to use them |
|---|---|---|
| Core | `Array`, `Hash`, `Integer` | Available at startup. |
| Default gem | `json` | Load with `require 'json'`. |
| Bundled gem | `csv`, `minitest`, `debug` | List it when using Bundler. |
| External gem | `rubocop`, `steep` | Add it to the project and install it. |

Default gems ship with Ruby and can be updated separately. Bundled gems
also ship with Ruby, but Bundler needs them in the project's dependencies.
Use `gem list` to see installed gems and `gem which json` to locate
the file that `require 'json'` would load.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Project dependencies

A `Gemfile` declares the project's requirements. Save this one in an
empty directory. The `ruby` line checks the interpreter version when
Bundler runs. Install Ruby separately.

**`Gemfile`**

```ruby
# frozen_string_literal: true

source 'https://rubygems.org'

ruby '4.1.0'

gem 'csv'
gem 'json'

group :development, :test do
  gem 'debug'
  gem 'minitest'
  gem 'rubocop', '1.93.0', require: false
end
```

Run `bundle install` to resolve and install the gems. The first run
creates `Gemfile.lock`, which records the selected versions, including
indirect dependencies. Commit the lockfile with the application.

| Command | Purpose |
|---|---|
| `bundle install` | Install the locked versions when possible. |
| `bundle check` | Check that the required gems are installed. |
| `bundle exec ruby point.rb` | Run a file with the project's gems. |
| `bundle update csv` | Resolve new versions for `csv` and its dependencies. |

Review lockfile changes after an update. Version constraints in the
`Gemfile` still apply.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Loading a library

`bundle exec` sets up the project's load paths. A
[`require` call](./01-program-structure.md#loading-other-files)
loads a library into the running program. The `require: false` option
tells `Bundler.require` to skip automatic loading for that gem.

Save this file beside the `Gemfile` and run `bundle exec ruby point.rb`.

**`point.rb`**

```ruby
# frozen_string_literal: true

require 'csv'
require 'json'

# Converts a coordinate pair from CSV to JSON.
module Point
  def self.export(line)
    x, y = CSV.parse_line(line)
    JSON.generate(x: Integer(x, 10), y: Integer(y, 10))
  end
end

puts Point.export('3,4') if __FILE__ == $PROGRAM_NAME
```

`CSV.parse_line` handles quoted fields and returns strings for the two
coordinates. `Integer` converts each to a decimal integer, so the output
is `{"x":3,"y":4}`. An invalid number such as `"abc"` raises
`ArgumentError`.

The file guard lets a [test](./27-testing-and-tooling.md#minitest)
load the module without printing the example.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [25. Runtime and memory](./25-runtime-and-memory.md) ·
[Contents](./README.md#contents) ·
[27. Testing and tooling](./27-testing-and-tooling.md) →
