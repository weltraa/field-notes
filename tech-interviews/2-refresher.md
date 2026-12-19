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

### Growth of functions

In order to analyze an algorithm's efficiency, we can represent its running time
as a mathematical function $T(n)$, where $n$ is the input size and $T(n)$ the
time required to process it.

Our interest is to determine
**how execution time grows as a function of the input size**.

Although we can sometimes determine the exact running time of an algorithm, 
the extra precision is not usually worth the effort of computing it, since 
lower-order terms become relatively insignificant and constant factors do not 
affect the order of growth.

By studying the behavior of this function as the input size grows indefinitely, 
we are studying the *asymptotic efficiency* of the algorithm. The term 
**asymptotic** reflects our interest in how the function grows rather than in 
its exact value for any particular input size. 
This allows us to compare different solutions independently of hardware-specific 
characteristics and other implementation details, assuming a common model of 
computation.

### Asymptotic notation

The analysis introduces a notation that focuses on how that time increases with 
the input size.
