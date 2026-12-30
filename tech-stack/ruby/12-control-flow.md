<a id='top'></a>

## Control flow

### `if`, `elsif` and `unless`

Only `false` and `nil` are falsy. An `if` expression runs the first
branch whose condition is truthy and returns its last value. If no
branch runs and there is no `else`, the result is `nil`.

```ruby
n = -3
sign = if n.negative?
         :negative
       elsif n.zero?
         :zero
       else
         :positive
       end

p sign # => :negative
```

`unless` runs its body when the condition is falsy. For a short action,
put the condition at the end, as in `puts 'Ready' unless busy`.
A **guard clause** such as `return 0 if nums.empty?` lets a method
handle a special case early.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### `case` and `when`

`case` evaluates its input once and tests each choice with
`choice === value`. The choice determines how to match the input.

| Choice | What matches? |
|---|---|
| `when :left, :right` | Either symbol. |
| `when 1..4` | A value covered by the range. |
| `when /temp/i` | Text containing `temp` in any letter case. |
| `when Integer` | An integer. |

The first matching `when` supplies the result. No `break` is needed.
If nothing matches, the result comes from `else` or defaults to `nil`.
Use [pattern matching](./13-pattern-matching.md) to extract values
while testing their structure.

<p align='right'>(<a href='#top'>back to top</a>)</p>

### Loops and early exits

| Form | Behavior |
|---|---|
| `items.each { \|item\| ... }` | Visit each item. |
| `3.times { \|i\| ... }` | Repeat with indexes `0`, `1` and `2`. |
| `while condition` | Repeat while the condition is truthy. |
| `until condition` | Repeat while the condition is falsy. |
| `loop do ... end` | Repeat until the body transfers control. |

A [block](./15-blocks-and-closures.md) parameter belongs to its block.
The loop variable in `for item in items` belongs to the surrounding scope.

```ruby
nums = [-2, 0, 5, 8]
first_positive = loop do
  n = nums.shift
  break if n.nil?
  next unless n.positive?

  break n
end

p first_positive # => 5
p nums           # => [8]
```

- `next` skips the rest of this iteration.
- `break value` ends the loop with `value`. A bare `break` gives `nil`.
- `redo` restarts the current iteration without advancing or retesting.
- Inside a method, `return value` leaves the method as well as the loop.

<p align='right'>(<a href='#top'>back to top</a>)</p>

---

← [11. Hashes and sets](./11-hashes-and-sets.md) ·
[Contents](./README.md#contents) ·
[13. Pattern matching](./13-pattern-matching.md) →
