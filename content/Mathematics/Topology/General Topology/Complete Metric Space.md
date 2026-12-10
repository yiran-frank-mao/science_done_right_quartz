---
created: 2024-04-25
updated: 2026-12-06
---
## Cauchy Sequence

>[!definition] Cauchy Sequence
Let $(X,d)$ be a [[Metric Spaces#^concept-e26011bc6f0a|metric space]]. A sequence $(x_{n})$ in $X$ is called a *Cauchy sequence* if for any $ε > 0$ there exists $N$ such that $d(x_{n},x_{m}) < ε$ for all $n,m > N$. ^179eeb

>[!theorem]
>[[Sequence and Convergence#^f71e2a|Convergent sequences]] in metric spaces are Cauchy sequences. ^ad57d2

*Proof*  Suppose $(x_{n})$ is convergent with $x_{n} → x$. Then for any $ε > 0$, there exists $N$ such that $d(x_{n},x) < ε/2$ for all $n > N$. Therefore, for all $n,m > N$, we have $$d(x_{n},x_{m})\leq d(x_{n},x)+d(x,x_{m})<ε/2+ε/2=ε$$Thus $(x_{n})$ is a Cauchy sequence. $\square$

>[!proposition]
> Cauchy sequences in metric spaces are bounded.

*Proof*  Let $(x_{n})$ be a Cauchy sequence. Then there exists $N$ such that $d(x_{n},x_{N})<1$ for all $n≥N$. Let $$R=\max\left\{d(x_1,x_N),\cdots,d(x_{N-1},x_N)\right\}+1$$Then $d(x_{n},x_{N}) < R$ for all n. Therefore $x_{n} ∈ B_{R}(x_{N})$ for all $n$, i.e. $(x_{n})$ is bounded. $\square$

>[!proposition]
> Let $(X,d)$ be a [[Metric Spaces#^concept-e26011bc6f0a|metric space]] and let $(x_{n})$ be a [[Complete Metric Space#^179eeb|Cauchy sequence]] in $X$. If $(x_{n})$ has a convergent subsequence, then $(x_{n})$ is convergent. ^80b2f4

*Proof*  Let $(x_{n})$ be a Cauchy sequence and let $(x_{n_k})$ be a convergent subsequence of $(x_{n})$ with $x_{n_k} → x$. We have $$d(x_n,x)\leq d(x_n,x_{n_k})+d(x_{n_k},x)\leq\sup_{m\geq n}d(x_n,x_m)+d(x_{n_k},x)$$for sufficiently large $k$. By taking $k → ∞$ and using $d(x_{n_k} ,x) → 0$, we obtain $$d(x_n,x)\leq\sup_{m\geq n}d(x_n,x_m)$$Since $(x_{n})$ is Cauchy, the right hand side goes to $0$ as $n → ∞$. Therefore $d(x_{n},x)→0$ as $n→∞$, that is $x_{n} →x$. $\square$

>[!theorem]
> Every Cauchy sequence in $\R^{k}$ is convergent.

*Proof*  Let $(x_{n})$ be a Cauchy sequence in $\R^{k}$. Then $(x_{n})$ is bounded. Thus, it follows from [[Sequence and Convergence#^75364e|Bolzano-Weierstrass theorem]] that $(x_{n})$ has a convergent subsequence. Consequently, by invoking [[Complete Metric Space#^80b2f4|previous theorem]], $(x_{n})$ is convergent.

## Completeness

>[!definition] Complete Metric Space
> A [[Mathematics/Topology/General Topology/Metric Spaces#^concept-e26011bc6f0a|metric space]] $(X,d)$ is called *complete* if every Cauchy sequence in $X$ is convergent. ^concept-08babb55cabd

<u><b>e.g.</b></u> 
- $\R^{k}$ with the standard Euclidean metric is complete.
- $(0,1)$ with the induced Euclidean metric is not complete.
- $C[−1,1]$ is complete under the metric $$d_\infty(f,g)=\max_{x\in[-1,1]}|f(x)-g(x)|.$$
 

>[!proposition]
>Let $(X,d)$ be a complete metric space and $S ⊂ X$. Then $(S,d)$ is complete iff $S$ is closed in $X$.

*Proof*  Let $(x_{n})$ be a sequence in $S$ with $x_{n} →x ∈X$. Then $(x_{n})$ is a Cauchy sequence in $X$ and hence is a Cauchy sequence in $S$. Since $S$ is complete, $x_{n} → \tilde{x}$ for some $\tilde{x}\in S$. By uniqueness of limit, we have $x=\tilde{x}$ and thus $x ∈ S$ . This shows that $S$ is closed by [[Sequence and Convergence#^7f5b74|corollary]]. Conversely, let $(x_{n})$ be a Cauchy sequence in $(S,d)$. Then $(x_{n})$ is also a Cauchy sequence in $(X,d)$. Since $(X,d)$ is complete, $x_{n} → x$ for some $x ∈ X$. Since $S$ is closed, $x ∈ S$. Therefore $(S,d)$ is complete. $\square$

>[!theorem] Universal Property of Completion
>Every metric space $(X,d)$ has a unique completion, i.e. there exists a complete metric space $(\tilde{X},\tilde{d})$ and an injection $f \colon X \to \tilde{X}$ such that $$d(x,y)=d(f(x),f(y)),\quad \forall x,y\in X$$and $\overline{f(X)}=\tilde{X}$.

## Contraction Mapping Theorem

>[!definition] Fixed Point
> Let $(X,d)$ be a metric space and $f \colon X \to X$ a map. A point $x \in X$ is called a *fixed point* of $f$ if $f(x)=x$.

>[!definition] Contraction
> Let $(X,d)$ be a metric space and $f \colon X \to X$ a map. $f$ is called a *contraction* if there exists $q ∈ (0, 1)$ such that $$d(f(x),f(y))\leq qd(x,y),\quad\forall x,y\in X$$where $q$ is called the *contraction rate* of $f$.

>[!theorem] Contraction Mapping Theorem
> Let $(X,d)$ be a nonempty complete metric space. If $f \colon X \to X$ is a contraction, then it has a unique fixed point.
> 

> [!proof]
> Uniqueness is immediate: if $x$ and $y$ are both fixed points of $f$, the contraction property implies $d(x,y)=d(f(x),f(y))\leq q d(x,y)$, which is possible only if $d(x,y)=0$, i.e., $x=y$. To show existence, we define a sequence $(x_{n})_{n=1}^{\infty}$ recursively by first picking some $x_{0}\in X$, and then let $x_{n+1}:=f(x_{n})$. Note that for any $n>0$, we have $d(x_{n+1}, x_{n})=d(f(x_{n}), f(x_{n-1}))\leq qd(x_{n},x_{n-1})$, which implies by induction that $$d(x_{n+1}, x_{n})\leq q^{n}d(x_{1},x_{0}).$$Now for any $m>n>N$, we have $$\begin{aligned}d(x_{m},x_{n})&\leq d(x_{m},x_{m-1})+d(x_{m-1},x_{m-2})+\cdots+d(x_{n+1},x_{n})\\&\leq (q^{m-1}+q^{m-2}+\cdots+q^{n})d(x_{1},x_{0})\\&\leq q^{m-1} \frac{1-q^{m-n}}{1-q}d(x_{1},x_{0})\\&\leq \frac{q^{N}}{1-q}d(x_{1},x_{0}).\end{aligned}$$So we can make $d(x_{m},x_{n})$ arbitrarily small by taking $N$ sufficiently large. Therefore, $(x_{n})$ is a Cauchy sequence, and hence convergent to some point $x\in X$. By continuity of $f$, we have $$f(x)=f(\lim_{n\to\infty} x_n)=\lim_{n\to\infty} f(x_n)=\lim_{n\to\infty} x_{n+1}=x,$$which shows that $x$ is a fixed point of $f$.
> 

## Quotient of Complete Metric Spaces

> [!proposition]
> Suppose $(X,d)$ is a complete metric space and $A\subset X$ is a compact subspace. Then the [[Constructions on Topological Spaces#^d57887|topological quotient]] $X/A$ is metrizable, and complete under the metric $$d_{X/A}([x],[y])=\min\{d(x,y), d(x,A)+d(y,A)\}.$$
> 

*Proof*  We first show that $d_{X/A}$ is a well-defined metric on $X/A$. For $x,x'\in A$ and $y,y'\in A$, we have $d_{X/A}([x],[y])=\min\{d(x,y), d(x,A)+d(y,A)\}=\min\{0, 0\}=0$ and $d_{X/A}([x'],[y'])=\min\{0,0\}=0$. Therefore, $d_{X/A}([x],[y])=d_{X/A}([x'],[y'])$, which shows that the metric is well-defined. The other properties of a metric (non-negativity, symmetry, and triangle inequality) can be verified similarly. 
Now we show that the topology induced by this metric coincides with the quotient topology by showing that $q(B_{r}(x_{0}))=B_{r}(q(x_{0}))$ for all $x_{0}\in X$. 