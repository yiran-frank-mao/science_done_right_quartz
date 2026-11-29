---
created: 2024-03-31
updated: 2024-09-17
---
## Partial Order

> [!definition] Partial Order
> A *partial order* is a [[Relations and Functions#^759a11|homogeneous binary relation]] that is [[Relations and Functions#^1bdc5e|reflexive]], [[Relations and Functions#^cb363c|antisymmetric]], and [[Relations and Functions#^1f742d|transitive]]. That is 
> - $a\leq a$.
> - $a\leq b, b\leq a \implies a=b$.
> - $a\leq b, b\leq c \implies a\leq c$.
> 
> A *poset* is a set $A$ equipped with a partial order. ^concept-aae629aa5d29

> [!definition] Total Order
> A *total order* or *linear order* is a partial order that is also [[Relations and Functions#^f0a2cd|connected]]. ^a8688d

<u><b>e.g.</b></u> The [[Number Systems#^5fea5c|real numbers]] $\R$ with their usual ordering $x ≤ y$ form a partially ordered set that is also linearly ordered: either $x ≤ y$ or $y ≤ x$ for any $x, y$.

>[!definition] Monotone Functions
> A function $m\colon A\to B$ between posets $(A,\leq_{A})$ and $(B,\leq_{B})$ is *monotone* if $$a\leq_Ab\implies m(a)\leq_{B}m(b).$$
> This is the morphism between posets. An isomorphism between posets is a bijective monotone function such that its inverse is also monotonic. 
> If there exists a monotonic isomorphism between two two posets, we say that they are *order isomorphic* or have the same *order type*. More formally, an *order type*, is an equivalence class of posets up to order isomorphism. ^893616

> [!definition] Well Order & Ordinal
> A total order is called a *well order* if every nonemty subset has a least element in this ordering. 
> An *ordinal* is an order type of a well-ordered set.
> 

<u><b>e.g.</b></u>  
- $(\Z,\leq)$ and $(2\Z,\leq)$ are order isomorphic via the map $n\mapsto 2n$;
- The order type of $(\Z,\leq)$ and $(\Q,\leq)$ are usually denoted as $\pi$ and $\eta$ respectively, and $\pi\neq \eta$, though both sets are countably infinite;
- The order type of $\newcommand{\N}{\mathbb{N}}(\N,\leq)$ is denoted as $\omega$. Note that $(\N,\leq)$ is well ordered, so $\omega$ is an ordinal.

> [!definition] Upper Bound
> Let $X$ be a nonempty partially ordered set and $A ⊂ X$ is a totally ordered subset. An upper bound for $A⊂X$ is an element $z ∈X$ such that $x ≤z$ for all $x ∈A$. 

> [!definition] Maximal Element
> A maximal element in a partially ordered set $X$ is an element $x ∈X$ such that $y ≥x$ for some $y ∈X$ implies $y = x$.


> [!theorem] Zorn's Lemma
> Let $X$ be a nonempty partially ordered set. If every totally ordered subset of $X$ has an upper bound in $X$, then $X$ has a maximal element. ^11e467

> [!remark]
> Zorn’s lemma is equivalent to the axiom of choice: for any collection of nonempty sets, it is possible to form a new set consisting of one element from each member of the collection.

## Preorder

> [!definition] Preorder
> A *preorder* is a [[Relations and Functions#^759a11|homogeneous binary relation]] that is only [[Relations and Functions#^1bdc5e|reflexive]] and [[Relations and Functions#^1f742d|transitive]]. A set $X$ equipped with a preorder is called a *preordered set*. ^fa7f22
> 

> [!proposition] Equivalence Relation Induced by a Preorder
> Suppose $(X,\lesssim)$ is a preordered set. Define a relation $\sim$ on $X$ by $x\sim y$ if and only if $x\lesssim y$ and $y\lesssim x$. Then $\sim$ is an [[Relations and Functions#^14741d|equivalence relation]] on $X$. Let $[x]$ denote the equivalence class of $x\in X$ under $\sim$. Then the quotient set $X/\sim$ is canonically equipped with a partial order $\leq$ defined by $[x]\leq [y]$ if and only if $x\lesssim y$. ^fa7f24
> 


> [!definition] Directed Set
> A *directed set* is a preordered set $(X,\lesssim)$ such that for any $x,y∈X$, there exists $z\in X$ with $x\lesssim z$ and $y\lesssim z$. In other words, every finite subset has an upper bound. ^fa7f24
> 




