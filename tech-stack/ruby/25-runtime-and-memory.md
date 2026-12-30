<a id='top'></a>

## Runtime and memory

**CRuby**, also called MRI, is the Ruby implementation used here.
Other implementations can use different virtual machines and garbage
collectors.

### From source to instructions

```ruby
p RUBY_ENGINE  # => "ruby"
p RUBY_VERSION # => "4.1.0"
```

When CRuby runs a file, it parses expressions, compiles them into
instructions called **bytecode** and executes those instructions on
its virtual machine, **YARV**. CRuby uses Prism <sup>Ruby 3.4</sup>
as its default parser.

| Stage | What happens to `2 + 3`? |
|---|---|
| Parse | Recognize a call to `+` on `2` with the argument `3`. |
| Compile | Generate instructions for the operands and the operation. |
| Execute | Run the instructions and produce `5`. |

`RubyVM::InstructionSequence` exposes CRuby's instructions. Use
`disasm` to get a readable listing.

```ruby
sequence = RubyVM::InstructionSequence.compile('2 + 3')
p sequence.disasm.include?('opt_plus') # => true
```

Here `opt_plus` provides a fast path for ordinary integer addition.
Ruby can still dispatch to a custom `+` method for other objects.
Instruction names can change between CRuby releases.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Interpreters and JIT compilers

The interpreter executes bytecode. A **just-in-time compiler** (JIT)
can translate frequently executed code into native instructions while
the program runs.

| Compiler | Command on a supported build |
|---|---|
| YJIT <sup>Ruby 3.1</sup> | `ruby --yjit app.rb` |
| ZJIT <sup>Ruby 4.0</sup> | `ruby --zjit app.rb` |

Check `ruby --help` for the options available in your build.
Compilation takes time and memory. For a short script, measure from
startup to exit. For a long-running service, also measure performance
after the code has warmed up.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Reachability and garbage collection

A live [reference](./04-identity-and-mutability.md) can keep an object
reachable even after its original variable changes.

```ruby
point = [3, 4]
history = [point]
point = nil

p point         # => nil
p history.first # => [3, 4]
history.clear
```

Clearing `history` removes the remaining reference in this example.
The array can now be collected. Its memory may be reclaimed later.

CRuby's default **garbage collector** (GC) starts from roots such as
active local variables and constants. It marks the objects it can
reach and reclaims space from unreachable ones. Two objects that
refer to each other can still be collected if neither is reachable
from a root.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Reading memory statistics

`GC.stat` reports statistics about CRuby's collector. Its default
collector uses a separate heap for each
[Ractor](./24-concurrency.md#ractors) <sup>Ruby 4.1</sup>.
By default, `GC.stat` reports the current Ractor's heap.

| Counter | Meaning |
|---|---|
| `:total_allocated_objects` | All allocations, including freed objects |
| `:heap_live_slots` | Currently occupied heap slots |
| `:count` | Number of collections |
| `:global_gc_count` <sup>Ruby 4.1</sup> | Global collections |

```ruby
before = GC.stat(:total_allocated_objects)
points = Array.new(100) { |i| [i, i] }
after = GC.stat(:total_allocated_objects)

p after - before >= points.size # => true
```

The difference includes other allocations during the interval.
To count collections across Ractors, use `GC.stat(:count, process: true)`
<sup>Ruby 4.1</sup>. Some collections pause all Ractors.

A rising allocation count is normal. If live slots keep growing after
comparable collections, inspect long-lived arrays, caches and
[closures](./15-blocks-and-closures.md#closures). A slot count measures
objects, so use a separate measurement for bytes.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [24. Concurrency](./24-concurrency.md) ·
[Contents](./README.md#contents) ·
[26. Gems and Bundler](./26-gems-and-bundler.md) →
