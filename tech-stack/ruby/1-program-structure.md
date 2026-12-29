<a id="readme-top"></a>

## Program structure

A Ruby program can start with a single line. Save the code below in
`receipt.rb` and run it with `ruby receipt.rb`.

### Running a file

```ruby
# frozen_string_literal: true

def subtotal(price, quantity)
  price * quantity
end

if __FILE__ == $PROGRAM_NAME
  cents = subtotal(250, 3)
  puts "Total in cents is #{cents}" # => Total in cents is 750
end
```

Ruby reads the file from the top. The `def` line defines a method.
Its body runs when we call `subtotal(250, 3)`. The last expression
in that body gives us the result, `750`.

| Command | What does it do? |
|---|---|
| `ruby -v` | Show the interpreter and version. |
| `ruby -c receipt.rb` | Check the syntax without running the program. |
| `ruby receipt.rb` | Run the file. |
| `ruby -e 'puts 250 * 3'` | Run a short piece of Ruby from the shell. |
| `irb` | Start an interactive session. Try typing `250 * 3`. |

**Why the guard?** `__FILE__` names the current file. `$PROGRAM_NAME`
names the script we started. If another file loads `receipt.rb`,
Ruby skips the `if` body. The other file can use `subtotal` without
printing a sample receipt.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading Ruby code

- A newline usually ends an expression. Ruby continues reading when
  something is missing, as after a trailing `+` or an opening `(`.
- Indent the body of a method or an `if` by **two spaces**.
  `end` closes the construct.
- `#` starts a comment outside a string. Inside double quotes,
  `#{cents}` inserts the value of the expression.
- The first line is a **magic comment**. It tells Ruby to freeze
  static string literals in this file <sup>Ruby 2.3</sup>.
  [Freezing](./14-identity-and-mutability.md) prevents changes to an object.

An expression can have a value even when it prints nothing. In IRB,
`subtotal(250, 3)` would display `750` once the method is defined.
In a script, `puts` writes that value to the terminal.
We'll also use `p` to see how Ruby represents a value, including
quotes around strings. The comment `# =>` shows the expected output.

<details>
<summary><strong>Under the hood</strong> · Who receives a call to <code>puts</code>?</summary>

There is already a current object, `self`, when a file starts.
At the top level it is an object Ruby displays as `main`.
Ruby finds `puts` in `Kernel`, a module included in `Object`.
That is why we can call `puts` without creating an object first.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Loading other files

Suppose `app.rb` sits next to `receipt.rb`. Put
`require_relative 'receipt'` at the top of `app.rb` to use `subtotal`.

| Call | Where Ruby looks | When it runs the file |
|---|---|---|
| `require_relative 'receipt'` | Relative to the file making the call | Once per loaded feature |
| `require 'json'` | On the load path, including available gems | Once per loaded feature |
| `load './receipt.rb'` | Here, relative to the working directory | Every time |

`require` returns `true` the first time it loads a feature and `false`
if it was already loaded. A missing file raises `LoadError`.
For a path to a data file next to the script, use
`File.join(__dir__, 'prices.csv')`. The working directory can change
depending on where we run the command.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

[Contents](./README.md#contents) · [2. Objects and data types](./2-objects-and-data-types.md) →
