<a id="readme-top"></a>

## Runtime and memory

Ruby is the language. **CRuby**, also called MRI, is the implementation
we use here. Other implementations can run the same Ruby program with
a different virtual machine or garbage collector.

### From source to instructions

```ruby
# frozen_string_literal: true

p RUBY_ENGINE  # => "ruby"
p RUBY_VERSION # => "4.1.0"
```

When we run `ruby receipt.rb`, CRuby has a few jobs to do before
we see a total on screen.

| Step | What happens to `2 + 3`? |
|---|---|
| Parse | The parser recognizes a call to `+` with `2` on the left and `3` on the right. |
| Compile | The compiler turns that tree of expressions into a sequence of instructions called **bytecode**. |
| Execute | The virtual machine follows the instructions and produces `5`. |

Prism became CRuby's default parser in Ruby 3.4.
The virtual machine is also known as **YARV**.

<details>
<summary><strong>Under the hood</strong> · Can we see those instructions?</summary>

```ruby
sequence = RubyVM::InstructionSequence.compile('2 + 3')
p sequence.disasm.include?('opt_plus') # => true
```

`disasm` returns a readable listing. In this build, `opt_plus`
gives the VM a fast way to add two integers when the usual `+`
method applies. Ruby can still call a custom `+` method for another
object. Instruction names can change between CRuby releases.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Interpreters and JIT compilers

The interpreter runs bytecode. A **just-in-time compiler** (JIT)
can translate frequently executed code into native instructions
while the program runs.

| To try | Command on a build that supports it |
|---|---|
| YJIT <sup>Ruby 3.1</sup> | `ruby --yjit app.rb` |
| ZJIT <sup>Ruby 4.0</sup> | `ruby --zjit app.rb` |

Use `ruby --help` to check the options available in your build.
Compilation takes time and memory. Measure a short script from
startup to exit. For a long-running service, also measure it after
it has handled enough requests to warm up.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Which objects stay alive?

Imagine we remove a receipt from the current order but keep a
copy of the **reference** in our history.

```ruby
current = { item: 'tea' }
history = [current]
current = nil

p current        # => nil
p history.first  # => {item: "tea"}
history.clear
```

Setting `current` to `nil` removes one way to reach the hash.
As long as `history` holds it, the hash stays alive. After `clear`,
the hash can be collected if nothing else still refers to it.

CRuby's default **garbage collector** (GC) starts from live references
such as local variables in use and constants. It marks the objects
it can reach and reclaims space from unreachable ones. Even two
objects that point to each other can be collected if nothing outside
the pair can reach them.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Reading memory statistics

Suppose a program uses more memory after each request. Start by
asking whether it creates many temporary objects or keeps old ones.

```ruby
before = GC.stat(:total_allocated_objects)
labels = Array.new(100) { |index| "Order #{index}" }
after = GC.stat(:total_allocated_objects)

p after - before >= labels.size # => true
```

The difference counts allocations during the interval. The runtime
may allocate other objects too, so the exact number can vary.

| Counter | What it tells us |
|---|---|
| `GC.stat(:total_allocated_objects)` | How many objects have been allocated, including those already collected. |
| `GC.stat(:heap_live_slots)` | How many heap slots are occupied now. Use a separate measurement for bytes. |
| `GC.stat(:count)` | How many collections have run for this heap. |
| `GC.stat(:count, process: true)` <sup>Ruby 4.1</sup> | How many collections have run across the process. |

With CRuby's default collector, each [Ractor](./18-concurrency.md#ractors)
has its own heap in Ruby 4.1. `GC.stat` reports the current Ractor
by default. Some collections still pause all Ractors.

If live slots keep growing across comparable collections, inspect
long-lived arrays, caches and [closures](./10-blocks-and-closures.md#closures).
A growing allocation count alone is normal.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

← [18. Concurrency](./18-concurrency.md) · [Contents](./README.md#contents) · [20. Ecosystem and tooling](./20-ecosystem-and-tooling.md) →
