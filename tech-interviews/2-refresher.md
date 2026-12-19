## Functions

A *function* (or *mapping*), $f$, between two sets, $S$ (the *domain*) and $T$
(the *codomain*), written as $f:S\to T$, is a set of pairs, $(s, t)$, $s\in S$,
$t\in T$, such that every element of $S$ pairs with **ONE** and **ONLY ONE**,
element of $T$. The pairing can also be written as $f(s) = t$.

Nothing in the definition of a function from $S$ to $T$ says elements of $T$
need to appear only once or even at all.

### Properties

-  **Onto: (surjective)** functions whose image, $f(S)$, equals the
codomain, $T$.
- **One-to-one: (injective)** functions in which distinct elements of the 
domain, $S$, map to distinct elements of the codomain, $T$, without collapse.
- **Bijective:** functions that have both properties, that is, functions that
pair every element of $S$ with one and only one element of $T$, with none 
missing.

> [!NOTE]
> - **Surjective:** No unused elements in the codomain.
> - **Injective:** No repeated outputs.
> - **Bijective:** Exactly one preimage for every element of the codomain. These 
> **preserve information** because they make possible to 
> **move from the image back to the domain**, **inverse** of a function.

> [!IMPORTANT]
> Functions need not be onto or one-to-one [e.g. $f(x)=x^2$]

### Composition of functions

Given two functions $f:S\to T$ and $g:T\to U$, the composition of $g$ with $f$
is the function $g\circ f:S\to U$ defined by

$(g\circ f)(s)=g(f(s))$ for every $s\in S$.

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

### The RAM model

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

### The cost of executing a statement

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

### Asymptotic notation

The analysis introduces a notation that focuses on how that time increases with 
the input size.
