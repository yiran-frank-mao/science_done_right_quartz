---
created: 2026-12-06
updated: 2026-12-09
---
> [!definition] Smooth Embedding
> A smooth map $F\colon M \to N$ is a *smooth embedding* if $F$ is both a topological embedding and an immersion.  ^9d6e60

> [!remark]
> Recall that if a continuous injection is open (or closed), then it is a topological embedding. Thus, any of the following imply that an injective smooth immersion $F \colon M \to N$ is a smooth embedding^[Here, we used [[Mathematics/Topology/General Topology/Separation and Hausdorff Spaces#^concept-ba358a4796cc|closed map lemma]], [[Mathematics/Topology/General Topology/Compactness of Topological Space#^concept-72a02e644c4a|proper closed map lemma]], and the fact that manifolds are compactly generated because they are locally compact (See [[Compactness of Topological Space#^4e7720|example]]) ]: 
> - F is open; 
> - F is closed;
> - $F$ is proper;
> - $M$ is compact.

## Submanifolds

There are two notions of submanifolds that we will encounter consistently in our lives. One is called an *embedded submanifold*, and the other is called an *immersed submanifold*. We will see that the first one is more restrictive.

> [!definition] Embedded Submanifold
> Suppose $M$ is a [[Mathematics/Geometry/Differential Geometry/Manifolds, Atlases and Smooth Structures#^6ef2ef|smooth manifold with or without boundary]]. An *embedded (or regular) submanifold* of $M$ is a subset $S \subset M$ that is a [[Manifolds, Atlases and Smooth Structures#^3407e4|manifold (without boundary)]] in the [[Mathematics/Topology/Algebraic Topology/Operations on Spaces#^a942da|subspace topology]], endowed with a smooth structure with respect to which the inclusion map $S\hookrightarrow M$ is a [[Mathematics/Geometry/Differential Geometry/Submanifolds and Smooth Embeddings#^9d6e60|smooth embedding]]. ^632f7d

So to be an embedded submanifold, it has to be a subset first. This is actually too restrictive. But fortunately, they are the same as an arbitrary smooth emebedding through the following propostion:

> [!proposition]
> Let $F\colon M\hookrightarrow N$ be a smooth embedding. Then the image $F(M)\subset N$ is a topological manifold, and there exists a unique smooth structure on $F(M)$ such that $F\colon M\to F(M)$ is a diffeomorphism. In particular, $F(M)$ is an embedded submanifold of $N$.
> 

The fact that $F$ is a topological embedding means $F$ restricts to a homeomorphism $\tilde{F}\colon M\to F(M)$

There is clearly a unique smooth structure on S for

whish F : M →S is a diffeomorphism, namely consisting of charts

(F(U), φ ◦F−1) where (U, φ) is a chart on M. The inclusion is now

a smooth immersion since it is the composition ι = F ◦F−1 of a

diffeomorphism and a smooth immersion.

> [!lemma] Open Submanifold Lemma
> An open subset of a manifold is an embedded submanifold of the same dimension.

*Proof*  Let $M$ be an $n$-dimensional smooth manifold. Suppose $U\subset M$ is open, and $\mathcal{A}=\{(V_{\alpha}, \varphi_{\alpha})\}$ is an atlas of $M$. Consider the restricted atlas $\mathcal{A}|_{U}=\{(V_{\alpha}\cap U, \varphi_{\alpha}|_{V_{\alpha}\cap U})\}$ which covers $U$. Since each $V_{\alpha}$​ is open in $M$, and $U$ is open in $M$, so $V_{\alpha}\cap U$ is open in $M$ and hence open in the subspace topology on $U$. Moreover, on overlaps, the transition maps are also smooth, and $U$ remains Hausdorff and second countable.

> [!theorem] Local Slice Theorem
> Let $M$ be a smooth $m$–manifold. A subset $S \subset M$ satisfies the *$k$–local slice condition*, where $0\leq k\leq m$, if for each $p \in S$ there is a smooth chart $(U, \varphi)$ around $p$ so that $\varphi(U\cap S)=\varphi(U)\cap (\R^{k}\times\{0\}^{m-k})$.
> A subset $S \subset M$ is an embedded $k$–dimensional submanifold (with an appropriately chosen smooth structure) if and only if it satisfies the $k$–local slice condition.
> <img src="https://raw.githubusercontent.com/yiran-frank-mao/image_repo/master/Obsidian/local_slice_theorem.svg" style="width:80%;"/>
> 