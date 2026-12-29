<a id="readme-top"></a>

## Input and output

A script can read its arguments, ask for input or open a file.
Start by deciding **where the data comes from** and what should
happen when there is nothing left to read.

### Arguments and environment variables

Save the examples in `order.rb`. When we run `ruby order.rb tea 3`,
Ruby puts `['tea', '3']` in `ARGV`.
Both entries are strings. In this example, running `ruby order.rb`
without arguments gives us the same order by default.

```ruby
# frozen_string_literal: true

require 'stringio'
require 'tmpdir'

item = ARGV.fetch(0, 'tea')
quantity = Integer(ARGV.fetch(1, '3'), 10)
puts "#{quantity} x #{item}" # => 3 x tea
```

`Integer(text, 10)` reads a decimal integer and rejects `'3rd'`.
Use `fetch(0)` without a default to require the first argument.

| Expression | If the setting is missing |
|---|---|
| `ENV['SHOP']` | Returns `nil`. |
| `ENV.fetch('SHOP', 'local')` | Returns `'local'`. |
| `ENV.fetch('SHOP')` | Raises `KeyError`. |
| `ENV.fetch_values('SHOP', 'REGION')` <sup>Ruby 4.1</sup> | Raises `KeyError` for a missing name unless we supply a block. |

`ENV` reads the process environment. Its values are strings too.
`fetch_values` returns them in the order we request them.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading a line

`$stdin.gets` waits for one line from standard input. We can practice
without typing anything by using `StringIO` as a file in memory.

```ruby
input = StringIO.new("tea\n\n")
p input.gets(chomp: true) # => "tea"
p input.gets(chomp: true) # => ""
p input.gets(chomp: true) # => nil
```

- `chomp: true` <sup>Ruby 2.4</sup> removes the line ending.
- An empty string means someone pressed Enter on a blank line.
- `nil` means we reached the **end of the input**. Calling
  `input.gets.chomp` at that point would raise `NoMethodError`.

<details>
<summary><strong>Under the hood</strong> · Why might <code>gets</code> try to open a file called <code>tea</code>?</summary>

A bare `gets` reads from `ARGF`. It treats the remaining arguments
in `ARGV` as filenames and reads their contents in order. With no
filenames, it reads standard input. Use `$stdin.gets` when the
arguments are order details. Use `ARGF.each_line` for a filter that
accepts files or piped input.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Printing and formatting

| Call | Where the output goes |
|---|---|
| `print 'Item? '` | Standard output, with no extra newline. |
| `puts item` | Standard output, ending the line. |
| `p item` | Standard output, using `inspect` to show quotes and escapes. |
| `warn 'Missing item'` | Standard error, separate from the order data. |

`format` builds a string. Each placeholder names a value between
`<` and `>`. Use `s` for text, `d` for an integer and `.2f` for a
number with two decimal places.

```ruby
template = '%<item>s x %<count>d at $%<price>.2f each'
line = format(template, item: item, count: quantity, price: 2.5)
puts line # => tea x 3 at $2.50 each
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Files and directories

This example creates a temporary directory and removes it, including
the receipt, when the block finishes.

```ruby
Dir.mktmpdir do |folder|
  path = File.join(folder, 'order.txt')
  File.write(path, "#{line}\n", encoding: 'UTF-8')

  p Dir.scan(folder) # => [["order.txt", :file]]
  File.foreach(path, chomp: true, encoding: 'UTF-8') do |entry|
    puts entry # => tea x 3 at $2.50 each
  end
end
```

| Task | Use |
|---|---|
| Read a small text file into one string | `File.read(path, encoding: 'UTF-8')` |
| Process a large file one line at a time | `File.foreach(path)` with a block |
| Create a file or **replace** its contents | `File.write(path, text)` |
| Append a line and close the file automatically | `File.open(path, 'a') { \|file\| file.puts(line) }` |
| Find matching paths | `Dir.glob('orders/*.txt')` |
| List entry names or names with types | `Dir.children(folder)` or `Dir.scan(folder)` <sup>Ruby 4.1</sup> |

For images and other binary data, use `File.binread` and `File.binwrite`.
A relative path starts at `Dir.pwd`, the process's working directory.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [15. Error handling](./15-error-handling.md) · [Contents](./README.md#contents) · [17. Reflection and metaprogramming](./17-metaprogramming.md) →
