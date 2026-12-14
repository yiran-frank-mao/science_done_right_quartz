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

> [!definition] Regular Space
> A topological space $X$ is *regular* if for any closed set $A\subset X$ and a point $x\in X\setminus A$, there exist disjoint open sets $U,V\subset X$ such that $x\in U$ and $A\subset V$. ^concept-0e3f4
> 


## Normal Space $(T_{4})$

> [!definition] Normal Space
> A topological space is *normal* if for any two disjoint closed sets $A,B\subset X$, there exist disjoint open sets $U,V\subset X$ such that $A\subset U$ and $B\subset V$. ^concept-e6c260ed89a6
> 

> [!proposition]
> A topological space $X$ is normal if and only if for any open neighbourhood $U$ of a closed set $A$, there exists an open neighbourhood $V$ of $A$ such that $\overline{V}\subset U$.
> 

> [!proof]
> Suppose $X$ is normal, and $A\subset X$ is a closed set, $U$ is an open neighbourhood of $A$. Then $X\setminus U$ is also a closed set, by normality, there exist disjoint open sets $V$ and $W$ such that $A\subset V$ and $X\setminus U\subset W$, in particular, $V\subset X\setminus W$. Then $\overline{V}\subset \overline{X\setminus W}=X\setminus W\subset U$.
> Conversely, suppose $A,B\subset X$ are disjoint closed sets, then $X\setminus B$ is an open neighbourhood of $A$, so there exists an open neighbourhood $U$ of $A$ such that $\overline{U}\subset X\setminus B$, in particular, $U\cap B=\emptyset$. Similarly, there exists an open neighbourhood $V$ of $B$ such that $\overline{V}\subset X\setminus \overline{U}$, then $U$ and $V$ are disjoint open sets containing $A$ and $B$ respectively.

> [!corollary] Shrinking Lemma
> Let $X$ be a [[Mathematics/Topology/General Topology/Separation and Hausdorff Spaces#^concept-e6c260ed89a6|normal space]]. Then every indexed locally finite open cover $\{U_{\alpha}\}_{\alpha\in A}$ admits a locally finite open cover (of the same index set) $\{V_\alpha\}_{\alpha\in A}$ such that $\overline{V_{\alpha}}\subset U_{\alpha}$.
> 


> [!proposition]
> [[Mathematics/Topology/General Topology/Compactness of Topological Space#^concept-0e2c3a1243de|Paracompact]] [[Mathematics/Topology/General Topology/Separation and Hausdorff Spaces#^f7bcc8|Hausdorff]] spaces are [[Mathematics/Topology/General Topology/Separation and Hausdorff Spaces#^concept-e6c260ed89a6|normal]]. In particular, all compact Hausdorff spaces are normal.
> 

> [!proof]
> Suppose $X$ is paracompact Hausdorff. We first prove that $X$ is regular. Let $A$ be a closed set, and $\{x_{0}\}$ be a singleton set with $x_{0}\notin A$. For each $a\in A$, by Hausdorffness, we can pick open neighbourhoods $U_{a}$ of $a$ so that $x_{0}\notin \overline{U_{a}}$, then $\{X\setminus A\}\cup\{U_{a}\mid a\in A\}$ covers $X$. Since $X$ is paracompact, this cover has a locally finite refinement, say $\{W_{i}\}_{i\in I}$. We can throw out all the $W_{i}$'s that are contained in $X\setminus A$, and get a locally finite cover of $A$, say $\{W_{i}\}_{i\in J}$. Let $W:=\bigcup_{i\in J} W_{i}$. Note that $\overline{W_{i}}\subset \overline{U_{a}}$ for some $a$ for all $i\in J$, so $x_{0}\notin \overline{W_{i}}$ for all $i\in J$, thus $x_{0}\notin \overline{W}=\bigcup_{i\in J}\overline{W_{i}}$^[By local finiteness, the closure of the union is the union of closure.]. Thus, $W$ is a open neighbourhood of $A$ that is disjoint from the open neighbourhood $X\setminus \overline{W}$ of $x_{0}$, so $X$ is regular. 
> Now, if $A,B\subset X$ are general disjoint closed sets, we can simply apply the same argument to each point $b\in B$ and the closed set $A$ using regularity.

> [!lemma] Urysohn's Lemma
> A topological space $X$ is normal if and only if for any two disjoint closed sets $A,B\subset X$, there exists a continuous function $f\colon X\to [0,1]$ such that $f(A)=\{0\}$ and $f(B)=\{1\}$. ^d8e2c

> [!corollary] Bump Functions
> Suppose $X$ is a normal space, and $A\subset X$ is closed. Then for any open neighborhood $U$ of $A$, there exists a continuous function $f\colon X\to \R$ such that $f(A)=\{1\}$ and $\newcommand{\supp}{\operatorname{supp}}\supp f \subset U$.

> [!proof]
> Since $X$ is normal, we can choose an open set $V$ such that $A\subset V\subset \overline{V}\subset U$. By Urysohn's lemma, there exists a continuous function $f\colon X\to [0,1]$ such that $f(A)=\{1\}$ and $f(X\setminus V)=\{0\}$. Then $\{x\in X \mid f(x)\neq 0\}\subset V$, so $\supp f \subset \overline{V}\subset U$.
> 

### Continuous Partition of Unity

> [!definition] Partition of Unity
> Suppose $\mathcal{A} = \{U_{\alpha}\}_{\alpha \in A}$ is an open cover of $X$. A *(continuous) partition of unity* subordinate to the cover $\mathcal{A}$ is a collection of continuous functions $\{\rho_{\alpha}\colon X\to \R\}_{\alpha \in A}$ satisfying:
> 
> 1. For every $x \in X$ and every $\alpha \in A$, $0 \leq \rho_{\alpha}(x) \leq 1$;
> 2. The support $\operatorname{supp}(\rho_{\alpha}) = \overline{\{x \in X : \rho_{\alpha}(x) \neq 0\}}$ is contained in $U_{\alpha}$ for each $\alpha \in A$;
> 3. The set of supports $\{\operatorname{supp}(\rho_{\alpha}) : \alpha \in A\}$ is locally finite;
> 4. For each $x \in X$, $\sum_{\alpha \in A} \rho_{\alpha}(x) = 1$.
> 

^concept-bdf17b96d672

> [!lemma]
> Suppose $X$ is a topological space. Then $X$ is paracompact and normal, iff any indexed open cover $\{U_{\alpha}\}_{\alpha\in A}$ admits a locally finite open refinement $\{V_{\alpha}\}_{\alpha\in A}$, indexed by the same set $A$, such that $\overline{V_{\alpha}}\subset U_{\alpha}$ for all $\alpha\in A$.
> 

> [!proof]
> Suppose $X$ is paracompact and normal. Then there exists a locally finite open refinement $\{W_{\beta}\}_{\beta\in B}$ of $\{U_{\alpha}\}_{\alpha\in A}$, together with an index function $f\colon B \to A$ so that $W_{\beta}\subset U_{f(\beta)}$. By normality and the shrinking lemma, there exists an open cover $\{Z_{\beta}\}_{\beta\in B}$ such that $\overline{Z_{\beta}}\subset W_{\beta}$ for all $\beta\in B$. Let $V_{\alpha}=\bigcup_{\beta\in f^{-1}(\alpha)} Z_{\beta}$, then $\overline{V_{\alpha}}=\overline{\bigcup_{\beta\in f^{-1}(\alpha)} Z_{\beta}}=\bigcup_{\beta\in f^{-1}(\alpha)} \overline{Z_{\beta}}\subset \bigcup_{\beta\in f^{-1}(\alpha)} W_{\beta} \subset U_{\alpha}$. 
> Conversely, paracompactness follows immediately from the assumption. To establish normality, let $S$, $Y$ be disjoint closed sets in $X$. Consider the open cover $\{U_{1},U_{2}\}$ where $U_{1}=X\setminus S$ and $U_{2}=X\setminus Y$. By assumption, there exists a locally finite open refinement $\{V_{1},V_{2}\}$ of $\{U_{1},U_{2}\}$ such that $\overline{V_{1}}\subset U_{1}$ and $\overline{V_{2}}\subset U_{2}$. Then $X\setminus \overline{V_{1}}$ and $X\setminus \overline{V_{2}}$ are disjoint open sets containing $S$ and $Y$ respectively, so $X$ is normal.

> [!theorem]
> Let $X$ be paracompact Hausdorff space and $\mathcal{A} = \{U_{\alpha}\}_{\alpha \in A}$ an indexed open cover. Then there exists a continuous partition of unity subordinate to the cover $\mathcal{A}$.
> 