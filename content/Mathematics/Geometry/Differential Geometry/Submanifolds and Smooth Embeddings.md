---
created: 2026-12-06
updated: 2026-12-08
---
> [!definition] Smooth Embedding
> A smooth map $F\colon M \to N$ is a *smooth embedding* if $F$ is both a topological embedding and an immersion.  ^9d6e60

> [!remark]
> Recall that if a continuous injection is open (or closed), then it is a topological embedding. Thus, any of the following imply that an injective smooth immersion $F \colon M \to N$ is a smooth embedding^[Here, we used [[Mathematics/Topology/General Topology/Separation and Hausdorff Spaces#^concept-ba358a4796cc|closed map lemma]], [[Mathematics/Topology/General Topology/Compactness of Topological Space#^concept-72a02e644c4a|proper closed map lemma]], and the fact that manifolds are compactly generated because they are locally compact (See [[Compactness of Topological Space#^4e7720|example]]) ]: 
> - F is open; 
> - F is closed;
> - $F$ is proper;
> - $M$ is compact.
> 

> [!theorem] Regular Value Theorem
> 

## Submanifolds

There are two notions of submanifolds that we will encounter consistently in our lives. One is called an *embedded submanifold*, and the other is called an *immersed submanifold*. We will see that the first one is more restrictive.

> [!definition] Submanifold of $\R^{n}$
> A subset $S\subseteq \R^{n}$ is a $k$-dimensional submanifold of $\R^{n}$, if for every $x\in S$ there exists an open set $U\subseteq \R^{n}$ containing $x$ and a diffeomorphism $\varphi\colon U\to \R^{n}$ such that $\varphi(U\cap S)=\varphi(U)\cap (\R^{k}\times \{0\})$, with $0\in\R^{n-k}$. We call such a map $\varphi$ a submanifold chart for $S$ at $x$.

<u><b>e.g.</b></u>  

> [!proposition]
> Any $k$-dimensional submanifold $S$ of $\R^{n}$ is a smooth manifold.

There are several equivalent ways to define submanifolds:

> [!proposition]
> Let $\Sigma$ be a subset of $\mathbb{R}^n$. The following are equivalent:
> 1. $\Sigma$ is a $k$-dimensional submanifold of $\mathbb{R}^n$;
> 2. $\Sigma$ is locally the graph of a smooth function. That is, for every $x \in \Sigma$, there is a neighbourhood $U$ of $x$ in $\mathbb{R}^n$, a linear injection $\iota: \mathbb{R}^k \to \mathbb{R}^n$ and a complementary linear injection $\iota^{\perp}\colon \mathbb{R}^{n-k} \to \mathbb{R}^n$,  
>    an open subset $A \subset \mathbb{R}^k$, and a smooth map $u: A \to \mathbb{R}^{n-k}$ such that  
>    $$\Sigma \cap U = \{\iota(z) + \iota^{\perp}(u(z)) : z \in A\}.$$
> 3. $\Sigma$ is locally the level set of a submersion. That is, for every $x \in \Sigma$, there is a neighbourhood $U$ of $x$ in $\mathbb{R}^n$ and a submersion $G: U \to \mathbb{R}^{n-k}$ such that  
>    $$\Sigma \cap U = G^{-1}(0) = \{y \in U : G(y) = 0\}.$$
> 4. $\Sigma$ is locally the image of an embedding. That is, for every $x \in \Sigma$, there exists a neighbourhood $U$ of $x$ in $\mathbb{R}^n$, an open set $A \subset \mathbb{R}^k$, and a smooth embedding $F\colon A \to U$ such that $\Sigma \cap U = F(A)$.
>  

> [!definition] Embedded Submanifold
> Suppose $M$ is a smooth manifold with or without boundary. An *embedded (or regular) submanifold* of $M$ is a subset $S \subset M$ that is a manifold (without boundary) in the subspace topology, endowed with a smooth structure with respect to which the inclusion map $S\hookrightarrow M$ is a [[Mathematics/Geometry/Differential Geometry/Submanifolds and Smooth Embeddings#^9d6e60|smooth embedding]]. ^632f7d

> [!lemma] Open Submanifold Lemma
> An open subset of a manifold is an embedded submanifold of the same dimension.

*Proof*  Let $M$ be an $n$-dimensional smooth manifold. Suppose $U\subset M$ is open, and $\mathcal{A}=\{(V_{\alpha}, \varphi_{\alpha})\}$ is an atlas of $M$. Consider the restricted atlas $\mathcal{A}|_{U}=\{(V_{\alpha}\cap U, \varphi_{\alpha}|_{V_{\alpha}\cap U})\}$ which covers $U$. Since each $V_{\alpha}$​ is open in $M$, and $U$ is open in $M$, so $V_{\alpha}\cap U$ is open in $M$ and hence open in the subspace topology on $U$. Moreover, on overlaps, the transition maps are also smooth, and $U$ remains Hausdorff and second countable.


Smooth manifolds 