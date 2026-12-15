> The more symmetric $\alpha$ is, the closer it is to the base field $F$.

## Symmetric Polynomials

> [!definition] Symmetric Polynomials
> A [[Polynomial Rings#^94f75e|polynomial]] $f(x_{1},x_{2},\dots,x_{n})\in R[x_{1},\dots x_{n}]$ for some [[Ring, Field and Integral Domain#^concept-b822d04b4a4b|unital commutative ring]] $R$ is *symmetric* if it is unchanged when permuting the variables. That is, $f(x_{\sigma(1)},x_{\sigma(2)},\dots,x_{\sigma(n)})=f(x_{1},x_{2},\dots,x_{n})$ for all $\sigma\in S_{n}$. In other words, they are the fixed points of the canonical $S_{n}$-action on $R[x_{1},\cdots, x_{n}]$. The set of all symmetric polynomials in $n$ variables with coefficients in $R$ is denoted by $R[x_{1},\dots,x_{n}]^{S_{n}}$.
> The following special symmetric polynomials in $n$ variables are called *elementary*:
> $$e_{k}(x_{1},\cdots, x_{n}) = \sum_{1\leq a_{1}<a_{2}<\cdots a_{k}\leq n} x_{a_{1}}x_{a_{2}}\cdots x_{a_{k}}, \qquad k=1,\cdots, n.$$
> 

<u><b>e.g.</b></u>
- $x_{1}^{3}+x_{2}^{3}-235$, $x_{1}x_{2}x_{3}-2x_{1}x_{2}-2x_{1}x_{3}-2x_{2}x_{3}$ are symmetric;
- $x_{1}-x_{2}$, $x_{1}^4x_{2}^2+x_{3}^4x_{4}^2$ are not symmetric;
- $e_{1}(x_{1},x_{2},x_{3})=x_{1}+x_{2}+x_{3}$, $e_{2}(x_{1},x_{2},x_{3})=x_{1}x_{2}+x_{1}x_{3}+x_{2}x_{3}$, $e_{3}(x_{1},x_{2},x_{3})=x_{1}x_{2}x_{3}$.

> [!proposition]
> If a polynomial $f(x_{1},\cdots,x_{n})\in R[x_{1},\dots x_{n}]$ satisfies that every two monomials are in the same [[Group Actions#^705c54|orbit]], then $f$ is symmetric.
> 

> [!proof] Proof by Example
> Consider a monomial $x_{1}x_{2}^{3}$. The orbit of this monomial under the action of $S_{n}$ is the set $\{x_{i}x_{j}^{3}\mid i,j=1,2,\dots,n\}$. If a polynomial $f$ has all its monomials in this orbit, then it must be symmetric because permuting the variables will only rearrange the terms in $f$ but not change the overall polynomial.
> 

> [!theorem] Fundamental Theorem of Symmetric Polynomials
> Every symmetric polynomial $f(x_{1},x_{2},\dots,x_{n})\in R[x_{1},\dots x_{n}]$ with coefficients in a ring $R$ can be written in a unique way as a polynomial of elementary symmetric polynomials.
> More conceptually, this means that the $R$-algebra homomorphism 
> $$ \Phi\colon R[t_{1},\cdots, t_{n}] \to R[x_{1},\cdots, x_{n}]^{S_{n}},\qquad t_{k}\mapsto e_{k} $$ 
> is an isomorphism. In particular, $R[x_{1},\cdots, x_{n}]^{S_{n}}$ is itself a free polynomial algebra over $R$. ^fc4c03

> [!proof]
> There is nothing to show when $n =1$, because every polynomial is symmetric, and $f(x_{1})=f(e_{1}^{1})$ in that case (we abbreviate $e_{k}(x_{1},\dots, x_{n})$ with $e_{k}^{n}$). Proceeding by induction, we assume the theorem proved for symmetric polynomials in $n-1$ variables. Now given a symmetric polynomial $g(x_{1},\cdots, x_{n})$, let $\bar{g}(x_{1},\cdots, x_{n-1}):=g(x_{1},\cdots, x_{n-1},0)$, then $\bar{g}$ is symmetric in $n-1$ variables. So by the hypothesis, $\bar{g}$ can be written as a polynomial $h(e_{1}^{n-1}, \cdots,e_{n-1}^{n-1})$. Consider the difference $g(x_{1},\cdots,x_{n})-h(e_{1}^{n}, \cdots,e_{n-1}^{n})$, this is a symmetric polynomial in $n$ variables, and if we set $x_{n}=0$, we get zero. Therefore, $x_{n}$ divides this difference, and by symmetry, $x_{i}$ divides it for all $i=1,\cdots,n$. Thus, we can write $$g(x_{1},\cdots,x_{n})-h(e_{1}^{n}, \cdots,e_{n-1}^{n})=x_{1}x_{2}\cdots x_{n}k(x_{1},\cdots,x_{n})=e_{n}^{n}k(x_{1},\cdots,x_{n})$$for some symmetric polynomial $k$. Rearranging, we have $g(x_{1},\cdots,x_{n})=h(e_{1}^{n}, \cdots,e_{n-1}^{n}) + e_{n}^{n} k(x_{1},\cdots,x_{n})$. Note that $k$ has strictly lower degree than $g$, so we can perform a second induction to conclude that $k$ can be expressed as a polynomial in $e_{1}^{n},\cdots,e_{n}^{n}$. Therefore, $g$ can be expressed as a polynomial in $e_{1}^{n},\cdots,e_{n}^{n}$. The uniqueness of the expression follows from the fact that distinct monomials in the elementary symmetric polynomials necessarily have distinct leading monomials in the original variables^[The proof of uniqueness is tedious and similarly by inductions. One can refer to [the wikipedia page](https://www.wikiwand.com/en/Elementary_symmetric_polynomial) for detailed proofs].

Maybe the proof is not very clear, but the following example shows all the steps in the proof:

<u><b>e.g.</b></u>  Let $g(x_{1},x_{2},x_{3},x_{4}):=x_{1}x_{2}^{2}+x_{1}x_{3}^{2}+x_{1}x_{4}^{2}+x_{2}x_{1}^{2}+x_{2}x_{3}^{2}+x_{2}x_{4}^{2}+x_{3}x_{1}^{2}+x_{3}x_{2}^{2}+x_{3}x_{4}^{2}+x_{4}x_{1}^{2}+x_{4}x_{2}^{2}+x_{4}x_{3}^{2}$, then $\bar{g}(x_{1},x_{2},x_{3})=g(x_{1},x_{2},x_{3},0)=x_{1}x_{2}^{2}+x_{1}x_{3}^{2}+x_{2}x_{1}^{2}+x_{2}x_{3}^{2}+x_{3}x_{1}^{2}+x_{3}x_{2}^{2}$, which can be expressed as $h(e^{3}_{1},e^{3}_{2},e^{3}_{3})=e^{3}_{1}e^{3}_{2}-3e^{3}_{3}$, where $e^{3}_{1}=x_1+x_2+x_3$, $e^{3}_{2}=x_1 x_2+x_1 x_3+x_2 x_3$, and $e^{3}_{3}=x_1 x_2 x_3$. Then we have $$g(x_1,x_2,x_3,x_4)-h(e^{4}_{1},e^{4}_{2},e^{4}_{3})=k(x_1,x_2,x_3,x_4)e^{4}_4.$$Note that $g$ has degree $3$, so $k=0$, thus $g(x_{1},x_{2},x_{3},x_{4})=h(e^{4}_{1},e^{4}_{2},e^{4}_{3})=e^{4}_{1}e^{4}_{2}-3e^{4}_{3}$, we are done.

> [!lemma] Vieta's Formulas
> Suppose $u_{1},\cdots, u_{n}\in R$, we abbreviate $e_{i}(u_{1},u_{2},\cdots,u_{n})\in R$ with $e_{i}$. Then 
> $$ (x-u_{1})(x-u_{2})\cdots(x-u_{n}) = x^{n}-e_{1}x^{n-1}+e_{2}x^{n-2}+\cdots+ (-1)^{n} e_{n} $$
> as polynomials in $R[x]$.

> [!remark]
> This is very believable from what we have known about quadratic equations. For example, if $f(x)=x^{2}+a_{1}x+a_{2}$, then the roots are $\alpha_{1},\alpha_{2}$, and we have $\alpha_{1}+\alpha_{2}=-a_{1}$ and $\alpha_{1}\alpha_{2}=a_{2}$.
> 

> [!proof]
> This can be easily verified by computation and induction.
> 

> [!corollary]
> Suppose that a monic polynomial $f(x)=x^{n}+a_{1}x^{n-1}+\dots+ a_{n}$ has coefficients in a [[Ring, Field and Integral Domain#^575174|field]] $F$, and it splits completely in an extension field $K$, with roots $\alpha_{1},\dots,\alpha_{n}$. Let $g(u_{1},\dots ,u_{n})$ be a symmetric polynomial in $F[u_{1},\dots,u_{n}]$. Then $g(\alpha_{1},\dots,\alpha_{n})\in F$. 

> [!proof]
> [[Symmetric Polynomial, Splitting Fields and Normal Extensions#^fc4c03|Symmetric functions theorem]] tells that $g$ is a polynomial in the elementary symmetric functions. Say that $g(u_{1},\dots,u_{n})=\tilde{g}(e_{1}(u_{1},\cdots, u_{n}),\dots,e_{n}(u_{1},\cdots, u_{n}))$. When we evaluate at $u_{i}=\alpha_{i}$ for all $i=1,2,\dots, n$, we obtain $e_{i}(\alpha_{1},\alpha_{2},\cdots, \alpha_{n})=(-1)^{i} a_{i}$, so $g(\alpha_{1},\dots,\alpha_{n})=\tilde{g}(a_{1}, \cdots, a_{n})$ must be in $F$.
> 

## Splitting Fields

> [!definition] Splitting Field
> A *splitting field* of a polynomial $f\in F[x]$ is a field extension $K$ of $F$ such that no proper subfields of $K$ can make $f$ split completely. ^concept-12eecb935785

<u><b>e.g.</b></u>  $f(x)=x^{p}-1\in F[x]$, 





### The Isomorphism Lifting Lemma

Given a field isomorphism $\varphi\colon F\to F'$, we can naturally lift it to an isomorphism $\varphi_{*}\colon F[x] \to F'[x]$ by $$\varphi_{*}(a_{k}x^{k}+a_{k-1}x^{k-1}+\cdots+a_{0}):=\varphi(a_{k})x^{k}+\varphi(a_{k-1})x^{k-1}+\cdots+ \varphi(a_{0}).$$Armed with this new notation, we can now state the result:

> [!lemma] Isomorphism Lifting Lemma for Splitting Fields
> Suppose $f\in F[x]$ and $\varphi\colon F\to F'$ is an isomorphism of fields. Let $K$ and $K'$ be splitting fields of $f$ and $\varphi_{*}(f)$ over $F$ and $F'$ respectively. Then
> 1. $[K:F]=[K':F']=:n$;
> 2. there exists one, but at most $n$, isomorphisms $\tilde{\varphi}\colon K\to K'$ such that $\tilde{\varphi}|_{F}=\varphi$.

*Proof*  We prove by induction on $[K:F]$. The base case $[K:F]=1$ is equivalent to $K=F$, and the result is trivial. Now suppose that $[K:F]=n>1$. 


> [!corollary]
> Splitting fields are unique up to isomorphism.
> 

> [!corollary]
> Suppose $K/F$ is a finite extension. Then there exists a polynomial $f\in F[x]$ such that $K$ is the splitting field of $f$ over $F$.


> [!theorem] Splitting Field Theorem
> Suppose $K/F$ is a field extension. $K/F$ is a splitting field extension of a polynomial $f \in F[x]$ if and only if any irreducible polynomial $g\in F[x]$ has one root in $K$ implies that it splits completely in $K$.  ^232359

*Proof*  We first show the forward direction, assuming that $K/F$ is a splitting field of $f\in F[x]$. 



## Normal Extensions

> [!definition] Normal Extension
> $K/F$ is a *normal extension* if every element of $K$ has its minimal polynomial over $F$ split completely in $K[x]$. Equivalently, $K/F$ is a normal extension if and only if every irreducible $f \in F[x]$ either has no roots in $K$ or splits completely in $K$. ^edfe0b

In other words, a normal extension never contains “only some” of the roots. If it contains one root, it contains the entire root set. The two definitions are equal because if $f\in F[x]$ is irreducible and has a root $\alpha\in K$, then $f$ is a scalar multiple of the minimal polynomial of $\alpha$ over $F$ by division with remainder.

<u><b>e.g.</b></u>
- Every quadratic extension $K/F$ is normal, because the minimal polynomial of any element in $K$ is quadratic, and a quadratic polynomial either has no roots or splits completely.

Though normal extensions can be infinite, we are more interested in the finite extensions, which turn out to be just splitting fields:

> [!proposition]
> A field extension $K/F$ is finite and [[Symmetric Polynomial, Splitting Fields and Normal Extensions#^edfe0b|normal]] if and only if $K$ is the splitting field of some polynomial $f\in F[x]$.
> 

> [!proof]
> Since $K/F$ is finite, we can write $K=F(\alpha_{1},\dots,\alpha_{n})$ for some $\alpha_{1},\dots,\alpha_{n}\in K$. Let $f_{i}\in F[x]$ be the [[Mathematics/Ring Theory/Fields and Field Extensions#^concept-3d7e2d2c8120|minimal polynomial]] of $\alpha_{i}$ over $F$, and let $f=f_{1}f_{2}\cdots f_{n}$. Then since $K/F$ is normal, $f$ splits completely in $K$; $K$ is also the smallest field that contains all the roots of $f$ so it is the [[Symmetric Polynomial, Splitting Fields and Normal Extensions#^concept-12eecb935785|splitting field]] of $f$.
> Conversely, suppose $K$ is the splitting field of some polynomial $f\in F[x]$. It is clear that $K/F$ is finite. For any $\alpha\in K$, its minimal polynomial over $F$ is irreducible and has $\alpha$ as a root, so it must split completely by the [[Symmetric Polynomial, Splitting Fields and Normal Extensions#^232359|splitting field theorem]].
> 

> [!corollary] Embedding Characterization of Normal Extensions
> Suppose $K/F$ is a finite extension. Then $K/F$ is normal if and only if every $F$-morphism $\sigma\colon K\to \overline{F}$ satisfies $\sigma(K)=K$. ^40da55

> [!proof]
> Suppose $K/F$ is normal, then it is a splitting field of some polynomial $f\in F[x]$. Suppose $\alpha_{1},\cdots, \alpha_{m}$ are the roots of $f$, then we can write $K=F(\alpha_{1},\cdots, \alpha_{m})$. Note that $\sigma$ sends roots of $f$ to roots of $f$, and $\sigma$ fixes $F$, so $\sigma$ has image $K$. Conversely, if every $F$-morphism $\sigma\colon K\to \overline{F}$ has image $K$, then for any irreducible polynomial $g\in F[x]$ that has a root $\alpha\in K$, we can extend the identity map on $F$ to an $F$-morphism $\sigma\colon K\to \overline{F}$ such that $\sigma(\alpha)$ is any root of $g$. Since $\sigma$ has image $K$, we have $\sigma(\alpha)\in K$, so $g$ splits completely in $K$. Therefore, $K/F$ is normal.
> 


## References
[Leo Goldmakher, Galois Theory: Splitting Fields and Normal Extensions](https://web.williams.edu/Mathematics/lg5/394/NormalExt.pdf)
[Chapter 16, Artin, Algebra](https://www.cse.iitb.ac.in/~sohoni/CS782/ArtinAlgebra.pdf)