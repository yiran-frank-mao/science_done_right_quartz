---
created: 2025-04-13
updated: 2026-12-06
---
In this section, we develop bump functions and partitions of unity, which are tools for patching together local smooth objects into global ones.

> [!lemma]  
> If $0 < r_{1} < r_{2}$, then there exists a smooth function $h_{r_1, r_2} \in C^{\infty}(\mathbb{R}^n)$ such that  
> - $h(x) = 1$ for $x \in \overline{B_{r_1}(0)}$,  
> - $0 < h(x) < 1$ for $x \in B_{r_2}(0) \setminus B_{r_1}(0)$, and  
> - $h(x) = 0$ for $x \notin B_{r_2}(0)$.
>  

> [!proof]
> Let $f\colon \R\to \R$ satisfy $$f(t)=\begin{cases}e^{-1/t}, \quad & t>0, \\ 0, \quad & t\leq 0.\end{cases}$$Then the function $h\colon \R^{n} \to \R$ such that $H(x):=\frac{f(r_{2}-|x|)}{f(r_{2}-|x|)+f(|x|-r_{1})}$ will do the job.
> 

> [!theorem]  
> Let $M$ be a smooth manifold and $\{U_{i}\}_{i\in I}$ an indexed open cover. Then there exists a (smooth) [[Mathematics/Topology/General Topology/Separation and Hausdorff Spaces#^concept-bdf17b96d672|partition of unity]] $\{\rho_{i}\}_{i\in I}$ subordinate to $\{U_{i}\}_{i\in I}$ such that $\rho_{i}\colon M\to \R$ is [[Mathematics/Geometry/Differential Geometry/Smooth Maps#^4fb5f6|smooth]].
> 

## Applications of Partitions of Unity

> [!corollary] Smooth Bump Functions
> Let $M$ be a smooth manifold. For any closed subset $A\subseteq M$ and any open subset $U$ containing $A$, there exists a smooth bump function for $A$ supported in $U$. That is, a smooth function $\rho\colon M\to \R$ such that $\rho(x)=1$ for $x\in A$ and $\newcommand{\supp}{\operatorname{supp}}\supp \rho \subset U$.

> [!proof]
> Let $U_{0}=U$, $U_{1}=M\setminus A$, and $\mathcal{A}=\{U_{0},U_{1}\}$. Then we can find a partition of unity $\{\rho_{0},\rho_{1}\}$ subordinate to $\mathcal{A}$. Since $\rho_{1}(x)=0$ for $x\in A$, we have that $\rho_{0}(x)=1$ for $x\in A$. Moreover, the support of $\rho_{0}$ is contained in $U_{0}=U$.
> 

> [!proposition]
> Smooth functions on a closed submanifold are restrictions. That is, if $N$ is a closed $k$-dimensional submanifold of $M$, then for any smooth function $f\in C^{\infty}(N)$, there exists $g\in C^{\infty}(M)$ such that $g\Big|_{N}=f$.
> 

It is an important question whether an abstract manifold can always be realized as a submanifold of some Euclidean space. A simple case is when the manifold is compact. In this case, we can use the following theorem:

> [!theorem] Embedding Compact Manifolds in High Dimension
> Let $M$ be a compact manifold. Then for sufficiently large $N$ there exists a smooth embedding $F \colon M →\R^{N}$.

