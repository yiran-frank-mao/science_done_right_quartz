---
created: 2025-09-25
updated: 2026-12-06
---
The $T_{n}$​ hierarchy is a way of classifying separation axioms in topology. They describe how well points and sets can be distinguished by open sets.

## Kolmogorov Space $(T_{0})$

> [!definition] Kolmogorov Space
> A [[Topological Spaces#^concept-39ce12df888c|topological space]] is called a *Kolmogorov space* or *$T_{0}$-space* if for any two distinct points in the space, there exists an open set that contains one of the points but not the other.

## Fréchet Space $(T_{1})$

> [!definition] $T_{1}$ Space
> A [[Topological Spaces#^concept-39ce12df888c|topological space]] is called *Fréchet* or *$T_{1}$-space* if for any two distinct points $x$, $y$ in the space, there exists open sets $U$, $V$ respectively such that $$x\in U, x\notin V, y\in V, y\notin U.$$

> [!theorem]
> The followings are equivalent:
> - A [[Mathematics/Topology/General Topology/Topological Spaces#^concept-39ce12df888c|topological space]] $X$ is $T_{1}$;
> - Every singleton set $\{x\}$ is closed for all $x\in X$;
> - For $A\subset X$, the intersection of all open sets containing $A$, is $A$.
>  

> [!proof]
> If $X$ is $T_{1}$, for any singleton set $\{x\}$, there are no [[Closure, Interior and Boundary#^11cf9f|limit points]], so the closure of $\{x\}$ is $\{x\}$, which is closed; Now assume every singleton set is closed, then for any point $y$ in the intersection of all open sets containing $A$, if $y\notin A$, since $\{y\}$ is closed, $X\setminus\{y\}$ is an open set containing $A$, but $y\notin X\setminus\{y\}$ which is a contradiction; Lastly, suppose the intersection of all open sets containing $A$ is $A$, and $x$, $y$ are two distinct points, then $X\setminus\{y\}$ and $X\setminus\{x\}$ serve as open sets containing $x$ and $y$ respectively, but not the other.
> 

## Hausdorff Space $(T_{2})$

>[!definition] Hausdorff Space
> A topological space $X$ is called *Hausdorff* or $T_{2}$ if for any $x , y ∈ X$ with $x \neq y$ there exist [[Closure, Interior and Boundary#^eda962|open neighborhoods]] $U$ of $x$ and $V$ of $y$ such that $U ∩V = \emptyset$. ^f7bcc8

<u><b>e.g.</b></u>  It is clear that all metric spaces are Hausdorff. In fact, most of the spaces we will encounter is Hausdorff.

> [!proposition]
> Let $X$ be a Hausdorff space and $A\subset X$. A point $x∈X$ is a limit point of $A$ if and only if any neighborhood $U$ of $x$ contains infinitely many points of $A$.

>[!proposition] 
> In Hausdorff spaces, [[Closure, Interior and Boundary#^72dffe|limits]] of sequences are unique if they exist.

> [!proof]
> Assume a sequence $(x_{n})$ in a Hausdorff space has two distinct limits $x$ and $y$. Then there exist neighborhoods $U$ of $x$ and $V$ of $y$ such that $U \cap V = \emptyset$. However, since $x_{n} \to x$ and $x_{n} \to y$ , there exists an integer $N$ such that $x_{n} ∈ U$ and $x_{n} ∈V$ for $n≥N$. Thus $U\cap V \neq \emptyset$, which is a contradiction.
> 

> [!lemma] Super Hausdorff Lemma
> A [[Mathematics/Topology/General Topology/Topological Spaces#^concept-39ce12df888c|topological space]] $X$ is [[Mathematics/Topology/General Topology/Separation and Hausdorff Spaces#^f7bcc8|Hausdorff]] if and only if for any disjoint [[Mathematics/Topology/General Topology/Compactness of Topological Space#^da2511|compact]] sets $K_{1},K_{2}\subset X$, there are disjoint open sets $U_{1},U_{2}\subset X$ such that $K_{1}\subset U_{1}$ and $K_{2}\subset U_{2}$. ^98cd3e

> [!proof]
> $(\Leftarrow)$ direction is immediate because any singleton is compact. Conversely, suppose $X$ is Hausdorff, we first show that any compact set $K$ and singleton set $\{x\}$ can be separated by disjoint open neighborhoods. For any $y\in K$, we can pick an open neighbourhood $V_{y}$ of $y$ and an open neighborhood $U_{x}$ of $x$ such that $V_{y} \cap U_{y}=\emptyset$. Then $\{Y_{y}\}_{y\in K}$ forms an open cover of $K$, so it has a finite subcover $\{V_{y_{i}}\}_{i=1}^{n}$. Let $U:=\cap_{i=1}^{n} U_{y_{i}}$, then $U$ and $\cup_{i=1}^{n}V_{y_{i}}$ are disjoint open neighborhoods of $x$ and $K$. 
> <img src="https://raw.githubusercontent.com/yiran-frank-mao/image_repo/master/Obsidian/super_Hausdorff_lemma.svg" style="width:43%;"/>
> Now for any two disjoint compact sets $K_{1}$ and $K_{2}$, for any $x\in K_{1}$, we can find open neighborhoods $U_{x}$ of $x$ and $V_{x}$ of $K_{2}$ such that $U_{x}\cap V_{x}=\emptyset$. Then similar to the previous case, $\{U_{x}\}_{x\in K_{1}}$ forms an open cover of $K_{1}$, so it has a finite subcover $\{U_{x_{i}}\}_{i=1}^{n}$. Let $U:=\cup_{i=1}^{n} U_{x_{i}}$, then $U$ and $\cap_{i=1}^{n}V_{x_{i}}$ are disjoint open neighborhoods of $K_{1}$ and $K_{2}$.
> 

>[!proposition] 
> Every finite set in a [[Mathematics/Topology/General Topology/Separation and Hausdorff Spaces#^f7bcc8|Hausdorff space]] $X$ is [[Topological Spaces#^0849a0|closed]]. More generally, any [[Mathematics/Topology/General Topology/Compactness of Topological Space#^da2511|compact]] set in a Hausdorff space is closed. ^dd7357

> [!proof]
> It suffices to show for any $x\in X$ the set $\{x\}$ is closed. For any $z\in X\setminus \{x\}$, by the Hausdorff property we can find an open set $U_{z}$ containing $z$ but $x \notin U_{z}$. Thus $X \setminus\{x\} = \bigcup_{z∈X\setminus\{x\}} U_{z}$ and hence it is open. Consequently $\{x\}$ is closed. To show this is true for a compact set $K$, note that super Hausdorff lemma shows every $x\in K^{c}$ has an open neighborhood that is disjoint from $K$, so $K^{c}$ is open.
> 

> [!corollary]
> Any [[Mathematics/Topology/General Topology/Compactness of Topological Space#^da2511|compact]] set $K$ in a [[Metric Spaces#^concept-e26011bc6f0a|metric space]] $X$ is closed and bounded.

> [!proof]
> Any metric space is Hausdorff, so $K$ is closed. Without loss of generality, we can assume that $K$ is nonempty, so we can fix some $x\in K$. Note that the open balls $\{B_{r}(x)\}_{r\in \mathbb{N}}$ forms an open cover of $X$ (thus an open cover of $K$), so it has a finite subcover $\{B_{r_{i}}(x)\}_{i=1}^{n}$. Let $R=\max\{r_{i}\mid i=1,\dots,n\}$, then $K\subset B_{R}(x)$, so $K$ is bounded.
> 

>[!proposition] 
> Let $(X,\mathcal{T})$ be a Hausdorff space. If $\mathcal{T}^{\prime}$ is a [[Topological Spaces#^149286|finer]] topology on $X$, then $(X,\mathcal{T}^{\prime})$ is also a Hausdorff space.

> [!proof]
> Let $x,y\in X$ with $x\neq y$. Since $\mathcal{T}\subset \mathcal{T}^{\prime}$, the open sets in $\mathcal{T}$ are also open in $\mathcal{T}^{\prime}$. Thus there exist open sets $U,V\in \mathcal{T}\subset\mathcal{T}^{\prime}$ such that $x\in U$, $y\in V$ and $U\cap V=\emptyset$, that is $X$ is a Hausdorff space under $\mathcal{T}^{\prime}$.
> 

> [!theorem]
> A [[Topological Spaces#^concept-39ce12df888c|topological space]] $X$ is Hausdorff if and only if the diagonal $\Delta = \{(x,x) \mid x \in X\}$ is closed in the [[Constructions on Topological Spaces#^fbf303|product space]] $X \times X$. ^0496cf

> [!proof]
> Suppose $X$ is Hausdorff, then for every distinct $x,y\in X$, there are disjoint open neighborhoods $U$, $V$ of $x$ and $y$ respectively. Then $U\times V\subset \Delta^{c}$ is an open neighborhood of $(x,y)$, hence $X\setminus\Delta$ is open and $\Delta$ is closed. The converse is exactly the same argument in reverse.
> 

## Closed Map Lemma

> [!lemma] Closed Map Lemma
> A continuous map from a compact space to a Hausdorff space is automatically [[Continuous Maps on Topological Spaces#^cd295d|closed]]. ^concept-ba358a4796cc

> [!proof]
> Suppose $f\colon X\to Y$ is continuous with $X$ compact and $Y$ Hausdorff. Then for any closed $C\subset X$, $C$ is compact (ref. [[Compactness of Topological Space#^f5bb06|proposition]]), so $f(C)\subset Y$ is compact (ref. [[Compactness of Topological Space#^1075ec|theorem]]), thus $f(C)$ is closed by [[Separation and Hausdorff Spaces#^dd7357|the proposition]]. 
> 

> [!remark]+ Closed Map Lemma is Useful
> Knowing a map is closed is extremely useful. For closed maps, if it is surjective, then it is a quotient map; if it is injective, then it is a topological embedding; if it is bijective, then it is a homeomorphism.

<u><b>e.g.</b></u>  
- We can now easily see that the map $f\colon I \to S^{1}$ such that $t\mapsto e^{2\pi i t}$ is a [[Mathematics/Topology/General Topology/Constructions on Topological Spaces#^d57887|quotient map]] because $I$ is compact and $S^{1}$ is Hausdorff. More generally, the map $q\colon \R^{n} \to \R^{n}/\mathbb{Z}^{n} \cong T^{n}$ is a quotient map. Without the closed map lemma, it would be hard to check whether it is a quotient map because $I^{n}=[0,1]^{n}\subset \R^{n}$ is not saturated.

## Regular Space $(T_{3})$


## Normal Space $(T_{4})$

> [!lemma] Urysohn's Lemma
> A topological space $X$ is normal if and only if for any two disjoint closed sets $A,B\subset X$, there exists a continuous function $f\colon X\to [0,1]$ such that $f(A)=\{0\}$ and $f(B)=\{1\}$. ^d8e2c

> [!corollary] Bump Functions
> Suppose $X$ is a normal Hausdorff space, and $A\subset X$ is closed. Then for any open neighborhood $U$ of $A$, there exists a continuous function $f\colon X\to \R$ such that $f(A)=\{1\}$ and $\supp f \subset U$.

*Proof*

<u><b>e.g.</b></u>  If $0 < r_1 < r_2$, then there exists $H_{r_1, r_2} \in C^{\infty}(\mathbb{R}^n)$ such that  
> - $H(x) = 1$ for $x \in \overline{B_{r_1}(0)}$,  
> - $0 < H(x) < 1$ for $x \in B_{r_2}(0) \setminus B_{r_1}(0)$, and  
> - $H(x) = 0$ for $x \notin B_{r_2}(0)$.
>  

*Proof*  Let $f\colon \R\to \R$ satisfy $$f(t)=\begin{cases}e^{-1/t}, \quad & t>0, \\ 0, \quad & t\leq 0.\end{cases}$$Then the function $H\colon \R^{n} \to \R$ such that $$H(x):=\frac{f(r_{2}-|x|)}{f(r_{2}-|x|)+f(|x|-r_{1})}$$will do the job. $\square$

> [!definition] Continuous Partition of Unity
> Suppose $\mathcal{A} = \{U_{\alpha}\}_{\alpha \in A}$ is an open cover of $X$. A *(continuous) partition of unity* subordinate to the cover $\mathcal{A}$ is a collection of continuous functions $\{\rho_{\alpha}\colon X\to \R\}_{\alpha \in A}$ satisfying:
> 
> 1. For every $x \in X$ and every $\alpha \in A$, $0 \leq \rho_{\alpha}(x) \leq 1$;
> 2. The support $\operatorname{supp}(\rho_{\alpha}) = \{x \in X : \rho_{\alpha}(x) \neq 0\}$ is contained in $U_{\alpha}$ for each $\alpha \in A$;
> 3. The set of supports $\{\operatorname{supp}(\rho_{\alpha}) : \alpha \in A\}$ is locally finite;
> 4. For each $x \in X$, $\sum_{\alpha \in A} \rho_{\alpha}(x) = 1$.
> 

> [!theorem]
> Let $X$ be paracompact Hausdorff space and $\mathcal{A} = \{U_{\alpha}\}_{\alpha \in A}$ an indexed open cover. Then there exists a continuous partition of unity subordinate to the cover $\mathcal{A}$.
> 

*Proof*  