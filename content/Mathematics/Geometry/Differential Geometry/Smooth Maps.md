---
created: 2025-10-19
updated: 2026-12-09
completed: true
---
## Smoothness

>[!definition] Smooth Map
>Let $M$ be a [[Mathematics/Geometry/Differential Geometry/Manifolds, Atlases and Smooth Structures#^6ef2ef|smooth $n$-manifold]], an atlas $\mathcal{A}$ representing the differentiable structure on $M$. Let $N$ be another smooth $k$-manifold, and differentiable atlas $\mathcal{B}$. Let $f$ be a map from $M$ to $N$. Then $f$ is *smooth* if it is continuous, and for all $x\in M$, and every chart $\varphi\colon U\to V$ in $\mathcal{A}$ with $x\in U$ and $\eta\colon W\to Z$ in $\mathcal{B}$ with $f(x)\in W$, the map $\widehat{f}:=\eta \circ f \circ \varphi^{-1}$ (this is called the *coordinate representation of $f$*) is smooth on $\newcommand{\R}{\mathbb{R}}Z \subset \R^{k}$.
> <img src="https://raw.githubusercontent.com/yiran-frank-mao/image_repo/master/Obsidian/smooth_maps_between_smooth_manifolds.svg" style="width:45%;"/>
> The collection of all such smooth maps are denoted as $C^{\infty}(M,N)$, and we usually write $C^{\infty}(M)$ for $C^{\infty}(M,\R)$. ^4fb5f6

> [!remark]
> Although the definition requires that the map $\eta \circ f \circ \varphi^{-1}$ is smooth for every chart $\varphi\colon U\to V$ in the atlas, it is enough to check the smoothness for a single chart around each point, because our atlases are smooth, so transition maps are all smooth!
> Moreover, to also check continuity in a streamlined way, we simply need to show that for each $x\in M$ there exists a chart $(U, \varphi)$ at $x$ and a chart $(V, ψ)$ at $f(x)$ such that $f (U) \subset V$ and $\psi \circ f \circ \varphi^{−1} \colon \varphi(U) \to \psi(V)$ is smooth.

<u><b>e.g.</b></u>  
- Every constant map is smooth;
- The identity map $\text{id}_{M}\colon M\to M$ is smooth;
- The inclusion map $i\colon U\hookrightarrow M$ is smooth for every open subset $U\subset M$;
- The composition of smooth maps is smooth;
- The map $\varepsilon\colon \R \to S^{1}$ given by $\varepsilon(t)=e^{2\pi i t}$ is smooth, because fix any $t_{0}\in \R$, we can take the chart $\varphi\colon S^{1}\setminus \{-e^{2\pi i t_{0}}\}\to (-1,1)$ given by $\varphi(z)=\log (ze^{-2\pi i t_{0}})$, then for all $t\in\varepsilon^{-1}(S^{1}\setminus \{-e^{2\pi i t_{0}}\})$, $\varphi \circ \varepsilon(t)=t-t_{0}$ is smooth;
- The inclusion map $\iota\colon S^{n}\hookrightarrow \R^{n+1}$ is smooth: its its coordinate representation with respect to our favourite chart $(U_{i}^{\pm},\varphi_{i}^{\pm})$ is $$\widehat{\iota}(x_{1},\cdots,x_{n})=\varphi_{i}^{\pm}\circ \iota (x_{1},\cdots,x_{n})=\left(x_{1},\cdots,x_{i-1},\pm \sqrt{1-\sum_{j=1}^{n}x_{j}^{2}},x_{i},\cdots,x_{n}\right),$$which is smooth on its domain.
- The quotient map $\newcommand{\RP}{\mathbb{R}\mathrm{P}}\pi\colon \R^{n+1}\setminus \{0\}\to\RP^{n}$ is smooth: its coordinate representation with respect to our favourite chart $(U_{i},\varphi_{i})$ is $$\widehat{\pi}(x_{0},x_{1},\cdots,x_{n})=\varphi_{i}\circ \pi (x_{0},x_{1},\cdots,x_{n})=\left(\frac{x_{0}}{x_{i}}, \frac{x_{1}}{x_{i}},\cdots,\frac{x_{n}}{x_{i}}\right).$$

> [!lemma] Gluing Lemma for Smooth Maps (Smoothness is Local)
> Let $f\colon M\to N$ be a function between smooth manifolds. Then $f$ is smooth iff each $p\in M$ has an open neighbourhood $U_{p}$ such that $f|_{U_{p}}$ is smooth^[Note that we have shown that [[Manifolds, Atlases and Smooth Structures#^2794bb|any open subset of a smoot manifold is a smooth submanifold]].].
> 

*Proof*  The "only if" part is clear. 

> [!proposition]
> A map $f\colon M\to \R^{n}$ is smooth if and only if each component function $f_{i}$ is smooth.

> [!proof]
> If $f$ is smooth, then $f_{i}\circ \varphi^{-1}$ is smooth for every chart $\varphi\colon U\to V$. Conversely, if each $f_{i}$ is smooth, then $f\circ \varphi^{-1}=(f_{1}\circ \varphi^{-1},f_{2}\circ \varphi^{-1},\dots, f_{n}\circ \varphi^{-1})$ is smooth.
> 

> [!proposition]
> A map $g$ between smooth manifolds $M$ and $N$ is smooth if and only if $f \circ g$ is a smooth function on $M$ whenever $f$ is a smooth function on $N$.

> [!proof]
> Clearly if $\chi$ is smooth, then $f\circ \chi$ is smooth. Conversely, if $f\circ \chi$ is smooth on $M$, then for every chart $\varphi\colon U\to V$ in the atlas of $M$, the composition $f\circ \chi \circ \varphi^{-1}$ is smooth on $V$. Hence $\chi$ is smooth by definition.
> 

> [!proposition]
> A map $F\colon M\to N$ between smooth manifolds is smooth if and only if for every smooth function $f\colon N\to \R$, the precomposition $f\circ F$ is a smooth function on $M$. Equivalently, the pullback satisfies $F^{*}(C^{\infty}(N)) \subset C^{\infty}(M)$.
> 

> [!definition] Diffeomorphism
> A map $F\colon M \to N$ between smooth manifolds is a *diffeomorphism* if it is smooth, and has a smooth inverse. ^39ce42
> 

## Further Classification of Smooth Maps

### Immersions and Submerions

In calculus and real analysis, a large amount of information of a smooth function is included in its derivative. Similarly, we can classify smooth maps between smooth manifolds through their differentials.

> [!definition] Rank
> Suppose $F\colon M\to N$ is a [[Mathematics/Geometry/Differential Geometry/Smooth Maps#^4fb5f6|smooth map]] between smooth manifolds, and $x\in M$. The *rank* of $F$ at $x$, denoted $\operatorname{rank}_{x}(F)$, is the rank of the differential $\newcommand{\d}{\mathrm{d}}\d_{x} F \colon T_{x}M \to T_{F(x)}N$. If $\operatorname{rank}_{x}(F)$ is constant for all $x\in M$, we say that $F$ has *constant rank*. ^concept-3bf7c5ca0df4

> [!definition] Immersion & Submersion
> A smooth map $F\colon M\to N$ is an *immersion* if $\d_{x} F$ is [[Mathematics/Set Theory/Relations and Functions#^042daf|injective]] for all $x\in M$, and a *submersion* if $\d_{x} F$ is [[Mathematics/Set Theory/Relations and Functions#^042daf|surjective]] for all $x\in M$. Equivalently, $F$ is an immersion if it is full rank and $\dim M\leq \dim N$, and a submersion if it is full rank and $\dim M\geq \dim N$. ^9d6e60

> [!proposition] Local Persistence of Rank
> If $F\colon M\to N$ has rank $k$ at $x\in M$, then there exist an open neighborhood $U$ of $x$ such  that $F|_{U}$ has rank at least $k$ for all $y\in U$.
> 

> [!proof]
> In local coordinates near $p\in M$ and $F(p)\in N$, the differential $\d_{p}F$ has a $k\times k$ submatrix (i.e., minor) with nonzero determinant. By continuity of the determinant, we can find an open neighborhood $U$ of $p$ such that the same submatrix has nonzero determinant for all $q\in U$. Thus $\d_{q}F$ has rank at least $k$ for all $q\in U$.
> 

<u><b>e.g.</b></u>  
- Canonical projections $\pi\colon M\times N\to M$ are submersions;
- A smooth curve $\gamma\colon I\to M$ is an immersion if and only if it has no stationary points, i.e., $\gamma'(t)\neq 0$ for all $t\in I$;
- The canonical bundle projection $\pi\colon TM\to M$ is a submersion;
- Composition of immersions is an immersion, and composition of submersions is a submersion;
- Suppose $F\colon M\to N$ is a smooth map, then its graph $x\mapsto (x, F(x))$ is an immersion $M\mapsto M\times N$;
- A composition of submersions is a submersion, and a composition of immersions is an immersion;
- Consider the parametrization of $S^{2}$ using spherical coordinates $F\colon S^{2}\to \R^{3}$ given by $F(\theta,\phi)=(\sin(\phi)\cos(\theta),\sin(\phi)\sin(\theta),\cos(\phi))$. Then at some $(\theta,\phi)$, we have $$ \d_{(\theta,\phi)} F=
\begin{pmatrix}
-\sin(\phi)\sin(\theta) & \cos(\phi)\cos(\theta) \\
\sin(\phi)\cos(\theta) & \cos(\phi)\sin(\theta) \\
0 & -\sin(\phi)
\end{pmatrix}. $$This has full rank 2 whenever $ϕ \neq k\pi$ for all $k\in\mathbb{Z}$.

### Local Diffeomorphisms

> [!definition] Local Diffeomorphism
> $F$ is a *local diffeomorphism about $x\in M$* if there is an open neighborhood $U$ of $x$ such that $F|_{U}$ is a diffeomorphism to an open subset of $N$. $F$ is simply a *local diffeomorphism (everywhere)* if it is a local diffeomorphism about $x$ for all $x\in M$. ^4980d9
> 

> [!remark]
> We have shown that an open subset $U\subset M$ is itself a manifold. Also, in this case, we must have $\dim M=\dim N$!
> 

<u><b>e.g.</b></u>  Every composition or finite product of local diffeomorphisms is a local diffeomorphism.

> [!theorem] Inverse Function Theorem
> A smooth map $F\colon M\to N$ is a local diffeomorphism at $p\in M$ if and only if $\d_{p}F\colon T_{p}M\to T_{F(p)}N$ is invertible.
> <img src="https://raw.githubusercontent.com/yiran-frank-mao/image_repo/master/Obsidian/inverse_function_theorem.svg" alt="sphere" style="width:54%;"> ^01294b

> [!proof]
> One direction is obvious: if $F$ is a local diffeomorphism, then $\d_{p}F$ must be invertible. Conversely, let $(U,\varphi)$ be a chart around $p$ and $(V,\psi)$ be a chart around $F(p)$ with $F(U)\subset V$. Since $\d_{p}\varphi$ and $\d_{F(p)}\psi$ are isomorphisms, the differential $\d_{\varphi(p)}(\psi\circ F\circ \varphi^{-1})$ is invertible. By the [[Inverse Function Theorem#^d575f6|classical inverse function theorem]], there exists an open neighborhood $W$ of $\varphi(p)$ such that $\psi\circ F\circ \varphi^{-1}|_{W}$ is a diffeomorphism onto its image. Then $F|_{\varphi^{-1}(W)}$ is a diffeomorphism onto its image, so $F$ is a local diffeomorphism at $p$.
> 

> [!corollary]
> Suppose $f\colon M\to N$ is smooth. Then $f$ is a local diffeomorphism (every where) if and only if $f$ is both an immersion and a submersion.
> 

<u><b>e.g.</b></u>  The map $\varepsilon \colon \R \to S^{1}$, $t\mapsto e^{2\pi it}$ is a local diffeomorphism, however it is not a global diffeomorphism because it is not injective. Similarly the quotient $\varepsilon^{n} \colon \R^{n} \to T^{n}$ is a local diffeomorphism because it is a product of local diffeomorphisms.

## Local Behaviour of Smooth Maps

> [!theorem] Constant Rank Theorem
> Let $F\colon M\to N$ be a smooth map between smooth manifolds of dimensions $m$ and $n$, respectively. Suppose $F$ has constant rank $k$ in an open neighborhood of $p\in M$. Then there exist smooth charts $(U,\varphi)$ centered at $p$ and $(V,\psi)$ centered at $F(p)$, with $F(U)\subseteq V$, such that the coordinate representation $\widehat F=\psi\circ F\circ\varphi^{-1}$ takes the form $$\widehat F(x_1,\ldots,x_m) =(x_1,\ldots,x_k,0,\ldots,0).$$

> [!proof]
> Since $\d_{p}F$ has rank $k$, after suitable rearranging and scaling of the coordinates (i.e., Gaussian elimination), we may assume that $\d_{p}\widehat{F}$ has the following block form: $$\d_{p}\widehat{F}= \left(\begin{array}{c|c}I_{k} & 0_{k,m-k} \\\hline 0_{n-k,k} & 0_{n-k,m-k} \end{array}\right).$$Our goal is to find local diffeomorphisms $H$ and $G$ such that $G^{-1}\circ\widehat F\circ H^{-1}(x,y)=(x,0)$, that is, the following diagram commutes:
> <img src="https://raw.githubusercontent.com/yiran-frank-mao/image_repo/master/Obsidian/constant_rank_theorem.svg" style="width:40%;"/>
> Once we have found such $H$ and $G$, the new charts $H\circ \varphi$ and $G^{-1}\circ \psi$ will satisfy the conclusion of the theorem.
> We identify $\R^{m}= \R^{k} \times \R^{m-k}$ and $\R^{n}=\R^{k}\times \R^{n-k}$, and write $\widehat{F}=(\widehat{F}_{1}, \widehat{F}_{2})$ for $\widehat{F}_{1}\colon \widehat{U}\to \R^{k}$ and $\widehat{F}_{2}\colon \widehat{U}\to \R^{n-k}$ as its component functions. Define $H\colon \widehat{U}\to \R^{m}$ by $H(x,y):=(\widehat{F}_{1}(x,y),y)$. Then, $\d_{\varphi(p)}H=\left(\begin{array}{c|c}I_{k} & 0_{k,m-k} \\\hline 0_{m-k,k} & I_{m-k} \end{array}\right)$ by definition of the Jacobian matrix, so $\d_{\varphi(p)}H$ is invertible and by the [[Smooth Maps#^01294b|inverse function theorem]], $H$ is a local diffeomorphism about $\varphi(p)$. Let $\widehat{U}'\subset \widehat{U}$ be an open neighborhood of $\varphi(p)$ such that $H|_{\widehat{U}'}$ is a diffeomorphism onto its image. Let $\widehat{F}'=\widehat{F}\circ H^{-1}\colon \widehat{U}'\to\widehat{V}$, then if $(a,b)=H^{-1}(x,y)$, we have $$\widehat{F}'(x,y)=\widehat{F}\circ H^{-1}(x,y)=\widehat{F}(a,b)=(\widehat{F}_{1}(a,b), \widehat{F}_{2}(a,b))=(x,\widehat{F}_{2}(a,b))=(x,\widehat{F}_{2}\circ H^{-1}(x,y)).$$So $\widehat{F}'=(\pi,\widehat{F}_{2}\circ H^{-1})\newcommand{\pddf}[2]{\frac{\partial#1}{\partial#2}}$, and it has Jacobian matrix $$\d_{\varphi(p)}\widehat{F}'= \left(\begin{array}{c} \d_{\varphi(p)}\pi \\\hline \d_{\varphi(p)}(\widehat{F}_{2}\circ H^{-1}) \end{array}\right)=\left(\begin{array}{c|c}I_{k} & 0_{k,m-k} \\\hline \pddf{(\widehat{F}_{2}\circ H^{-1})}{x} & \pddf{(\widehat{F}_{2}\circ H^{-1})}{y} \end{array}\right).$$By elementary row operations, we can see that this matrix has the same rank as $\left(\begin{array}{c|c}I_{k} & 0_{k,m-k} \\\hline 0_{n-k,k} & \pddf{(\widehat{F}_{2}\circ H^{-1})}{y} \end{array}\right)$^[This is because the left upper block is just identity, so we can always substract the last $n-k$ rows by a linear combination of the first $k$ rows to get the left lower block to be zero.]. Note that $H$ is a local diffeomorphism, so the rank of $\widehat{F}'$ has to be the same as the rank of $\widehat{F}$, which is $k$. Hence, the lower right block $\pddf{(\widehat{F}_{2}\circ H^{-1})}{y}$ has to be zero. So by shrinking the domain to a connected domain^[If the differential of a smooth map is zero, it is constant on connected components], we conclude that $\widehat{F}_{2}\circ H^{-1}$ is independent of $y$, and hence one can write $\widehat{F}'(x,y)=(x,g(x))$ for $g(x)=\widehat{F}_{2}\circ H^{-1}(x,0)$. In particular, $\widehat{F}'$ factors through the projection $\pi$: $\widehat{F}'=\widehat{F}''\circ \pi$. 
> Finally, let us build the new chart of the codomain. Define $G\colon \R^{n} \to \widehat{V}$ by $G(x,z)=(x, g(x)+z)$ for any $x\in \R^{k}$ and $z\in\R^{n-k}$. Then its Jacobian is $\d_{(x,z)}G=\left(\begin{array}{c|c}I_{k} & 0_{k,n-k} \\\hline \d_{x}g & I_{n-k} \end{array}\right)$, which is invertible because it has determinant $1$. Hence $G$ is a local diffeomorphism by the inverse function theorem. Observe that $\widehat{F}'(x,y)=(x,g(x))=G(x,0)$, so $G^{-1}\circ \widehat{F} \circ H^{-1}(x,y)=(x,0)$, and the above diagram commutes. Therefore, the new charts $H\circ \varphi$ and $G^{-1}\circ \psi$ will work as desired.
> 

> [!remark]
> All the proof is essentially about the linear algebra fact that if $A\colon \R^{m}\to \R^{n}$ is a linear map of rank $k$, then there exist invertible linear maps $P\colon \R^{m}\to \R^{m}$ and $Q\colon \R^{n}\to \R^{n}$ such that $Q^{-1}AP$ is the projection $(x_{1},\dots,x_{m})\mapsto (x_{1},\dots,x_{k},0,\dots,0)$.
> 

An immediate result of the constant rank theorem is the following:

> [! corollary] Local Immersion and Submersion Theorem
> Suppose $F\colon M\to N$ is an immersion at $p\in M$, then locally, there exists charts such that its coordinate representation reads 
> $$
> \widehat{F}(x_{1},x_{2},\cdots,x_{m})=(x_{1},\cdots,x_{m},0,\cdots, 0).
> $$
> If $F$ is a submersion at $p$, then locally, there exists charts such that its coordinate representation reads 
> $$
> \widehat{F}(x_{1},x_{2},\cdots,x_{m})=(x_{1},\cdots,x_{n}).
> $$
> More generally, every constant-rank smooth map locally factors as a submersion followed by a smooth embedding. ^concept-cf11797a0d9b
