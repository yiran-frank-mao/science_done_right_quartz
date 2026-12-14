In this section, we want to discuss topologies on the space of continuous maps between two topological spaces.
## Pointwise Convergence Topology

Recall that for sets $X$ and $Y$, we denote $Y^{X}=\prod_{x\in X}Y$ as the set of all maps from $X$ to $Y$. If $Y$ is a topological space, then we can consider the product topology on it:

> [!definition]  Pointwise Convergence Topology
> Suppose $Y$ is a topological space and $X$ is a set, then the [[Mathematics/Topology/General Topology/Constructions on Topological Spaces#^fbf303|product topology]] on $\prod_{x\in X} Y=Y^{X}$ is called the *pointwise convergence topology* on $Y^{X}$.
> 

The name is due to the following fact:

> [!proposition]
> In the pointwise convergence topology, a [[Countability Axioms and Nets#^ed5107|net]] $(f_{\lambda})_{\lambda\in\Lambda}$ converges to $f$ if and only if $f_{\lambda}(x) \to f(x)$ for all $x\in X$.
> 

> [!proof]
> We shall only prove the case when the net is a sequence. The proof for general nets is similar. Suppose $f_{n}\to f$ in the [[Mathematics/Topology/General Topology/Constructions on Topological Spaces#^fbf303|product topology]]. Fix any $x_{0}\in X$ and any open neighbourhood $U$ of $f(x_{0})$. Then $U\times \prod_{x\neq x_{0}} Y$ is a basic open neighbourhood of $f$ in the product topology, thus there exists $N$ such that $f_{n}\in U\times \prod_{x\neq x_{0}} Y$ for all $n>N$. This implies $f_{n}(x_{0})\in U$ for all $n>N$, thus $f_{n}(x_{0})\to f(x_{0})$. 
> Conversely, suppose $f_{n}(x)\to f(x)$ for all $x\in X$. Let $\prod_{x\in X} U_{x}$ be a basic open neighbourhood of $f$ in the product topology. Then there exists a finite subset $\{x_{1},\dots , x_{k}\}\subset X$ such that $U_{x}=Y$ for all $x\notin \{x_{1},\dots , x_{k}\}$. Since $f_{n}(x_{i})\to f(x_{i})$ for each $i=1,\dots , k$, there exists $N$ such that $f_{n}(x_i)\in U_{x_i}$ for all $i=1,\dots , k$ and all $n>N$. Therefore, we have $$f_n \in \prod_{i=1}^{k} U_{x_i} \times \prod_{x\notin \{x_1,\dots , x_k\}} Y = \prod_{x\in X} U_x$$for all $n>N$, which shows that $f_n \to f$ in the product topology.
> 

> [!remark]
> It is worth mentioning that when $X$ is a topological space, the set of continuous maps $C(X,Y)\subset Y^{X}$ is not closed in general under the pointwise convergence topology. Consider $f_{n}\colon [0,1]\to \R$ given by $f_{n}(x)=x^{1/n}$ for $n\in\mathbb{N}$. These are continuous functions, but the pointwise limit $f(x)=\lim_{n\to\infty} f_{n}(x)$ is given by $f(0)=0$ and $f(x)=1$ for $x\in (0,1]$, which is not continuous.
> 

## Compact Open Topology

> [!definition] Mapping Space
> Suppose $X$ and $Y$ are [[Topological Spaces#^concept-39ce12df888c|topological spaces]], then the set of all continuous maps from $X$ to $Y$ is denoted by $C(X,Y)$ or $\newcommand{\Map}{\mathrm{Map}}\Map(X,Y)$, can be topologized by the *compact-open topology*, whose [[Mathematics/Topology/General Topology/Topological Spaces#^02668a|subbasis]] is given by the sets 
> $$ S(K,U):=\{f \in \Map(X,Y) \mid f(K) \subset U \}, $$
> where $K\subset X$ is [[Mathematics/Topology/General Topology/Compactness of Topological Space#^da2511|compact]], and $U\subset Y$ is [[Mathematics/Topology/General Topology/Topological Spaces#^concept-39ce12df888c|open]].
> 

> [!proposition]
> When $X$ is a discrete space, $Y^{X}=C(X,Y)$, and the compact-open topology coincides with the pointwise convergence topology.
> 

> [!proof]
> If $X$ is discrete, any function $X\to Y$ is continuous, so $C(X,Y)=Y^{X}$. Moreover, any compact subset of $X$ is finite, so the subbasis of the compact-open topology consists of sets of the form $S(\{x_{1},\dots , x_{n}\}, U)$. Note that subbasic open sets of the pointwise convergence topology are of the form $S(\{x\}, U)$, and $S(\{x_{1},\dots , x_{n}\}, U)=\bigcap_{i=1}^{n} S(\{x_{i}\},U)$, so the compact-open topology coincides with the pointwise convergence topology.

One of the key features of the compact-open topology is that it plays nice with function composition:

> [!proposition]
> If $Y$ is [[Mathematics/Topology/General Topology/Compactness of Topological Space#^concept-0adb622702af|locally compact]] [[Mathematics/Topology/General Topology/Separation and Hausdorff Spaces#^f7bcc8|Hausdorff]], then the composition map 
> $$ \mu\colon C(X,Y)\times C(Y,Z) \to C(X,Z),\qquad (f,g)\mapsto g\circ f $$
> is continuous when $C(X,Y)$, $C(Y,Z)$, and $C(X,Z)$ are equipped with the compact-open topology.

> [!proof]
> It suffices to show $\mu^{-1}(S(K,U))$ is open in $C(X,Y) \times C(Y,Z)$ for any compact $K \subset X$ and open $U \subset Z$. Without loss of generality, we can assume that $U$ is nonempty. Note that, $$\mu^{-1}(S(K,U)) = \{(f,g) \mid (g\circ f)(K) \subset U\} = \{(f,g) \mid f(K) \subset g^{-1}(U)\}.$$Pick some $(f,g) \in \mu^{-1}(S(K,U))$, then $f(K) \subset g^{-1}(U)$, and $g^{-1}(U)$ is open in $Y$. Since $Y$ is locally compact Hausdorff, by the [[Compactness of Topological Space#^c41752|compact neighbourhood lemma]], for any $y\in f(K)$, there exists a precompact open neighbourhood $W_{y}$ of $y$ such that $\overline{W_{y}}\subset g^{-1}(U)$. Note that $\{W_{y}\}_{y\in f(K)}$ covers the compact set $f(K)$, so there exists a finite subcover $\{W_{y_{1}},\dots , W_{y_{n}}\}$, and we can take $W=\bigcup_{i=1}^{n} W_{y_{i}}$, which is precompact open and satisfies $\overline{W}=\bigcup_{i=1}^{n}\overline{W_{y_{i}}}\subset g^{-1}(U)$. Thus, we have $(f,g)\in S(K,W)\times S(\overline{W}, U)\subset \mu^{-1}(S(K,U))$, so $\mu^{-1}(S(K,U))$ is open in $C(X,Y) \times C(Y,Z)$.
> 

> [!corollary]
> Suppose $W,X,Y,Z$ are locally compact Hausdorff. 
> 1. If $h\colon W\to X$ and $g\colon Y\to Z$ are continuous, then $f\mapsto g\circ f \circ h$ is continuous from $C(X,Y)$ to $C(W,Z)$;
> 2. The evaluation map $\newcommand{\ev}{\operatorname{ev}}\ev\colon C(X,Y)\times X \to Y$, $(f,x)\mapsto f(x)$ is continuous.

> [!proof]
> For 1, we note that $f\mapsto g\circ f \circ h$ is the following composition: $$ C(X,Y) \xrightarrow{\cong} \{g\} \times C(X,Y) \times \{h\}\hookrightarrow C(Y,Z) \times C(X,Y)\times C(W,X) \xrightarrow{\mu\times \id} C(X,Z)\times C(W,X) \xrightarrow{\mu} C(W,Z) $$For 2, observe that $C(\{*\},X)\cong X$ by the homeomorphism $f\mapsto f(*)$, and $\ev$ is the composition $$C(X,Y)\times X \xrightarrow{\cong}C(X,Y)\times C(\{*\},X) \xrightarrow{\mu} C(\{*\},Y)\xrightarrow{\cong} Y.$$


> [!proposition]
> If $h\colon X \times Z \to Y$ is continuous, then the induced map $\tilde{h}\colon Z \to C(X,Y)$ is continuous. The converse is true if $X$ is [[Mathematics/Topology/General Topology/Compactness of Topological Space#^concept-0adb622702af|locally compact]] [[Mathematics/Topology/General Topology/Separation and Hausdorff Spaces#^f7bcc8|Hausdorff]].
> 


## Uniform and Compact Convergence Topology

When the codomain $Y$ is a metric space, there are two other topologies on $Y^{X}$ that are useful in analysis.