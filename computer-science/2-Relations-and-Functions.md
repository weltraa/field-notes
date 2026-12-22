## Relations and Functions

### Cartesian Product

Given two sets, $A = \lbrace 1,2,3 \rbrace$ and $B = \lbrace a,b \rbrace$, then
the *Cartesian product* is the **set of all possible pairings** between the
element of the two sets.

$$
A \times B =
\left\lbrace
\begin{aligned}
  &(1,a), (1,b), \cr
  &(2,a), (2,b), \cr
  &(3,a), (3,b)
\end{aligned}
\right\rbrace
$$

### $n$-ary Relations

The ordered pair $(1,a)$ above is an example of a *tuple*, that is, a
**finite, ordered list** of elements called *components*.

What if we add another $1$ to the pair? Depending on whether we place it
before or after $a$, we get two different ordered triples.

$$
(1,1,a) \ne (1,a,1)
$$

Although each triple contains only two distinct elements, it has **three
components** since $1$ appears twice.

An *$n$-ary relation* is a set of ordered tuples, each consisting of
**$n$ components**. The number of components in each tuple is called
the *arity* or *degree* of the relation.

For instance, a relation consisting of ordered pairs has an arity of
$2$, while one consisting of ordered triples has an arity of $3$.

#### Binary relation

A *binary relation* $R$ from $A$ to $B$ is 
**any subset of the Cartesian product** $A \times B$ (that is, 
$R \subseteq A \times B$). We can use **any rule** that determines which
elements of $A$ are paired with which elements of $B$.

If $(x,y) \in R$, we write $x \mathrel{R} y$ and say that $x$ *is related to*
$y$ by $R$.

What if we take **both elements of each pair from the same set** $A$?
We then have a *binary relation on* $A$, that is, $R \subseteq A \times A$.

$$
R = \lbrace (1,2), (1,3), (2,3) \rbrace
$$

The rule can even depend on just the first element of each pair. For the
sets $A$ and $B$ above, suppose $x \mathrel{R} y$ if and only if $x > 3$.
Since the largest element of $A$ is $3$, **none of the six pairs** satisfy
the rule, so $R = \emptyset$. We still have a binary relation, called the
*empty relation*.

What if we change the rule to $x > 0$? This time, **all six pairs** satisfy
the rule. Every element of $A$ is paired with every element of $B$, so
$R = A \times B$. This is called the *universal relation*, also known as
the *total relation*.

> [!IMPORTANT]
> Recall from [Set Theory](1-Set-Theory.md#properties) that the empty
> set is a subset of every set and every set is a subset of itself. This is
> why both $\emptyset$ and $A \times B$ are binary relations from $A$ to $B$.

### Functions

In the examples above, the empty relation pairs $1$ with neither $a$ nor $b$,
while the universal relation pairs it with both. What if we pair $1$ with
just one of them and do the same for $2$ and $3$?

A *function* from $A$ to $B$ is a binary relation that pairs **each element
of $A$ with exactly one element of $B$**.
