---
created: 2026-12-06
updated: 2026-12-09
---
> [!definition] Smooth Embedding
> A smooth map $F\colon M \to N$ is a *smooth embedding* if $F$ is both a [[Mathematics/Topology/General Topology/Continuous Maps on Topological Spaces#^concept-c0351b82f3b0|topological embedding]] and an [[Mathematics/Geometry/Differential Geometry/Smooth Maps#^9d6e60|immersion]]. ^concept-3bd6e63d9727

> [!remark]
> Recall that if a continuous injection is open (or closed), then it is a topological embedding. Thus, any of the following imply that an injective smooth immersion $F \colon M \to N$ is a smooth embedding^[Here, we used [[Mathematics/Topology/General Topology/Separation and Hausdorff Spaces#^concept-ba358a4796cc|closed map lemma]], [[Mathematics/Topology/General Topology/Compactness of Topological Space#^concept-72a02e644c4a|proper closed map lemma]], and the fact that manifolds are compactly generated because they are locally compact (See [[Compactness of Topological Space#^4e7720|example]]) ]: 
> - F is [[Continuous Maps on Topological Spaces#^cd295d|open]]; 
> - F is [[Continuous Maps on Topological Spaces#^cd295d|closed]];
> - $F$ is [[Mathematics/Topology/General Topology/Compactness of Topological Space#^concept-f338be9bfa88|proper]];
> - $M$ is [[Mathematics/Topology/General Topology/Compactness of Topological Space#^da2511|compact]].

## Embedded Submanifolds

There are two notions of submanifolds that we will encounter consistently in our lives. One is called an *embedded submanifold*, and the other is called an *immersed submanifold*. We will see that the first one is more restrictive.

> [!definition] Embedded Submanifold
> Suppose $M$ is a [[Mathematics/Geometry/Differential Geometry/Manifolds, Atlases and Smooth Structures#^6ef2ef|smooth manifold with or without boundary]]. An *embedded (or regular) submanifold* of $M$ is a subset $S \subset M$ that is a [[Manifolds, Atlases and Smooth Structures#^3407e4|manifold (without boundary)]] in the [[Mathematics/Topology/General Topology/Constructions on Topological Spaces#^a942da|subspace topology]], endowed with a smooth structure with respect to which the inclusion map $S\hookrightarrow M$ is a [[Mathematics/Geometry/Differential Geometry/Smooth Maps#^9d6e60|smooth embedding]]. ^632f7d

So to be an embedded submanifold, it has to be a subset first. This is actually too restrictive. But fortunately, they are the same as an arbitrary smooth embedding through the following proposition:

> [!proposition]
> Let $F\colon M\hookrightarrow N$ be a [[Mathematics/Geometry/Differential Geometry/Submanifolds and Smooth Embeddings#^concept-3bd6e63d9727|smooth embedding]]. Then the image $F(M)\subset N$ is a topological manifold, and there exists a unique smooth structure on $F(M)$ such that $F\colon M\to F(M)$ is a diffeomorphism. In particular, $F(M)$ is an [[Mathematics/Geometry/Differential Geometry/Submanifolds and Smooth Embeddings#^632f7d|embedded submanifold]] of $N$.
> 

> [!proof]
> The fact that $F$ is a [[Mathematics/Topology/General Topology/Continuous Maps on Topological Spaces#^concept-c0351b82f3b0|topological embedding]] means $F$ restricts to a [[Mathematics/Topology/General Topology/Continuous Maps on Topological Spaces#^85034b|homeomorphism]] $\tilde{F}\colon M\to F(M)$, so $F(M)$ is also a topological manifold. There is clearly a unique smooth structure on $F(M)$ for which $F \colon M \to F(M)$ is a diffeomorphism, namely, consisting of charts $(F(U), \varphi\circ F^{−1})$ where $(U, \varphi)$ is a chart on $M$ (i.e., we push the smooth structure on $M$ to a smooth structure on $F(M)$ along $F$). The inclusion is now a smooth immersion since it is the composition $\iota = F \circ \tilde{F}^{−1}$ of a diffeomorphism and a smooth immersion.

<u><b>e.g.</b></u>
- The canonical example of an embedded submanifold is $\R^{m} \times \{0\}^{n-m}\subset \R^{n}$ with $n > m$. The inclusion is clearly a smooth embedding. In fact, we will see in the [[Mathematics/Geometry/Differential Geometry/Submanifolds and Smooth Embeddings#^concept-07283e52294a|local slice theorem]] that all embedded submanifolds are locally of this form;
- If $M_{1},\cdots, M_{n}$ are nonempty smooth manifolds, and $p_{i}\in M_{i}$ are chosen points for all $i=1,\cdots, n$, then each map $M_{j}\to M_{1}\times \cdots\times M_{n}$ given by $x\mapsto (p_{1},\cdots, p_{j-1}, x, p_{j+1},\cdots p_{n})$ is a smooth embedding;
- *Figure-eight curve*: The map $\beta \colon (−π, π) \to \R^{2}$ given by $\beta(t) =(\sin(2t), \sin(t))$ is an injective smooth immersion, but not a smooth embedding. The problem is that it’s not a topological embedding! Every neighbourhood $U$ of $\beta(0)$ in the image contains a "cross'' with four arms, while a small interval around $0$ gives only two. Equivalently, $\beta(t_n)\to\beta(0)$ although $t_n\to\pi$ does not converge to $0$, so $\beta^{-1}\colon \beta(-\pi,\pi)\to(-\pi,\pi)$ is not continuous;
  <img src="https://raw.githubusercontent.com/yiran-frank-mao/image_repo/master/Obsidian/figure_eight_not_embedding.svg" style="width:50%;"/>
- *Dense curve on the torus*: The quotient $q \colon \R^{2} \to \R^{2}/\Z^{2} T^{2}$ onto the torus is a smooth immersion. Let $\alpha$ be an irrational number and consider the line $\gamma\colon \R\to \R^{2}$ of irrational slope $\gamma(t)=(t,\alpha t)$. Then the composition $q \circ \gamma \colon \R \to T^{2}$ is a smooth, injective immersion. However, it is not a topological embedding (the map is not [[Mathematics/Topology/General Topology/Compactness of Topological Space#^concept-f338be9bfa88|proper]], and the subspace topology is not homeomorphic to $\R$; in fact the image is dense!);
  <img src="https://raw.githubusercontent.com/yiran-frank-mao/image_repo/master/Obsidian/dense_curve_on_the_torus.svg" style="width:93%;"/>
- If $U \subset M$ is open and $f \colon U \to N$ is a smooth map, then we get a map $\theta \colon U \to M \times N$ given by $\theta(x) = (x, f (x))$. We have seen this is a topological embedding. In fact, it’s also smooth and an immersion: the composition $U \xrightarrow{\theta} M \times N \xrightarrow{\pi} M$ is the identity, so the chain rule implies $\d_{x}\theta$ is injective for all $x\in U$. Hence it’s a smooth embedding and the image (i.e., the graph of $f$) is a smooth submanifold of $M \times N$;
- The map $\gamma \colon \R \to \R^{2}$ given by $\gamma(t) = (0, t^{3})$ is smooth and a topological embedding, but it is not a smooth embedding because $\gamma'(0) = 0$. However, the map $t \mapsto (t, t^{3})$ is a smooth embedding since its a graph;
- The sphere $S^{n}$ is embedded in $\R^{n+1}$: It is not hard to show the inclusion $\iota \colon S^{n} \to \R^{n+1}$ is a smooth immersion and hence a smooth embedding.

> [!theorem] Local Slice Theorem
> Let $M$ be a [[Mathematics/Geometry/Differential Geometry/Manifolds, Atlases and Smooth Structures#^6ef2ef|smooth $m$-manifold]]. A subset $S \subset M$ satisfies the *$k$–local slice condition*, where $0\leq k\leq m$, if for each $p \in S$ there is a smooth chart $(U, \varphi)$ around $p$ so that $\varphi(U\cap S)=\varphi(U)\cap (\R^{k}\times\{0\}^{m-k})$.
> A subset $S \subset M$ is a $k$–dimensional [[Mathematics/Geometry/Differential Geometry/Submanifolds and Smooth Embeddings#^632f7d|embedded submanifold]] (with an appropriately chosen smooth structure) if and only if it satisfies the $k$–local slice condition.
> <img src="https://raw.githubusercontent.com/yiran-frank-mao/image_repo/master/Obsidian/local_slice_theorem.svg" style="width:80%;"/>
> ^concept-07283e52294a

> [!proof] Proof Sketch
> Suppose $S$ satisfies the $k$-local slice condition. Then it is automatically [[Mathematics/Topology/General Topology/Separation and Hausdorff Spaces#^f7bcc8|Hausdorff]] and [[Mathematics/Topology/General Topology/Countability Axioms and Nets#^concept-5144b7350d14|second countable]]. Note that the projection $\pi\colon \R^{m}\to \R^{k}$ restricts to a homeomorphism $\pi|_{k}\colon \R^{k}\times\{0\}^{m-k}\to \R^{k}$. Thus for each slice chart $(U,\varphi)$ around $p\in S$, the following composition is a homeomorphism: $$ U\cap S \xrightarrow{\varphi} \varphi(U)\cap (\R^{k}\times \{0\}^{m-k}) \xrightarrow{\pi|_{k}} \pi(\varphi(U)). $$Projections are open maps, so $\pi(\varphi(U))\subset\R^{k}$ is open. Hence we can take $(U\cap S, \pi\circ\varphi)$ to be a chart on $S$. One can check that the collection of all such charts form a smooth structure on $S$, and the inclusion map becomes a smooth embedding.
> Conversely, if $S\subset M$ is an embedded submanifold, then the inclusion $\iota\colon S\hookrightarrow M$ is an immersion. Hence the [[Mathematics/Geometry/Differential Geometry/Smooth Maps#^concept-cf11797a0d9b|local immersion theorem]] gives us a chart $(U,\varphi)$ around $p\in S$ such that $\varphi(U\cap S)=\varphi(U)\cap (\R^{k}\times\{0\}^{m-k})$. Thus $S$ satisfies the $k$-local slice condition.

> [!corollary] Open Submanifold Lemma
> An embedded submanifold of a smooth $n$-manifold $M$ (without boundary) is of the same dimension $n$ iff it is an open subset of $M$.

> [!proof]
> Let $M$ be an $n$-dimensional smooth manifold. If $S\subset M$ is open, then it is clear that the inclusion map is a smooth embedding because it is the identity map in local coordinates. Conversely, if $S\subset M$ is an embedded submanifold of the same dimension $n$, then the inclusion map $\iota$ is a smooth embedding, thus is an immersion. But since $S$ has the same dimension as $M$, $\d_{p}\iota$ has to be an isomorphism for all $p\in S$, thus $\iota$ is a local diffeomorphism by the [[Smooth Maps#^01294b|inverse function theorem]], so $\iota$ is an open map, i.e., $S$ is open in $M$.
> 

> [!remark]
> We can also see this from the local slice theorem (that's why I put it as a corollary here!). If $S$ is an embedded submanifold of the same dimension as $M$, then for each $p\in S$, there exists a chart $(U,\varphi)$ around $p$ such that $\varphi(U\cap S)=\varphi(U)\cap (\R^{n}\times\{0\}^{0})=\varphi(U)$. Thus $U\cap S=U$, which means that $U\subset S$, and $S$ is open in $M$.
> 

## Level Sets and Regular Values

> [!definition] Regular, Critical Points and Values
> Let $F\colon M\to N$ be [[Smooth Maps#^4fb5f6|smooth]]. Then we call
> - $p\in M$ a *regular point* of $F$ if $\d_{p}F\colon T_{p}M\to T_{F(p)}N$ is surjective; otherwise, it is a *critical point*.
> - $q\in N$ a *regular value* of $F$ if all points in the preimage $F^{-1}(q)$ are regular points; otherwise, it is a *critical value*.
> 

> [!theorem] Regular Value Theorem
> If $q\in N$ is a regular value of $F\colon M\to N$, then the preimage $F^{-1}(q)$ is either empty or an embedded submanifold of $M$ of dimension $\dim M-\dim N$.
> 

> [!proof]
> Since $\d_{p}F$ is surjective for all $p\in F^{-1}(q)$, the [[Mathematics/Geometry/Differential Geometry/Smooth Maps#^concept-cf11797a0d9b|local submersion theorem]] says that there are charts $(U,\varphi)$ at $p$ and $(V,\psi)$ at $q$ with $\psi(q)=0$ such that the local coordinate representation of $F$ looks like $$ \widehat{F}(x_{1},\cdots, x_{n},x_{n+1},\cdots, x_{m})=(x_{1},\cdots, x_{n}). $$Thus in these coordinates, $\varphi(U\cap F^{-1}(q))= \{ 0,\cdots,0,\varphi_{n+1}(x),\cdots, \varphi_{m}(x)) \mid x\in U \ \}=\varphi(U)\cap (\{0\}^{n}\times\R^{m-n})$. Therefore, $F^{-1}(q)$ satisfies the $m-n$ local slice condition, and hence is an embedded submanifold of $M$ of dimension $m-n$ by the [[Mathematics/Geometry/Differential Geometry/Submanifolds and Smooth Embeddings#^concept-07283e52294a|local slice theorem]].
> 

> [!corollary]
> If $F \colon M \to N$ is a submersion, then every (nonempty) level set $F^{−1}(q)$ is an embedded submanifold of codimension $\dim(N)$.
> 

<u><b>e.g.</b></u>
- This makes it easy to prove that $S^{n}$ is embedded in $\R^{n+1}$. Actually, $S^{n}$ is a level set of the smooth map $F\colon \R^{n+1}\to \R$ defined by $F(x)=\|x\|^{2}$, and $1$ is a regular value of $F$ since $\d_{x}F=2\begin{pmatrix}x_{1},x_{2},\cdots,x_{n+1}\end{pmatrix}$, which is surjective whenever $x\neq 0$. Hence $S^{n}$ is an embedded submanifold of $\R^{n+1}$ of dimension $n$;
- Consider the smooth map $f\colon\R^{2}\to\R$ given by $f(x,y)=x^{2}-y^{2}$. The differential is $\d_{(x,y)}f=\begin{pmatrix}2x -2y\end{pmatrix}$, which is surjective except at the origin. Thus $f^{-1}(c)$ is a submanifold provided $c\neq 0$;
  <img src="https://raw.githubusercontent.com/yiran-frank-mao/image_repo/master/Obsidian/level_sets_of_x^2-y^2.svg" style="width:75%;"/>

If $S \subset M$ is an embedded submanifold, then the inclusion $\iota \colon S \hookrightarrow M$ is an immersion. Hence $\d_{p}\iota \colon T_{p}S \to T_{p}M$ is an injection for each $p \in S$, which means we can identify the tangent space $T_{p}S$ of the submanifold with its image $\d_{p}\iota(T_{p}S) \leq T_{p} M$ in the ambient tangent space. This subspace has a particularly nice description in the case of the level set of a regular value:

> [!proposition]
> Suppose $F\colon M\to N$ is a smooth map and $q\in N$ is a regular value. Then for each $p\in S:=F^{-1}(q)$, the tangent space $T_{p}S$ of the embedded submanifold $S\subset M$ is given by $$ T_{p}S=\ker(\d_{p}F). $$
> 

> [!proof]
> Note that $S\xrightarrow{\iota}M \xrightarrow{F}N$ is the constant map sending everything to $q$, so $\d_{p}(F\circ \iota)=\d_{p}F\circ\d_{p}\iota=0$. Hence $\d_{p}\iota(T_{p}S)\subseteq \ker(\d_{p}F)$. Since $\dim T_{p}S=\dim M-\dim N$ and $\dim \ker(\d_{p}F)=\dim M-\dim N$, we conclude that $\d_{p}\iota(T_{p}S)=\ker(\d_{p}F)$.
> 

<u><b>e.g.</b></u>  
- As we mentioned earlier, the sphere $S^{n}\subset\R^{n+1}$ is a level set of $f(x) = \|x\|^2$. So the tangent space at some $a=(a_{1},\cdots, a_{n+1})\in S^{n}$ is $$\ker(\d_{a}f)=\left\{v\in T_{a}\R^{n+1} \mid \begin{pmatrix}2a_{1},\cdots, 2a_{n}\end{pmatrix} \begin{pmatrix}v_{1} \\ \vdots \\ v_{n}\end{pmatrix} = 0 \right\},$$namely, the set of vectors that are orthogonal to $a$ (in $\R^{n+1}$), which is exactly what we expect for the tangent space of the sphere at $a$. 
  <img src="https://raw.githubusercontent.com/yiran-frank-mao/image_repo/master/Obsidian/tangent_space_of_sphere.svg" style="width:38%;"/>
- Now we show that the [[Linear Groups#^880665|orthogonal group]] $\newcommand{\O}{\mathrm{O}}\O_{n}(\R)$ is an embedded submanifold of $M_{n}(\R)$. Recall that $\O_{n}(\R)=\{X\in M_{n}(\R) \mid X^{\top} X= I_{n}\}$. Define $f\colon M_{n}(\R)\to M_{n}(\R)$, $X\mapsto X^{\top}X$. 

