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

### n-ary Relations

#### Binary relation

A *binary relation* $R$ from $A$ to $B$ is 
**any subset of the Cartesian product** $A \times B$ (that is, 
$R \subseteq A \times B$). It can be described by a **rule** that determines
which elements of $A$ are paired with which elements of $B$.

Suppose $R$ consists of all pairs $(x,y) \in A \times B$ for which $x > 3$.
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

*Functions* are a kind of binary relation.
