# Python quick reference

Start with [a small receipt](./1-program-structure.md) or look up
an operation below. The examples use
[Python 3.15.3](https://www.python.org/downloads/release/python-3153/)
and the standard library. **CPython** marks details specific to
the interpreter we use, such as how a list grows or when an object
gives up its storage.

[Contents](#contents) · [Run the examples](#trying-the-examples) · [API design](#api-design) · [Performance](#performance) · [Further reading](#further-reading)

## Contents

### Language fundamentals

| Chapter | Quick lookup |
|---|---|
| 1. [Program structure](./1-program-structure.md) | [First program](./1-program-structure.md#a-first-program) · [Syntax](./1-program-structure.md#reading-python-code) · [Shell and REPL](./1-program-structure.md#running-a-file) |
| 2. [Objects and data types](./2-objects-and-data-types.md) | [Built-in types](./2-objects-and-data-types.md#values-and-literals) · [Dynamic typing](./2-objects-and-data-types.md#dynamic-typing) · [Duck typing](./2-objects-and-data-types.md#duck-typing) |
| 3. [Names, identity and mutability](./3-names-identity-and-mutability.md) | [Aliases](./3-names-identity-and-mutability.md#binding-a-name) · [`is` and `==`](./3-names-identity-and-mutability.md#identity-and-equality) · [`+=`](./3-names-identity-and-mutability.md#mutating-or-replacing-an-object) · [Copies](./3-names-identity-and-mutability.md#shallow-and-deep-copies) |
| 4. [Variables and scope](./4-variables-and-scope.md) | [Unpacking](./4-variables-and-scope.md#assignment-and-unpacking) · [LEGB](./4-variables-and-scope.md#looking-up-a-name) · [`global` and `nonlocal`](./4-variables-and-scope.md#local-names-and-rebinding) |
| 5. [Operators and expressions](./5-operators-and-expressions.md) | [Operators](./5-operators-and-expressions.md#common-operators) · [`and`, `or` and `None`](./5-operators-and-expressions.md#truthiness-and-defaults) · [Precedence](./5-operators-and-expressions.md#precedence-and-evaluation-order) |
| 6. [Control flow and pattern matching](./6-control-flow-and-pattern-matching.md) | [`if` and `else`](./6-control-flow-and-pattern-matching.md#choosing-a-branch) · [`for` and `while`](./6-control-flow-and-pattern-matching.md#loops-and-early-exits) · [`match` and guards](./6-control-flow-and-pattern-matching.md#pattern-matching) |

### Numbers, text and collections

| Chapter | Quick lookup |
|---|---|
| 7. [Numbers and arithmetic](./7-numbers-and-arithmetic.md) | [Numeric types](./7-numbers-and-arithmetic.md#numeric-types-and-literals) · [`/` and `//`](./7-numbers-and-arithmetic.md#division-and-remainders) · [Float precision](./7-numbers-and-arithmetic.md#comparing-measurements) · [`Decimal` and `Fraction`](./7-numbers-and-arithmetic.md#rounding-a-price) |
| 8. [Strings and Unicode](./8-strings-and-unicode.md) | [String methods](./8-strings-and-unicode.md#reading-and-building-strings) · [f-strings](./8-strings-and-unicode.md#formatting-a-value) · [Unicode](./8-strings-and-unicode.md#counting-characters) · [`re`](./8-strings-and-unicode.md#regular-expressions) |
| 9. [Binary data](./9-binary-data.md) | [UTF-8](./9-binary-data.md#encoding-and-decoding) · [`memoryview`](./9-binary-data.md#copies-and-views) · [Byte order and `struct`](./9-binary-data.md#reading-a-binary-field) |
| 10. [Lists, tuples and ranges](./10-lists-tuples-and-ranges.md) | [Indexing](./10-lists-tuples-and-ranges.md#positions-and-slices) · [List operations](./10-lists-tuples-and-ranges.md#editing-a-list) · [Tuples and ranges](./10-lists-tuples-and-ranges.md#tuples-and-ranges) |
| 11. [Dictionaries and sets](./11-dictionaries-and-sets.md) | [Missing keys](./11-dictionaries-and-sets.md#looking-up-a-key) · [Views and merges](./11-dictionaries-and-sets.md#order-and-views) · [Sets](./11-dictionaries-and-sets.md#set-operations) · [`frozendict` and `frozenset`](./11-dictionaries-and-sets.md#hashable-values) |
| 12. [Sorting and specialized collections](./12-sorting-and-specialized-collections.md) | [`sorted` and `sort`](./12-sorting-and-specialized-collections.md#sorting-by-a-field) · [`deque`](./12-sorting-and-specialized-collections.md#queues-and-stacks) · [`Counter` and `defaultdict`](./12-sorting-and-specialized-collections.md#counting-and-grouping) · [`bisect` and `heapq`](./12-sorting-and-specialized-collections.md#ordered-searches-and-priorities) |

### Iteration and functions

| Chapter | Quick lookup |
|---|---|
| 13. [Comprehensions](./13-comprehensions.md) | [Lists, sets and dictionaries](./13-comprehensions.md#selecting-and-transforming) · [Unpacking](./13-comprehensions.md#flattening-one-level) · [Eager and lazy results](./13-comprehensions.md#when-does-the-work-happen) |
| 14. [Iterators and generators](./14-iterators-and-generators.md) | [`iter` and `next`](./14-iterators-and-generators.md#one-pass-or-many) · [`yield`](./14-iterators-and-generators.md#suspending-a-function) · [`yield from`](./14-iterators-and-generators.md#delegating-to-another-iterator) · [`zip` and `enumerate`](./14-iterators-and-generators.md#walking-inputs-together) |
| 15. [Functions and arguments](./15-functions-and-arguments.md) | [Call syntax](./15-functions-and-arguments.md#parameters-and-arguments) · [Argument passing](./15-functions-and-arguments.md#what-can-a-call-change) · [Defaults and sentinels](./15-functions-and-arguments.md#default-values) · [`*args` and `**kwargs`](./15-functions-and-arguments.md#collecting-and-expanding-arguments) |
| 16. [Closures and decorators](./16-closures-and-decorators.md) | [Closures](./16-closures-and-decorators.md#keeping-state) · [Late binding](./16-closures-and-decorators.md#capturing-a-loop-variable) · [Decorators](./16-closures-and-decorators.md#wrapping-a-function) · [Application order](./16-closures-and-decorators.md#stacking-decorators) |
| 17. [Functional programming and itertools](./17-functional-programming-and-itertools.md) | [`map`, `filter` and `reduce`](./17-functional-programming-and-itertools.md#choosing-a-transformation) · [Pure functions](./17-functional-programming-and-itertools.md#combining-results) · [`itertools`](./17-functional-programming-and-itertools.md#building-a-lazy-pipeline) · [`groupby`](./17-functional-programming-and-itertools.md#grouping-neighbors) · [Caching](./17-functional-programming-and-itertools.md#remembering-a-result) |

### Errors, resources and modules

| Chapter | Quick lookup |
|---|---|
| 18. [Exceptions](./18-exceptions.md) | [`try` and `except`](./18-exceptions.md#catching-an-exception) · [`raise` and causes](./18-exceptions.md#raising-and-chaining) · [`ExceptionGroup`](./18-exceptions.md#several-failures-at-once) |
| 19. [Context managers](./19-context-managers.md) | [`with`](./19-context-managers.md#entering-and-leaving-a-block) · [`contextmanager`](./19-context-managers.md#writing-a-context-manager) · [`ExitStack`](./19-context-managers.md#managing-several-resources) |
| 20. [Modules and packages](./20-modules-and-packages.md) | [Imports](./20-modules-and-packages.md#import-forms) · [`python -m`](./20-modules-and-packages.md#running-a-package) · [Lazy imports](./20-modules-and-packages.md#loading-on-demand) |
| 21. [Virtual environments and tools](./21-virtual-environments-and-tools.md) | [`venv`](./21-virtual-environments-and-tools.md#creating-an-environment) · [`pip` and projects](./21-virtual-environments-and-tools.md#installing-a-dependency) · [Ruff and style](./21-virtual-environments-and-tools.md#checking-a-file) |

### Classes and the data model

| Chapter | Quick lookup |
|---|---|
| 22. [Classes and instances](./22-classes-and-instances.md) | [`self` and `__init__`](./22-classes-and-instances.md#creating-an-instance) · [Shared state](./22-classes-and-instances.md#class-and-instance-attributes) · [`classmethod` and `staticmethod`](./22-classes-and-instances.md#choosing-a-method) |
| 23. [Inheritance and composition](./23-inheritance-and-composition.md) | [Composition](./23-inheritance-and-composition.md#giving-an-object-a-collaborator) · [Inheritance](./23-inheritance-and-composition.md#extending-a-class) · [MRO and `super`](./23-inheritance-and-composition.md#method-resolution-order) |
| 24. [Special methods](./24-special-methods.md) | [`repr` and `str`](./24-special-methods.md#representing-a-value) · [`len`, indexing and truth](./24-special-methods.md#supporting-built-in-operations) · [`__eq__` and `__hash__`](./24-special-methods.md#equality-and-hashing) · [Arithmetic methods](./24-special-methods.md#cooperating-with-another-type) |
| 25. [Attribute lookup and descriptors](./25-attribute-lookup-and-descriptors.md) | [Lookup order](./25-attribute-lookup-and-descriptors.md#looking-up-an-instance-attribute) · [Properties](./25-attribute-lookup-and-descriptors.md#keeping-an-attribute-interface) · [`__getattr__`](./25-attribute-lookup-and-descriptors.md#handling-a-missing-attribute) · [Descriptors](./25-attribute-lookup-and-descriptors.md#reusing-a-validation-rule) · [`__slots__`](./25-attribute-lookup-and-descriptors.md#slots-and-instance-storage) |
| 26. [Class creation and metaclasses](./26-class-creation-and-metaclasses.md) | [Class bodies](./26-class-creation-and-metaclasses.md#following-a-class-definition) · [`__init_subclass__`](./26-class-creation-and-metaclasses.md#registering-subclasses) · [Metaclasses](./26-class-creation-and-metaclasses.md#customizing-the-class-itself) |
| 27. [Dataclasses and enums](./27-dataclasses-and-enums.md) | [`@dataclass`](./27-dataclasses-and-enums.md#defining-a-record) · [Frozen records](./27-dataclasses-and-enums.md#updating-a-value) · [`Enum` and `StrEnum`](./27-dataclasses-and-enums.md#naming-a-set-of-choices) |

### Types and interfaces

| Chapter | Quick lookup |
|---|---|
| 28. [Type hints](./28-type-hints.md) | [Unions and `None`](./28-type-hints.md#reading-a-signature) · [`object` and `Any`](./28-type-hints.md#checking-a-boundary) · [`TypedDict`](./28-type-hints.md#describing-dictionary-fields) · [Deferred annotations](./28-type-hints.md#reading-annotations-at-runtime) |
| 29. [Generics](./29-generics.md) | [Type parameters](./29-generics.md#connecting-inputs-and-results) · [Variance](./29-generics.md#a-generic-class) · [`Callable` and `ParamSpec`](./29-generics.md#preserving-a-call-signature) |
| 30. [Abstract base classes and protocols](./30-abstract-base-classes-and-protocols.md) | [`ABC` and `abstractmethod`](./30-abstract-base-classes-and-protocols.md#abstract-base-classes) · [`Protocol`](./30-abstract-base-classes-and-protocols.md#structural-typing) · [`isinstance` and ABCs](./30-abstract-base-classes-and-protocols.md#runtime-checks) |

### The standard library and I/O

| Chapter | Quick lookup |
|---|---|
| 31. [Standard library](./31-standard-library.md) | [Library lookup](./31-standard-library.md#finding-a-module) · [Clocks and dates](./31-standard-library.md#dates-and-elapsed-time) · [`argparse` and logging](./31-standard-library.md#command-line-programs) · [SQLite](./31-standard-library.md#querying-records) |
| 32. [Files and streams](./32-files-and-streams.md) | [`pathlib` and `open`](./32-files-and-streams.md#paths-and-modes) · [Text streams](./32-files-and-streams.md#processing-lines) · [Standard streams](./32-files-and-streams.md#standard-streams) · [Binary streams](./32-files-and-streams.md#reading-in-chunks) |
| 33. [Serialization](./33-serialization.md) | [Formats](./33-serialization.md#choosing-a-format) · [JSON](./33-serialization.md#encoding-a-record) · [Validation](./33-serialization.md#checking-decoded-data) · [CSV and TOML](./33-serialization.md#reading-rows-and-settings) |

### Concurrency and the runtime

| Chapter | Quick lookup |
|---|---|
| 34. [Async and await](./34-async-and-await.md) | [`async def` and `await`](./34-async-and-await.md#calling-a-coroutine) · [`TaskGroup`](./34-async-and-await.md#starting-tasks-together) · [Cancellation](./34-async-and-await.md#timeouts-and-cancellation) · [`async for`](./34-async-and-await.md#consuming-an-async-stream) |
| 35. [Threads and the GIL](./35-threads-and-the-gil.md) | [Threads and queues](./35-threads-and-the-gil.md#starting-and-joining-threads) · [Thread pools](./35-threads-and-the-gil.md#waiting-for-results) · [Locks](./35-threads-and-the-gil.md#sharing-mutable-state) · [GIL and free-threaded builds](./35-threads-and-the-gil.md#the-gil-and-free-threading) |
| 36. [Processes and interpreters](./36-processes-and-interpreters.md) | [Concurrency options](./36-processes-and-interpreters.md#choosing-a-worker) · [Process pools](./36-processes-and-interpreters.md#splitting-a-calculation) · [`multiprocessing`](./36-processes-and-interpreters.md#process-startup-and-shared-data) · [Interpreter pools](./36-processes-and-interpreters.md#several-interpreters-in-one-process) |
| 37. [Runtime and memory](./37-runtime-and-memory.md) | [`dis` and frames](./37-runtime-and-memory.md#from-source-to-bytecode) · [Reference counting](./37-runtime-and-memory.md#following-references) · [`gc` and `weakref`](./37-runtime-and-memory.md#cycles-and-weak-references) · [Object size and allocation](./37-runtime-and-memory.md#counting-bytes) |

### Testing, performance and API design

| Chapter | Quick lookup |
|---|---|
| 38. [Testing and debugging](./38-testing-and-debugging.md) | [`unittest`](./38-testing-and-debugging.md#testing-a-contract) · [Fixtures and mocks](./38-testing-and-debugging.md#isolating-a-dependency) · [`doctest`](./38-testing-and-debugging.md#checking-a-docstring) · [Tracebacks and `pdb`](./38-testing-and-debugging.md#following-a-failure) |
| 39. [Profiling and benchmarking](./39-profiling-and-benchmarking.md) | [Profiling](./39-profiling-and-benchmarking.md#finding-expensive-calls) · [`timeit`](./39-profiling-and-benchmarking.md#comparing-two-searches) · [`tracemalloc`](./39-profiling-and-benchmarking.md#tracking-allocations) · [Measurement checklist](./39-profiling-and-benchmarking.md#checking-a-change) |
| 40. [Pythonic APIs](./40-pythonic-apis.md) | [Inputs and results](./40-pythonic-apis.md#designing-a-signature) · [Mutating or returning a value](./40-pythonic-apis.md#mutation-and-ownership) · [Errors and absence](./40-pythonic-apis.md#reporting-a-failure) · [Compatibility](./40-pythonic-apis.md#evolving-a-public-interface) |

## Trying the examples

1. Run `python --version`. In the commands below, `python` means
   CPython 3.15.3. Use `python3.15` or `py -3.15` if that's how
   the interpreter is installed on your system.
2. Copy one Python block at a time into a fresh `example.py`.
   Run `python example.py` and compare the output with the `# =>`
   comments. Use the filename shown when a section supplies one.
   The [timing example](./39-profiling-and-benchmarking.md#comparing-two-searches) uses `...` for
   measurements that vary from run to run.
3. The [package example](./20-modules-and-packages.md#running-a-package) uses the first
   chapter's `receipt.py`. Run the [environment check](./21-virtual-environments-and-tools.md#creating-an-environment)
   inside the virtual environment. Run [process examples](./36-processes-and-interpreters.md)
   from a file so workers can import the code.
4. Open **Under the hood** to follow a call, a lookup or an
   allocation. For operation costs, `n` usually counts input
   items. A constant-time operation, O(1), can access one slot.
   A logarithmic search, O(log n), can halve the input each step.
   A linear scan, O(n), may need to visit every item.
   [Amortized cost](./10-lists-tuples-and-ranges.md#editing-a-list) spreads occasional expensive
   operations over a sequence of calls.

We ran the Python blocks with the standard and free-threaded
builds of CPython 3.15.3. The [GIL example](./35-threads-and-the-gil.md#the-gil-and-free-threading)
shows the standard build's output and a table for other settings.
We checked style and formatting with Ruff 0.17.8 and a 79-character
line limit. To check one file with the same rules, run these
commands where Ruff is installed.

```sh
ruff check --target-version py315 --line-length 79 --select E,F,W,I,UP example.py
ruff format --check --target-version py315 --line-length 79 example.py
```

## API design

Follow an order from the call the customer writes to the contract
we test. These questions also apply to a file reader or a client
library.

| Question | Where to look |
|---|---|
| Which inputs should I accept? | [Positional and keyword parameters](./15-functions-and-arguments.md#parameters-and-arguments) · [Missing values](./15-functions-and-arguments.md#default-values) · [Small protocols](./30-abstract-base-classes-and-protocols.md#structural-typing) |
| Can I change the caller's data? | [Argument passing](./15-functions-and-arguments.md#what-can-a-call-change) · [Shallow copies](./3-names-identity-and-mutability.md#shallow-and-deep-copies) · [Frozen records](./27-dataclasses-and-enums.md#updating-a-value) |
| How can I add a new rule? | [Composition](./23-inheritance-and-composition.md#giving-an-object-a-collaborator) · [Call signatures](./29-generics.md#preserving-a-call-signature) · [Subclass hooks](./26-class-creation-and-metaclasses.md#registering-subclasses) |
| What will the caller see on failure? | [Causes](./18-exceptions.md#raising-and-chaining) · [Cleanup](./19-context-managers.md#entering-and-leaving-a-block) · [Cancellation](./34-async-and-await.md#timeouts-and-cancellation) |
| Can I change the implementation later? | [Properties](./25-attribute-lookup-and-descriptors.md#keeping-an-attribute-interface) · [Public names](./40-pythonic-apis.md#evolving-a-public-interface) · [Contract tests](./38-testing-and-debugging.md#testing-a-contract) |

Finish with [one complete quote](./40-pythonic-apis.md#designing-a-signature).
Try a free item, an unknown item and an empty order with a fee.
Which of these cases should give us a value and which should fail?

## Performance

| Question | Where to look |
|---|---|
| Where does the program spend time? | [Tracing and sampling](./39-profiling-and-benchmarking.md#finding-expensive-calls) · [Reading bytecode](./37-runtime-and-memory.md#from-source-to-bytecode) |
| Is the collection doing too much work? | [List edits](./10-lists-tuples-and-ranges.md#editing-a-list) · [Hash tables](./11-dictionaries-and-sets.md#order-and-views) · [Queues](./12-sorting-and-specialized-collections.md#queues-and-stacks) · [Priority and search](./12-sorting-and-specialized-collections.md#ordered-searches-and-priorities) |
| Can I avoid a copy or a temporary list? | [String assembly](./8-strings-and-unicode.md#counting-characters) · [Buffer views](./9-binary-data.md#copies-and-views) · [Generators](./14-iterators-and-generators.md#suspending-a-function) · [Chunked reads](./32-files-and-streams.md#reading-in-chunks) |
| Why does memory keep growing? | [Closures](./16-closures-and-decorators.md#capturing-a-loop-variable) · [Cache lifetime](./17-functional-programming-and-itertools.md#remembering-a-result) · [Cycles](./37-runtime-and-memory.md#cycles-and-weak-references) · [Allocation snapshots](./39-profiling-and-benchmarking.md#tracking-allocations) |
| Will another worker help? | [Scheduling](./34-async-and-await.md#starting-tasks-together) · [Locks](./35-threads-and-the-gil.md#sharing-mutable-state) · [GIL state](./35-threads-and-the-gil.md#the-gil-and-free-threading) · [Transferring data](./36-processes-and-interpreters.md#splitting-a-calculation) |
| Did the change help the caller? | [Timing a search](./39-profiling-and-benchmarking.md#comparing-two-searches) · [Measurement checklist](./39-profiling-and-benchmarking.md#checking-a-change) |

## Further reading

- [Python tutorial](https://docs.python.org/3.15/tutorial/) introduces the language with interactive examples.
- [Python Language Reference](https://docs.python.org/3.15/reference/) defines syntax, the [data model](https://docs.python.org/3.15/reference/datamodel.html) and the [execution model](https://docs.python.org/3.15/reference/executionmodel.html).
- [Standard library](https://docs.python.org/3.15/library/) documents built-in types, exceptions and modules. [What's new in Python 3.15](https://docs.python.org/3.15/whatsnew/3.15.html) explains the release's changes.
- [PEP 8](https://peps.python.org/pep-0008/), [PEP 20](https://peps.python.org/pep-0020/) and [PEP 257](https://peps.python.org/pep-0257/) cover style, design principles and docstrings.
- [Typing specification](https://typing.python.org/en/latest/spec/) describes the rules a static checker applies to Python code.
- [Python Packaging User Guide](https://packaging.python.org/en/latest/) covers environments, project metadata and distribution.
- The [CPython 3.15.3 release](https://github.com/python/cpython/releases/tag/v3.15.3) includes the source for [lists](https://github.com/python/cpython/blob/v3.15.3/Objects/listobject.c), [tuples](https://github.com/python/cpython/blob/v3.15.3/Objects/tupleobject.c), [dictionaries](https://github.com/python/cpython/blob/v3.15.3/Objects/dictobject.c) and [sets](https://github.com/python/cpython/blob/v3.15.3/Objects/setobject.c).
- [Free threading](https://docs.python.org/3.15/howto/free-threading-python.html) and the [profiling tools](https://docs.python.org/3.15/library/profiling.html) explain how to compare builds and investigate costs.
