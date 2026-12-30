<a id='top'></a>

## Input and output

### Arguments and environment variables

`ARGV` holds command-line arguments as strings. Running
`ruby example.rb 12` gives the script `ARGV == ['12']`.
`ENV` provides access to the process environment, also as strings.

| Expression | If the argument or setting is missing |
|---|---|
| `ARGV[0]` | Returns `nil`. |
| `ARGV.fetch(0)` | Raises `IndexError`. |
| `ARGV.fetch(0, '10')` | Returns `'10'`. |
| `ENV['MODE']` | Returns `nil`. |
| `ENV.fetch('MODE')` | Raises `KeyError`. |
| `ENV.fetch('MODE', 'local')` | Returns `'local'`. |

Use `Integer(ARGV.fetch(0, '10'), 10)` to read a decimal integer.
Invalid text such as `'12px'` raises `ArgumentError`.

`ENV.fetch_values('MODE', 'PORT')` <sup>Ruby 4.1</sup> returns the
values in the requested order. A missing name raises `KeyError` unless
we supply a block that receives the name and returns a fallback.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Reading a line

`$stdin.gets` reads a line from standard input. The option
`chomp: true` <sup>Ruby 2.4</sup> removes the line ending. We can use
`StringIO` to try the same operation on a string in memory.

```ruby
require 'stringio'

input = StringIO.new("abc\n\n")
p input.gets(chomp: true) # => "abc"
p input.gets(chomp: true) # => ""
p input.gets(chomp: true) # => nil
```

With `chomp: true`, a blank line gives `""` and **end of input** gives
`nil`. Calling `input.gets.chomp` at that point raises `NoMethodError`.

A bare `gets` reads from `ARGF`, which treats the remaining entries
in `ARGV` as filenames and reads them in order. With no filenames it
reads standard input. Use `ARGF.each_line` for a filter that accepts
files or piped input. Use `$stdin.gets` when arguments have other uses.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Printing and formatting

| Call | Effect |
|---|---|
| `print 'Name? '` | Write to standard output without adding a newline. |
| `puts text` | Write a line to standard output. |
| `p text` | Write the result of `inspect`, showing quotes and escapes. |
| `warn 'Missing name'` | Write a diagnostic to standard error. |

`format` builds a string. A named placeholder selects a key between
`<` and `>`. Use `s` for text, `d` for integers and `.2f` for a number
with two decimal places.

```ruby
template = '%<name>s, n=%<count>d, mean=%<mean>.2f'
puts format(template, name: 'A', count: 2, mean: 3.5)
# => A, n=2, mean=3.50
```

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Files and directories

Relative paths start at `Dir.pwd`, the process's working directory.
Use `File.join` to combine path components.

| Call | Effect |
|---|---|
| `File.read(path, encoding: 'UTF-8')` | Read the entire text file. |
| `File.foreach(path)` | Process one line at a time with a block. |
| `File.write(path, text)` | Create a file or replace its contents. |
| `File.open(path, 'a')` | Open a file for appending. |
| `Dir.glob('*.txt')` | Find paths matching the pattern. |
| `Dir.children(folder)` | List entry names, excluding `.` and `..`. |

`File.open` closes the file when its block finishes, even on an
exception. `Dir.mktmpdir` likewise removes the temporary directory
and its contents after the block.

```ruby
require 'tmpdir'

Dir.mktmpdir do |folder|
  path = File.join(folder, 'lines.txt')
  File.write(path, "one\n", encoding: 'UTF-8')
  File.open(path, 'a:UTF-8') { |file| file.puts('two') }

  p Dir.scan(folder) # => [["lines.txt", :file]]
  File.foreach(path, chomp: true, encoding: 'UTF-8') do |line|
    puts line
  end
  # => one
  # => two
end
```

`Dir.scan` <sup>Ruby 4.1</sup> pairs each entry name with its file
type. For binary data, use `File.binread` and `File.binwrite`.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [21. Error handling](./21-error-handling.md) ·
[Contents](./README.md#contents) ·
[23. Reflection and metaprogramming](./23-reflection-and-metaprogramming.md) →
