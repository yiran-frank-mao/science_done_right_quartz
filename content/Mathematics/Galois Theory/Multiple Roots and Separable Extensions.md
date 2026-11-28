## Multiple Roots of a Polynomial

> [!theorem]
> Let $f$ be a polynomial with coefficients in a field $F$. An element $\alpha$ in an extension field $K$ of $F$ is a *multiple (double) root*, meaning that $(x - \alpha)^2$ divides $f$ over $K$, if and only if it is a root of $f$ and also a root of $f'$.
> In other words, $f$ has no multiple roots if and only if $f$ and its (formal) derivative $f'$ are coprime in $F[x]$.

*Proof*  Suppose that $\alpha$ is a root of $f$, say $f(x)=(x-\alpha)g(x)$. Then by the product rule of differentiation, we have $$f'(x)=(x-\alpha)g'(x)+g(x),$$hence $f'(\alpha)=0$ if and only if $g(\alpha)=0$, if and only if $(x-\alpha)^2$ divides $f(x)$. $\square$

<u><b>e.g.</b></u>  Consider the field $\mathbb{F}_p(t)$ of rational functions over the finite field $\mathbb{F}_p$. Define $f(x)=x^{p}-t\in \mathbb{F}_p(t)[x]$, then $f'(x)=0$, so $f$ and $f'$ are not coprime.

> [!corollary]
> Let $f(x)$ be a polynomial with coefficients in $F$. There exists a field extension $K$ of $F$ in which $f$ has a multiple root if and only if $f$ and $f'$ are not relatively prime.

*Proof*  If $f$ has a multiple root in $K$, then $f$ and $f'$ have a common root in $K$, so they are not relatively prime in $K$ or $F$. Conversely, if $f$ and $f'$ are not relatively prime, then they have a common root in some field extension $K$, hence $f$ has a multiple root there. $\square$

> [!proposition] 
> Let $f$ be an irreducible polynomial in $F[x]$, where $F$ is a field. Then $f$ has no multiple root in any field extension of $F$ unless the derivative $f'$ is the zero polynomial.

*Proof*  We shall show that $f$ and $f'$ are relatively prime unless $f'$ is the zero polynomial. Since $f$ is irreducible, $f$ and $f'$ are not relatively prime if and only if $f\mid f'$. And unless $f'=0$, $f'$ should have degree no less than $\deg(f)$, however, $\deg(f')\leq \deg(f)$. Thus, $f'$ must be the zero polynomial. $\square$

> [!corollary]
> Let $f$ be an irreducible polynomial in $F[x]$, where $F$ is a field of characteristic zero, then $f$ has no multiple root in any field extension of $F$.
> 

*Proof*  In a field of characteristic zero, the derivative of a polynomial is never the zero polynomial. $\square$

## Separable Extensions

> [!definition] Separable Extension
> $K/F$ is *separable* if the [[Mathematics/Ring Theory/Fields and Field Extensions#^concept-3d7e2d2c8120|minimal polynomial]] over $F$ of any element in $K$ has no multiple roots. 
> 

<u><b>e.g.</b></u>  We will see that most extensions in real life is separable, but here is one that is not: Consider the field $\mathbb{F}_p(t)$ of rational functions over the finite field $\mathbb{F}_p$. The polynomial $f(x)=x^{p}-t\in \mathbb{F}_p(t)[x]$ is irreducible, but $x^{p}-t=(x-t^{1/p})^{p}$ in the splitting field $\mathbb{F}_p(t^{1/p})$, because it is of characteristic $p$. Thus the extension $\mathbb{F}_p(t^{1/p})/\mathbb{F}_p(t)$ is not separable.

> [!proposition]
> Every algebraic extension of a field of characteristic zero is separable, and every algebraic extension of a finite field is separable.
> 
