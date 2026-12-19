## Algorithm analysis

An *algorithm* is a finite sequence of instructions for solving a problem.

For example, suppose we want to add up the numbers in an array.

```python
def sum_array(array):
  total = 0

  for element in array:
    total = total + element

  return total
```

Now, consider three different inputs:

- $A = [4, 8]$
- $B = [1, 3, 5, 7, 9]$
- $C = [1, 2, 3, ..., 1000000]$

Although the algorithm remains unchanged, it performs two additions for $A$,
five for $B$, and one million for $C$. These counts suggest a **relationship
between** the **size of an input** and the **time** the algorithm takes 
**to process it**.

We can model the algorithm's running time as a function $T(n)$ of the input
size $n$. In this example, $n$ is the number of elements in the array.

To study the algorithm's *asymptotic efficiency*, we examine how $T(n)$
grows as $n$ approaches infinity. The term
**asymptotic** reflects our interest in how the function grows rather than in 
its exact value for any particular input size. 
This allows us to compare different solutions independently of hardware-specific 
characteristics and other implementation details, assuming a common model of 
computation.

We rarely need the exact running time to determine its order of growth.
Constant factors do not affect that order, and lower-order terms become
less significant as $n$ grows. We still need to decide **what counts as a
unit of work**.

### Foundations of cost analysis

#### The RAM model

The *random-access machine* (RAM) gives us a common model of computation
for comparing algorithms. It abstracts away hardware details such as
processor speed and the effects of caching and virtual memory.

We make five assumptions about this abstract machine.

1. It has a single processor.
2. It executes instructions one at a time, in sequence.
3. It can access any memory location directly by its address.
4. Each elementary operation takes **constant time**.
5. Memory is divided into *words*. Each word holds a limited number of bits,
   enough to store an index into the input.

What does **constant time** mean? The cost of **one execution** is independent
of the input size. Suppose `A` is an array of $n$ numbers, each stored in
one word. Random access lets us read `A[i]` without visiting the preceding
elements. Doubling $n$ leaves the cost of that single access unchanged.

Assignments, comparisons, additions, and subtractions also take constant
time when the operands and results fit in a word. An increment such as
`i = i + 1` combines two operations, addition and assignment. It still takes
constant time because the number of operations is fixed.

#### The cost of executing a statement

If the statement on line $i$ takes constant time, we use $c_i$ to denote
the cost of executing it **once**. Why give each line its own constant?

Consider two statements. Let `A` be an array of word-sized values with valid
indices `j` and `j + 1`.

| Line | Statement | Work performed | Cost per execution |
|---:|---|---|---:|
| 1 | `x = 5` | Store a value in `x` | $c_1$ |
| 2 | `A[j + 1] = A[j]` | Read, compute the next index, and write | $c_2$ |

The second statement may require more work than the first. Both costs
remain constant as the array grows, even if $c_1 \ne c_2$. We can leave
their values symbolic when determining the order of growth.

Now consider a single line of Python that copies a list `A` of length $n$.

```python
B = A.copy()
```

One execution of this statement copies $n$ references into a new list.
Doubling $n$ doubles the number of references copied. Similarly, `sum(A)`
and `max(A)` scan the list, and the work performed by `A.sort()` depends
on the input.

Even `x = a + b` requires a closer look when `a` and `b` are arbitrarily
large integers. If the number of words needed to represent them grows,
so can the work required for a single addition.

> [!IMPORTANT]
> Before assigning a constant cost \(c_i\) to a statement, ask yourself, 
> “Can a bigger input make this line do more work each time it runs?”

#### The fundamental principle of cost analysis

We've introduced two key quantities.

- $n$ is the input size.
- $c_i$ is the fixed cost of executing the statement on line $i$ once.

We still need a third quantity.

**How many times is each statement executed?**

We call this number the statement's *execution frequency*, $f_i$.
Our analysis rests on a simple principle. We multiply the cost of a single
execution by the number of times the statement runs.

$$
\boxed{\text{Contribution of line } i = c_i \cdot f_i}
$$

An algorithm's running time is the sum of the contributions of all the
statements it executes.

### Analyzing an algorithm by hand

```text
SUM(A, n)

1   sum = 0
2   i = 1
3   while i ≤ n
4     sum = sum + A[i]
5     i = i + 1  
6   return sum
```
#### 1. Build cost table

| LOC | Instruction | Cost | Frequency | Contribution |
|---:|---|---:|---:|---:|
| 1 | `suma = 0` | $c_1$ | $1$ | $c_1$ |
| 2 | `i = 1` | $c_2$ | $1$ | $c_2$ |
| 3 | `while i ≤ n` | $c_3$ | $n+1$ | $c_3(n+1)$ |
| 4 | `suma = suma + A[i]` | $c_4$ | $n$ | $c_4n$ |
| 5 | `i = i + 1` | $c_5$ | $n$ | $c_5n$ |
| 6 | `return suma` | $c_6$ | $1$ | $c_6$ |

Adding the contributions in the last column gives us the cost function $T(n)$:

$$
T(n)=c_1+c_2+c_3(n+1)+c_4n+c_5n+c_6
$$

#### 2. Separate fixed and per-element costs

Let’s group the contributions that recur for each array element and
separate them from those that occur only once. The term $c_3(n+1)$
includes both, so we’ll first expand it using the distributive property.

<!-- TODO: Link "distributive property" to its section in 1-prelim-math.md. -->

$$
\begin{aligned}
T(n) &= c_1 + c_2 + c_3(n + 1) + c_4n + c_5n + c_6\\
     &= c_1 + c_2 + c_3n + c_3 + c_4n + c_5n + c_6\\
     &= \underbrace{(c_3+c_4+c_5)}_{a\,=\,\text{cost per element}}\,n
      + \underbrace{(c_1+c_2+c_3+c_6)}_{b\,=\,\text{fixed cost}}
\end{aligned}
$$

$$
\boxed{T(n)=an+b}
$$

> Why does $c_3$ appear in both $a$ and $b$?
>
> Of the $n+1$ checks on line 3, the first $n$ succeed. Each successful
> check ($c_3$) lets `SUM` process one element of `A` by adding `A[i]` to
> `sum` ($c_4$) and incrementing `i` ($c_5$). These three steps cost
> $a=c_3+c_4+c_5$ per element, or $an$ for all $n$ elements.
>
> The final check fails and ends the loop. The two initializations on
> lines 1 and 2, this final check, and the return on line 6 each happen
> once, even when the array is empty. Together they account for the
> fixed cost $b=c_1+c_2+c_3+c_6$.

<!-- TODO: In "Asymptotic notation", explain why T(n) = an + b grows
     linearly when a > 0 and stays constant when a = 0. -->

#### Summary

### Asymptotic notation

The analysis introduces a notation that focuses on how that time increases with 
the input size.
