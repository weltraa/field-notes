<a id='top'></a>

## Program structure

Ruby runs the top-level code in a file in order. A script can start
with a single expression such as `puts 3 * 4`.

### Running a file

Save this example as `area.rb` and run `ruby area.rb`.

```ruby
# frozen_string_literal: true

def area(width, height)
  width * height
end

if __FILE__ == $PROGRAM_NAME
  puts "Area = #{area(3, 4)}" # => Area = 12
end
```

`def` defines a [method](./14-methods-and-arguments.md). A call to
`area(3, 4)` runs its body and returns the value of the last expression.

`__FILE__` names the current source file. `$PROGRAM_NAME` names the
script we started. The guard runs the example when we start `area.rb`
directly. Another file can load the method without printing the result.

| Command | Purpose |
|---|---|
| `ruby -v` | Show the interpreter and version. |
| `ruby -c area.rb` | Check syntax without executing the program. |
| `ruby area.rb` | Run a file. |
| `ruby -e 'puts 3 * 4'` | Execute Ruby code from the command line. |
| `irb` | Start an interactive Ruby session. |

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Reading Ruby code

- A newline usually ends an expression. Ruby keeps reading after an
  opening parenthesis or a trailing binary operator such as `+`.
- Indent a method or conditional body by two spaces. `end` closes it.
- `#` starts a line comment outside a literal. Inside double quotes,
  `#{...}` inserts the value of an expression.
- The **magic comment** `# frozen_string_literal: true`
  <sup>Ruby 2.3</sup> at the top of a file
  [freezes](./04-identity-and-mutability.md#copying-and-freezing)
  its static string literals.

IRB displays the result of each expression. A script only prints
what we ask it to. `puts` writes text followed by a newline. `p`
uses the object's `inspect` representation, including string quotes.

```ruby
text = 'hello'
puts text # => hello
p text    # => "hello"
```

<p align='right'>(<a href='#top'>back to top</a>)</p>

### The current object

`self` is the current object. A call without an explicit receiver,
such as `puts text`, uses `self`. At the top level Ruby displays the
current object as `main`.

```ruby
p self                # => main
p self.class          # => Object
p method(:puts).owner # => Kernel
```

`Object` includes the `Kernel` module, which provides `puts` as a
private instance method. Inside a class body, `self` is the class
object. Inside an instance method, `self` is the receiving instance.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Loading other files

| Call | Where Ruby looks | When the file runs |
|---|---|---|
| `require_relative 'area'` | Beside the calling file | Once per feature |
| `require 'json'` | Load path and available gems | Once per feature |
| `load './area.rb'` | Current working directory | Every call |

`require` and `require_relative` return `true` when they load a
feature and `false` if it was already loaded. A missing file raises
`LoadError`.

The working directory depends on where we run the command. To locate
a data file next to the script, use `File.join(__dir__, 'data.csv')`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

[Contents](./README.md#contents) ·
[02. Objects and data types](./02-objects-and-data-types.md) →
