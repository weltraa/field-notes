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

Although we can sometimes determine the exact running time of an algorithm, 
the extra precision is not usually worth the effort of computing it, since 
lower-order terms become relatively insignificant and constant factors do not 
affect the order of growth.

### Asymptotic notation

The analysis introduces a notation that focuses on how that time increases with 
the input size.
