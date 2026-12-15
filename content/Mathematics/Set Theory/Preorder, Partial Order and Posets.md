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

> [!definition] Hasse Diagram
> A *Hasse diagram* is a graphical representation of a finite [[Mathematics/Set Theory/Preorder, Partial Order and Posets#^concept-aae629aa5d29|poset]] $(X,\leq)$, in which the elements of $X$ are represented as vertices and the order relation is represented as edges. In a Hasse diagram, an edge is drawn from $x$ to $y$ if $x < y$ and there is no element $z$ such that $x < z < y$. The vertices are arranged so that if $x < y$, then $y$ is placed above $x$.
> 

<u><b>e.g.</b></u>  The following is the Hasse diagram of the poset $(\mathcal{P}(\{1,2,3,4\}),\subset)$:
<img src="https://raw.githubusercontent.com/yiran-frank-mao/image_repo/master/Obsidian/Hasse_diagram_of_four_element_set.svg" style="width:32%;"/>

> [!definition] Opposite Poset
> The *opposite (or dual) poset* of a [[Mathematics/Set Theory/Preorder, Partial Order and Posets#^concept-aae629aa5d29|poset]] $(X,\leq)$ is the poset $(X,\leq_{\text{op}})$, where $x\leq_{\text{op}} y$ if and only if $y\leq x$. ^concept-38ae7b176a80

> [!definition] Total Order & Chain
> A *total order* or *linear order* is a partial order that is also [[Relations and Functions#^f0a2cd|connected]].
> A *chain* is a subset of a poset that is a totally ordered set. ^a8688d

<u><b>e.g.</b></u> The [[Number Systems#^5fea5c|real numbers]] $\R$ with their usual ordering $x ≤ y$ form a partially ordered set that is also linearly ordered: either $x ≤ y$ or $y ≤ x$ for any $x, y$.

>[!definition] Monotone Functions
> A function $m\colon A\to B$ between posets $(A,\leq_{A})$ and $(B,\leq_{B})$ is *monotone* if $$a\leq_Ab\implies m(a)\leq_{B}m(b).$$
> This is the morphism between posets. An isomorphism between posets is a bijective monotone function such that its inverse is also monotonic. 
> If there exists a monotonic isomorphism between two two posets, we say that they are *order isomorphic* or have the same *order type*. More formally, an *order type*, is an equivalence class of posets up to order isomorphism. ^893616

> [!remark]
> Note that a bijective monotone function can have a non-monotone inverse. For example, consider the following function that sends any $x$ to $x'$:
> <img src="https://raw.githubusercontent.com/yiran-frank-mao/image_repo/master/Obsidian/monotone_function_has_no_monotone_inverse.svg" style="width:40%;"/>
> We have $c'\leq b'$ but $c\nleq b$.

> [!definition] Well Order & Ordinal
> A total order is called a *well order* if every nonemty subset has a least element in this ordering. 
> An *ordinal* is an order type of a well-ordered set.
> 

<u><b>e.g.</b></u>  
- $(\Z,\leq)$ and $(2\Z,\leq)$ are order isomorphic via the map $n\mapsto 2n$;
- The order type of $(\Z,\leq)$ and $(\Q,\leq)$ are usually denoted as $\pi$ and $\eta$ respectively, and $\pi\neq \eta$, though both sets are countably infinite;
- The order type of $\newcommand{\N}{\mathbb{N}}(\N,\leq)$ is denoted as $\omega$. Note that $(\N,\leq)$ is well ordered, so $\omega$ is an ordinal.


> [!definition] Upper Bound, Join and Lower Bound, Meet
> Let $X$ be a nonempty partially ordered set and $A \subset X$ is a subset. An *upper bound* for $A\subset X$ is an element $z \in X$ such that $x \leq z$ for all $x \in A$. A *join (or supremum)* of $A$ is an upper bound $z$ of $A$ such that for any other upper bound $z'$ of $A$, we have $z \leq z'$. The join of $A$ is denoted as $\bigvee A$.
> Dually, a *lower bound* for $A\subset X$ is an element $z \in X$ such that $z \leq x$ for all $x \in A$. A *meet (or infimum)* of $A$ is a lower bound $z$ of $A$ such that for any other lower bound $z'$ of $A$, we have $z' \leq z$. The meet of $A$ is denoted as $\bigwedge A$.

> [!proposition]
> Join and meet are unique if they exist.
> 

> [!proof]
> Suppose $z_1$ and $z_2$ are two joins of $A$. Then $z_1$ is an upper bound of $A$, so $z_2 \leq z_1$. Similarly, $z_1 \leq z_2$, so by antisymmetry, we have $z_1 = z_2$. The proof for meet is similar.
> 

> [!definition] Maximal Element
> A *maximal element* in a partially ordered set $X$ is an element $x ∈X$ such that $y ≥x$ for some $y \in X$ implies $y = x$.

> [!definition] Lattice
> A *lattice* is a poset $(X,\leq)$ such that every pair of elements has a join and a meet. Equivalently, a lattice is a poset in which every finite subset has both a join and a meet.
> 

^concept-f1d9848b4b94

<u><b>e.g.</b></u>  
- If $S$ is a set, then the power set $\mathcal{P}(S)$ with the partial order of inclusion is a lattice. The join of two subsets $A,B\subset S$ is their union $A\cup B$, and the meet is their intersection $A\cap B$;
- If $n$ is a positive integer, define $\newcommand{\Div}{\mathrm{Div}}\Div(n)$ to be the set of all the positive divisors of $n$. Then $\Div(n)$ is a partially ordered set if one defines $d\leq d'$ to mean $d \mid  d'$. Here, $d \wedge d' = \gcd(d, d')$ and $d \vee d' = \lcm(d, d')$;
- If $\newcommand{\H}{\mathcal{H}}\H$ is a [[Mathematics/Functional Analysis/Hilbert Spaces#^concept-309eb44da4da|Hilbert space]], then the set of orthogonal projections $P(\H)\subset B(\H)$ 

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




