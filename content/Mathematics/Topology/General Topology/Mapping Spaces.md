In this section, we want to discuss topologies on the space of continuous maps between two topological spaces.

Recall that for sets, there is a natural bijection between the set of functions from a set $X$ to a set $Y$ and the Cartesian product of copies of $Y$ indexed by $X$: $$ Y^{X} \to \prod_{x\in X} Y  $$
## Pointwise Convergence Topology

> [!definition]
> Suppose $Y$ is a topological space and $X$ is a set, then the [[Mathematics/Topology/General Topology/Constructions on Topological Spaces#^fbf303|product topology]] on $\prod_{x\in X} Y$ is called the *pointwise convergence topology* on $Y^{X}$, and is denoted by $C_{p}(X,Y)$ or $\newcommand{\Map}{\mathrm{Map}}\Map_{p}(X,Y)$.
> 

The name is due to the following fact:

> [!proposition]
> In the pointwise convergence topology, a [[Countability Axioms and Nets#^ed5107|net]] $(f_{\lambda})_{\lambda\in\Lambda}$ converges to $f$ if and only if $f_{\lambda}(x) \to f(x)$ for all $x\in X$.
> 

> [!proof]
> We shall only prove the case when the net is a sequence. The proof for general nets is similar. Suppose $f_{n}\to f$ in the [[Mathematics/Topology/General Topology/Constructions on Topological Spaces#^fbf303|product topology]]. Fix any $x_{0}\in X$ and any open neighbourhood $U$ of $f(x_{0})$. Then $U\times \prod_{x\neq x_{0}} Y$ is a basic open neighbourhood of $f$ in the product topology, thus there exists $N$ such that $f_{n}\in U\times \prod_{x\neq x_{0}} Y$ for all $n>N$. This implies $f_{n}(x_{0})\in U$ for all $n>N$, thus $f_{n}(x_{0})\to f(x_{0})$. 
> Conversely, suppose $f_{n}(x)\to f(x)$ for all $x\in X$. Let $\prod_{x\in X} U_{x}$ be a basic open neighbourhood of $f$ in the product topology. Then there exists a finite subset $\{x_{1},\dots , x_{k}\}\subset X$ such that $U_{x}=Y$ for all $x\notin \{x_{1},\dots , x_{k}\}$. Since $f_{n}(x_{i})\to f(x_{i})$ for each $i=1,\dots , k$, there exists $N$ such that $f_{n}(x_i)\in U_{x_i}$ for all $i=1,\dots , k$ and all $n>N$. Therefore, we have $$f_n \in \prod_{i=1}^{k} U_{x_i} \times \prod_{x\notin \{x_1,\dots , x_k\}} Y = \prod_{x\in X} U_x$$for all $n>N$, which shows that $f_n \to f$ in the product topology.
> 

## Compact Open Topology

> [!definition] Mapping Space
> Suppose $X$ and $Y$ are [[Topological Spaces#^concept-39ce12df888c|topological spaces]], then the set of all continuous maps from $X$ to $Y$ is denoted by $C(X,Y)$ or $\newcommand{\Map}{\mathrm{Map}}\Map(X,Y)$, can be topologized by the *compact-open topology*, whose subbasis is given by the sets 
> $$ M(K,U)=\{f \in \Map(X,Y) \mid f(K) \subset U \}, $$
> where $K\subset X$ is compact, and $U\subset Y$ is open.
> 

