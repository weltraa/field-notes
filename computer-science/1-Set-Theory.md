## Sets

A *set* is a **well-defined collection** of entities where its elements, which
are called *members*, are **unique** and have **no ordering**. The elements of a
set may themselves be sets.

$$
A = \lbrace 1,2,5 \rbrace
  = \lbrace 5,1,2 \rbrace
  = \lbrace 1,1,2,5,5 \rbrace
$$

A set can be defined by *extension* by listing its members, or by 
*comprehension* by specifying a property that all its members, and only its 
members, have in common.

$$
\begin{aligned}
 E&=\lbrace 0, 2, 4, 6, 8, 10, 12, 14, 16, 18 \rbrace \cr
 &=\lbrace x\in W\mid x<20\land x\bmod 2=0 \rbrace
\end{aligned}
$$

The second form is known as *set builder notation*.

### Cardinality

The number of members of a set is known as *cardinality*, and is denoted by 
**$|A|$**. Sets may be of infinite cardinality. A set with no elements, that is,
a set whose **cardinality is zero**, is called an *empty set* and is denoted by 
$\emptyset$ or $\lbrace\rbrace$.

> [!IMPORTANT]
> $\emptyset \ne \lbrace \emptyset \rbrace$. The former is the empty set
> and has cardinality $0$; the latter is a set whose only element is the empty
> set and therefore has cardinality $1$.

### Subsets, Supersets and Power Sets

A set $B$ is a *subset* of $A$ if **every element of $B$ is also an element of 
$A$**. In that case, $A$ is a *superset* of $B$.

$$
B \subseteq A \iff A \supseteq B
$$

<!-- TODO: Add image that illustrates this. -->

A set $B$ is a *proper subset* of $A$ if **every element of $B$ is also an** 
**element of $A$, and $A$ contains at least one element that does not belong** 
**to $B$**. In that case, $A$ is a *proper superset* of $B$.

$$
B \subsetneq A \iff A \supsetneq B
$$

<!-- TODO: Add image that illustrates this. -->

#### Properties

> [!IMPORTANT]
> Every set is a subset of itself. The empty set is a subset of every set,
> since it has no member that could be missing from any of them. 
> In particular, $\emptyset\subseteq\emptyset$.

#### Power sets

The *power set* of $A$, written as $\mathcal P(A)$, is the set of 
**all the subsets** of $A$, including $\emptyset$ and $A$ itself.

$$
X\in\mathcal P(A)\iff X\subseteq A
$$

The *cardinality* of $\mathcal P(A)$ is the **number of subsets** of $A$.

<!-- TODO: Missing explanation of why '2' specifically? -->

$$
\begin{aligned}
A &= \lbrace 1, 2, 3 \rbrace \cr
|\mathcal P(A)| &= 2^{|A|} = 2^3 = 8
\end{aligned}
$$

>[!IMPORTANT]
> Every subset of $A$ except $A$ itself is a *proper subset*. 
> That gives us **$2^{|A|}-1$ proper subsets** for a finite set $A$, or $7$ 
> in this case.
