Recall from the [[Abelianisation of Groups|abelianisation section]] that we defined a [[Abelianisation of Groups#^57e861|derived series for groups]]:

![[Abelianisation of Groups#^57e861]]

Now in this page, we introduce other series of groups, which are also important in the study of group theory.

> [!definition] Subgroup Series and Subnormal Series
> A *subgroup series* of a group $G$ is a chain of subgroups: 
> $$0=H_{0}\leq H_{1}\leq\cdots\leq H_{n}=G.$$
> If each $H_{i}\triangleleft H_{i+1}$, then the series is called a *subnormal series*, and the quotient groups $H_{i+1}/H_{i}$ are called the *factors* of the series. ^concept-8976f74a9ab8


## Composition Series

> [!definition] Composition Series
> For a group $G$. A *composition series* is a [[Mathematics/Group Theory/Series of Groups#^concept-8976f74a9ab8|subnormal series]] of subgroups such that the corresponding factor series is a series of simple groups.

<u><b>e.g.</b></u>  We have the following com

> [!theorem] Jordan-Hölder Theorem
> Any two composition series of a group $G$ are equivalent. In particular, the length of a composition series, if one exists, is an invariant of $G$.


## Central Series and Nilpotency

> [!definition] Lower Central Series and Nilpotency
> The *lower central series* of a group $G$ is defined recursively:
> $$ C^0(G) = G, \quad C^{k+1}(G) = [C^{k}(G),G] $$
> A [[Groups, Order and Subgroups#^6e0960|group]] $G$ is *nilpotent* if $C^{n}(G) = 0$ for some $n\in\N$. ^f7e0b3
> 

> [!proposition] 
> Every nilpotent group is solvable.
> 
