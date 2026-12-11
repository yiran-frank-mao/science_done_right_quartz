---
created: 2026-12-06
updated: 2026-12-09
---
> [!definition] Smooth Embedding
> A smooth map $F\colon M \to N$ is a *smooth embedding* if $F$ is both a topological embedding and an immersion. ^concept-3bd6e63d9727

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

So to be an embedded submanifold, it has to be a subset first. This is actually too restrictive. But fortunately, they are the same as an arbitrary smooth embedding through the following proposition:

> [!proposition]
> Let $F\colon M\hookrightarrow N$ be a [[Mathematics/Geometry/Differential Geometry/Submanifolds and Smooth Embeddings#^concept-3bd6e63d9727|smooth embedding]]. Then the image $F(M)\subset N$ is a topological manifold, and there exists a unique smooth structure on $F(M)$ such that $F\colon M\to F(M)$ is a diffeomorphism. In particular, $F(M)$ is an [[Mathematics/Geometry/Differential Geometry/Submanifolds and Smooth Embeddings#^632f7d|embedded submanifold]] of $N$.
> 

> [!proof]
> The fact that $F$ is a [[Mathematics/Topology/General Topology/Continuous Maps on Topological Spaces#^concept-c0351b82f3b0|topological embedding]] means $F$ restricts to a [[Mathematics/Topology/General Topology/Continuous Maps on Topological Spaces#^85034b|homeomorphism]] $\tilde{F}\colon M\to F(M)$, so $F(M)$ is also a topological manifold. There is clearly a unique smooth structure on $F(M)$ for which $F \colon M \to F(M)$ is a diffeomorphism, namely, consisting of charts $(F(U), \varphi\circ F^{−1})$ where $(U, \varphi)$ is a chart on $M$ (i.e., we push the smooth structure on $M$ to a smooth structure on $F(M)$ along $F$). The inclusion is now a smooth immersion since it is the composition $\iota = F \circ \tilde{F}^{−1}$ of a diffeomorphism and a smooth immersion.

<u><b>e.g.</b></u>
- The canonical example of an embedded submanifold is $\R^{m} \times \{0\}^{n-m}\subset \R^{n}$ with $n > m$. The inclusion is clearly a smooth embedding. In fact, we will see in the [[Mathematics/Geometry/Differential Geometry/Submanifolds and Smooth Embeddings#^concept-07283e52294a|local slice theorem]] that all embedded submanifolds are locally of this form;
- If $M_{1},\cdots, M_{n}$ are nonempty smooth manifolds, and $p_{i}\in M_{i}$ are chosen points for all $i=1,\cdots, n$, then each map $M_{j}\to M_{1}\times \cdots\times M_{n}$ given by $x\mapsto (p_{1},\cdots, p_{j-1}, x, p_{j+1},\cdots p_{n})$ is a smooth embedding;
- The map $\beta \colon (−π, π) \to \R^{2}$ given by $\beta(t) =(\sin(2t), \sin(t))$ is an injective smooth immersion, but not a smooth embedding. The problem is that it’s not a topological embedding! Every neighbourhood $U$ of $\beta(0)$ in the image contains a "cross'' with four arms, while a small interval around $0$ gives only two. Equivalently, $\beta(t_n)\to\beta(0)$ although $t_n\to\pi$ does not converge to $0$, so $\beta^{-1}\colon \beta(-\pi,\pi)\to(-\pi,\pi)$ is not continuous. 
  <img src="https://raw.githubusercontent.com/yiran-frank-mao/image_repo/master/Obsidian/figure_eight_not_embedding.svg" style="width:50%;"/>
- 

> [!lemma] Open Submanifold Lemma
> An open subset of a manifold is an embedded submanifold of the same dimension.

*Proof*  Let $M$ be an $n$-dimensional smooth manifold. Suppose $U\subset M$ is open, and $\mathcal{A}=\{(V_{\alpha}, \varphi_{\alpha})\}$ is an atlas of $M$. Consider the restricted atlas $\mathcal{A}|_{U}=\{(V_{\alpha}\cap U, \varphi_{\alpha}|_{V_{\alpha}\cap U})\}$ which covers $U$. Since each $V_{\alpha}$​ is open in $M$, and $U$ is open in $M$, so $V_{\alpha}\cap U$ is open in $M$ and hence open in the subspace topology on $U$. Moreover, on overlaps, the transition maps are also smooth, and $U$ remains Hausdorff and second countable.

> [!theorem] Local Slice Theorem
> Let $M$ be a smooth $m$–manifold. A subset $S \subset M$ satisfies the *$k$–local slice condition*, where $0\leq k\leq m$, if for each $p \in S$ there is a smooth chart $(U, \varphi)$ around $p$ so that $\varphi(U\cap S)=\varphi(U)\cap (\R^{k}\times\{0\}^{m-k})$.
> A subset $S \subset M$ is an embedded $k$–dimensional submanifold (with an appropriately chosen smooth structure) if and only if it satisfies the $k$–local slice condition.
> <img src="https://raw.githubusercontent.com/yiran-frank-mao/image_repo/master/Obsidian/local_slice_theorem.svg" style="width:80%;"/>
> ^concept-07283e52294a