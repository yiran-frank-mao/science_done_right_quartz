> [!definition] Diffeomorphism on $\R^{n}$
> If $U$ and $V$ are open sets in $\R^{n}$, we say that $\newcommand{\D}{\mathrm{D}}f\colon U\to V$ is a $C^{k}$ diffeomorphism if $f$ is a bijection and both $f$ and $f^{-1}$ are $C^{k}$ differentiable.

> [!definition] Local Diffeomorphism on $\R^{n}$
> A map $f\colon U \to \R^{n}$ where $U\subset \R^{n}$ is a local $C^{k}$ diffeomorphism about $x$ if there exists an open neighbourhood $V$ of $x$ such that $f|_{V}$ is a $C^{k}$ diffeomorphism onto its image. ^2d0ba0

> [!remark]
> If we do not specify $k$, it is infinitely times differentiable (smooth) by default. General definitions of diffeomorphism and local diffeomorphism are given [[Smooth Maps#^39ce42|here]].

> [!theorem] Classical Inverse Function Theorem
> If $f$ is a continuously differentiable function from an open subset $A$ of $\R^{n}$ into $\R^{n}$, and the the Jacobian matrix of $f$ at $a$, denoted $J_{f}(a)$, is invertible, then there exist open neighborhoods $U\subset A$ of $a$ and $V$ of $b=f(a)$ such that $f(U)=V$ and $f\colon U\to V$ has a continuously differentiable inverse. ^d575f6

Without loss of generality, we can assume $a=0\in A$.

Let $h(x)=x-f(x)$ for $x\in A$. Then $J_{h}(0)=I_{n}-I_{n}=0$. Note that the matrix entries of $J_{f}(x)$ are continuous functions of $x$, so there exists some $\delta>0$ such that $B_{\delta}(0)\subset A$ and for all $y\in \overline{B_{\delta}(0)}$, we have $|\det J_{f}(y)|<\frac{1}{2}$

Let $J_{f}(a)$ denote the Jacobian matrix of $f$ at $a$, and let $J_{f}(a)^{-1}$ denote its inverse. 


> [!theorem] Implicit Function Theorem
> A map $f\colon U\subset \R^{n+k}\times \R^{n}$ be a smooth map. And $x_{0} = (y_{0},z_{0}) ∈U$ such that the first n columns of $\D f |_{x}$ are linearly independent. Then there exists a neighbourhood  

## References
[Wikipedia, Inverse Function Theorem](https://en.wikipedia.org/wiki/Inverse_function_theorem)
[John M. Lee, 2012, Introduction to Smooth Manifolds](https://link.springer.com/10.1007/978-1-4419-9982-5) 

