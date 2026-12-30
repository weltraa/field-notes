<a id='top'></a>

<br />
<div align='center'>
  <img src='../../assets/logos/Ruby.svg' alt='Ruby' width='100'>

  <h1>Ruby 4.1.0</h1>
</div>

> “Ruby — a dynamic, interpreted scripting language made famous for
> taking simplicity and code readability to the extreme.”
>
> — Jeff Delaney, [*Ruby in 100 Seconds*][video]

[video]: https://youtu.be/UYm0kfnRTJk

<details>
  <summary>Table of Contents</summary>
  <a id='contents'></a>
  <ol>
    <li>
      <a href='./01-program-structure.md'>Program structure</a>
    </li>
    <li>
      <a href='./02-objects-and-data-types.md'>Objects and data types</a>
    </li>
    <li>
      <a href='./03-variables-and-scope.md'>Variables and scope</a>
    </li>
    <li>
      <a href='./04-identity-and-mutability.md'>Identity and mutability</a>
    </li>
    <li>
      <a href='./05-expressions-and-operators.md'>Expressions and operators</a>
    </li>
    <li>
      <a href='./06-numbers-and-arithmetic.md'>Numbers and arithmetic</a>
    </li>
    <li>
      <a href='./07-strings-and-encoding.md'>Strings and encoding</a>
    </li>
    <li>
      <a href='./08-symbols.md'>Symbols</a>
    </li>
    <li>
      <a href='./09-regular-expressions.md'>Regular expressions</a>
    </li>
    <li>
      <a href='./10-arrays-and-ranges.md'>Arrays and ranges</a>
    </li>
    <li>
      <a href='./11-hashes-and-sets.md'>Hashes and sets</a>
    </li>
    <li>
      <a href='./12-control-flow.md'>Control flow</a>
    </li>
    <li>
      <a href='./13-pattern-matching.md'>Pattern matching</a>
    </li>
    <li>
      <a href='./14-methods-and-arguments.md'>Methods and arguments</a>
    </li>
    <li>
      <a href='./15-blocks-and-closures.md'>Blocks and closures</a>
    </li>
    <li>
      <a href='./16-procs-and-lambdas.md'>Procs and lambdas</a>
    </li>
    <li>
      <a href='./17-enumerable-and-enumerator.md'>Enumerable and Enumerator</a>
    </li>
    <li>
      <a href='./18-classes-and-objects.md'>Classes and objects</a>
    </li>
    <li>
      <a href='./19-modules-and-mixins.md'>Modules and mixins</a>
    </li>
    <li>
      <a href='./20-method-lookup.md'>Method lookup</a>
    </li>
    <li>
      <a href='./21-error-handling.md'>Error handling</a>
    </li>
    <li>
      <a href='./22-input-and-output.md'>Input and output</a>
    </li>
    <li>
      <a href='./23-reflection-and-metaprogramming.md'>
        Reflection and metaprogramming
      </a>
    </li>
    <li>
      <a href='./24-concurrency.md'>Concurrency</a>
    </li>
    <li>
      <a href='./25-runtime-and-memory.md'>Runtime and memory</a>
    </li>
    <li>
      <a href='./26-gems-and-bundler.md'>Gems and Bundler</a>
    </li>
    <li>
      <a href='./27-testing-and-tooling.md'>Testing and tooling</a>
    </li>
  </ol>
  <p align='right'>(<a href='#top'>back to top</a>)</p>
</details>

## Running the examples

The examples use [Ruby 4.1.0][release]. Check your version with `ruby -v`.
Superscripts mark the release that introduced or changed a feature.
**CRuby** identifies details specific to the standard interpreter.

Run each example in a fresh file with `ruby example.rb`. Start the file
with `# frozen_string_literal: true` to match the examples. The comments
marked `# =>` show the expected output. Use `irb` for single expressions.

The last two chapters share a [small project](./26-gems-and-bundler.md).
They cover dependencies, tests and the [RuboCop configuration][style].

[release]: https://www.ruby-lang.org/en/news/2026/12/25/ruby-4-1-0-released/
[style]: ./27-testing-and-tooling.md#rubocop

<p align='right'>(<a href='#top'>back to top</a>)</p>

## Further reading

- [Ruby 4.1 reference](https://docs.ruby-lang.org/en/4.1/)
- [Ruby 4.1 release notes](https://docs.ruby-lang.org/en/4.1/NEWS_md.html)
- [RubyGems basics](https://guides.rubygems.org/rubygems-basics/)
- [Getting started with Bundler](https://guides.rubygems.org/getting_started/)
- [Ruby Style Guide](https://rubystyle.guide/)
- [RuboCop configuration][rubocop]

[rubocop]: https://docs.rubocop.org/rubocop/latest/configuration.html

[Ruby logo](https://www.ruby-lang.org/en/about/logo/) © 2006 Yukihiro Matsumoto,
[CC BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/).

<p align='right'>(<a href='#top'>back to top</a>)</p>
