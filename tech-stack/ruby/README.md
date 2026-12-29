# Ruby quick reference

Start with [a small receipt](./1-program-structure.md) or jump
straight to a topic. The examples use
[Ruby 4.1.0](https://www.ruby-lang.org/en/news/2026/12/25/ruby-4-1-0-released/).
A superscript such as <sup>Ruby 3.2</sup> marks a release that
introduced or changed a feature. **CRuby** identifies details
specific to the standard Ruby interpreter.

## Contents

| Chapter | Quick lookup |
|---|---|
| 1. [Program structure](./1-program-structure.md) | [Run a file](./1-program-structure.md#running-a-file) · [Syntax](./1-program-structure.md#reading-ruby-code) · [`require` and `load`](./1-program-structure.md#loading-other-files) |
| 2. [Objects and data types](./2-objects-and-data-types.md) | [Literals](./2-objects-and-data-types.md#values-and-literals) · [Duck typing](./2-objects-and-data-types.md#dynamic-typing) · [`nil` and truthiness](./2-objects-and-data-types.md#booleans-nil-and-truthiness) |
| 3. [Variables and scope](./3-variables-and-scope.md) | [Names](./3-variables-and-scope.md#names-and-assignment) · [Unpacking](./3-variables-and-scope.md#multiple-assignment) · [Local scope](./3-variables-and-scope.md#blocks-and-methods) · [Constants](./3-variables-and-scope.md#constants-and-instance-variables) |
| 4. [Operators and expressions](./4-operators-and-expressions.md) | [Operators](./4-operators-and-expressions.md#common-operators) · [`&.` and defaults](./4-operators-and-expressions.md#short-circuiting-and-defaults) · [Precedence](./4-operators-and-expressions.md#assignment-and-precedence) · [Conversions](./4-operators-and-expressions.md#type-conversions) |
| 5. [Control flow](./5-control-flow.md) | [`if` and `unless`](./5-control-flow.md#if-elsif-and-unless) · [`case`](./5-control-flow.md#case-and-when) · [Pattern matching](./5-control-flow.md#pattern-matching) · [Loops](./5-control-flow.md#loops-and-early-exits) |
| 6. [Numbers and arithmetic](./6-numbers-and-arithmetic.md) | [Numeric types](./6-numbers-and-arithmetic.md#numeric-types-and-literals) · [Division](./6-numbers-and-arithmetic.md#division-and-remainders) · [Rounding](./6-numbers-and-arithmetic.md#rounding-and-useful-methods) · [Precision](./6-numbers-and-arithmetic.md#floating-point-precision) · [Limits](./6-numbers-and-arithmetic.md#limits-and-special-values) |
| 7. [Strings, symbols and regular expressions](./7-strings-symbols-and-regexp.md) | [Strings](./7-strings-symbols-and-regexp.md#strings) · [Encoding](./7-strings-symbols-and-regexp.md#encoding-and-length) · [Symbols](./7-strings-symbols-and-regexp.md#symbols) · [Regex](./7-strings-symbols-and-regexp.md#regular-expressions) |
| 8. [Collections](./8-collections.md) | [Ranges](./8-collections.md#ranges) · [Arrays](./8-collections.md#arrays) · [Hashes](./8-collections.md#hashes) · [Sets](./8-collections.md#sets) |
| 9. [Methods and arguments](./9-methods-and-arguments.md) | [Methods](./9-methods-and-arguments.md#defining-and-calling-a-method) · [Keywords](./9-methods-and-arguments.md#positional-and-keyword-arguments) · [`*` and `**`](./9-methods-and-arguments.md#collecting-and-expanding-arguments) · [Forwarding](./9-methods-and-arguments.md#forwarding-arguments) |
| 10. [Blocks and closures](./10-blocks-and-closures.md) | [Blocks](./10-blocks-and-closures.md#writing-a-block) · [`yield`](./10-blocks-and-closures.md#calling-a-block-with-yield) · [Procs and lambdas](./10-blocks-and-closures.md#procs-and-lambdas) · [Closures](./10-blocks-and-closures.md#closures) |
| 11. [Enumeration](./11-enumeration.md) | [Iterators](./11-enumeration.md#choosing-an-iterator) · [`Enumerable`](./11-enumeration.md#adding-enumeration-to-a-class) · [`Enumerator`](./11-enumeration.md#enumerators) · [Lazy evaluation](./11-enumeration.md#lazy-evaluation) |
| 12. [Classes and objects](./12-classes-and-objects.md) | [Instances](./12-classes-and-objects.md#creating-an-instance) · [Visibility](./12-classes-and-objects.md#attributes-and-access-control) · [Inheritance](./12-classes-and-objects.md#inheritance-and-polymorphism) · [`Struct` and `Data`](./12-classes-and-objects.md#records-with-struct-and-data) |
| 13. [Modules and method lookup](./13-modules-and-method-lookup.md) | [Mixins](./13-modules-and-method-lookup.md#namespaces-and-mixins) · [`include` and `prepend`](./13-modules-and-method-lookup.md#include-prepend-and-extend) · [Singleton methods](./13-modules-and-method-lookup.md#singleton-methods-and-class-methods) |
| 14. [Identity and mutability](./14-identity-and-mutability.md) | [Equality](./14-identity-and-mutability.md#identity-and-equality) · [Mutation](./14-identity-and-mutability.md#changing-an-object-or-replacing-it) · [`dup`, `clone` and `freeze`](./14-identity-and-mutability.md#copying-and-freezing) |
| 15. [Error handling](./15-error-handling.md) | [`raise` and `rescue`](./15-error-handling.md#raising-and-rescuing) · [`ensure` and `retry`](./15-error-handling.md#success-cleanup-and-retries) · [Custom errors](./15-error-handling.md#custom-errors-and-their-causes) · [`catch` and `throw`](./15-error-handling.md#leaving-nested-loops) |
| 16. [Input and output](./16-input-and-output.md) | [`ARGV` and `ENV`](./16-input-and-output.md#arguments-and-environment-variables) · [Streams](./16-input-and-output.md#reading-a-line) · [Formatting](./16-input-and-output.md#printing-and-formatting) · [Files](./16-input-and-output.md#files-and-directories) |
| 17. [Reflection and metaprogramming](./17-metaprogramming.md) | [Inspection](./17-metaprogramming.md#inspecting-an-object) · [`define_method`](./17-metaprogramming.md#defining-methods-from-a-list) · [`public_send`](./17-metaprogramming.md#calling-a-method-by-name) · [Refinements](./17-metaprogramming.md#refinements) |
| 18. [Concurrency](./18-concurrency.md) | [Threads](./18-concurrency.md#threads-and-queues) · [Mutexes](./18-concurrency.md#shared-state) · [Fibers](./18-concurrency.md#fibers) · [Ractors](./18-concurrency.md#ractors) |
| 19. [Runtime and memory](./19-runtime-and-memory.md) | [Bytecode](./19-runtime-and-memory.md#from-source-to-instructions) · [JIT](./19-runtime-and-memory.md#interpreters-and-jit-compilers) · [Garbage collection](./19-runtime-and-memory.md#which-objects-stay-alive) · [`GC.stat`](./19-runtime-and-memory.md#reading-memory-statistics) |
| 20. [Ecosystem and tooling](./20-ecosystem-and-tooling.md) | [Gems](./20-ecosystem-and-tooling.md#core-standard-library-and-gems) · [Bundler](./20-ecosystem-and-tooling.md#setting-up-a-project) · [CSV and JSON](./20-ecosystem-and-tooling.md#from-csv-to-json) · [Tests](./20-ecosystem-and-tooling.md#tests-and-debugging) · [RuboCop and RBS](./20-ecosystem-and-tooling.md#style-and-type-checks) |

## Trying the examples

1. Check your version with `ruby -v`. Use `irb` to try a single
   expression such as `7.divmod(2)`.
2. Start a fresh `example.rb` for each chapter and copy the Ruby
   blocks in order. When a chapter names a file, use that name.
   Chapters 12, 13 and 17 load classes and modules from neighboring
   files. Keep each chapter in its own directory.
3. Run `ruby example.rb` or the command shown in the chapter.
   Compare the output with the `# =>` comments. Open **Under the hood**
   to see how Ruby gets that result.
4. In [chapter 20](./20-ecosystem-and-tooling.md), use the filenames
   shown there to build a small project with tests.

The examples follow the [Ruby Style Guide](https://rubystyle.guide/).
We checked the snippets with RuboCop 1.93.0 using
[these settings](./20-ecosystem-and-tooling.md#style-and-type-checks).
Each top-level class or module gets its own file.

## Further reading

- [Ruby documentation by version](https://docs.ruby-lang.org/en/) covers syntax, classes and the standard library.
- [Ruby 4.1 release notes](https://docs.ruby-lang.org/en/4.1/NEWS_md.html) describe additions and changes in behavior.
- [RubyGems basics](https://guides.rubygems.org/rubygems-basics/) explains how to find and install gems.
- [Getting started with Bundler](https://guides.rubygems.org/getting_started/) walks through dependency management.
- [RuboCop configuration](https://docs.rubocop.org/rubocop/latest/configuration.html) describes how to choose and configure checks.
