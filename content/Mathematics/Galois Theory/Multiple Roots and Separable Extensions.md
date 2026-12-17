## Multiple Roots of a Polynomial

> [!definition] Multiple Root
> Let $f$ be a polynomial with coefficients in a [[Mathematics/Ring Theory/Ring, Field and Integral Domain#^575174|field]] $F$. An element $\alpha$ in an extension field $K$ of $F$ is a *multiple (double) root*, if $(x - \alpha)^{2}$ divides $f$ over $K$. ^concept-a0244cc1debe

> [!remark]
> Sometimes, for a polynomial $f\in F[x]$, we just say that *$f$ has a multiple root* if it has a multiple root in the splitting field of $f$ over $F$. This is equivalent to saying that $f$ has a multiple root in some extension field of $F$.
> 

> [!theorem]
> Let $f$ be a polynomial with coefficients in a field $F$, and $K/F$ be a field extension. $\alpha\in K$ is a multiple root if and only if it is a root of $f$ and also a root of $f'$.
> In other words, $f$ has no multiple roots if and only if $f$ and its (formal) derivative $f'$ are coprime in $F[x]$.

> [!proof]
> Suppose that $\alpha$ is a root of $f$, say $f(x)=(x-\alpha)g(x)$. Then by the product rule of differentiation, we have $$f'(x)=(x-\alpha)g'(x)+g(x),$$hence $f'(\alpha)=0$ if and only if $g(\alpha)=0$, if and only if $(x-\alpha)^2$ divides $f(x)$. 
> 

<u><b>e.g.</b></u>  Consider the field $\mathbb{F}_p(t)$ of rational functions over the finite field $\mathbb{F}_p$. Define $f(x)=x^{p}-t\in \mathbb{F}_p(t)[x]$, then $f'(x)=0$, so $f$ and $f'$ are not coprime.

> [!corollary]
> Let $f(x)$ be a polynomial with coefficients in $F$. There exists a field extension $K$ of $F$ in which $f$ has a multiple root if and only if $f$ and $f'$ are not relatively prime.

> [!proof]
> If $f$ has a multiple root in $K$, then $f$ and $f'$ have a common root in $K$, so they are not relatively prime in $K$ or $F$. Conversely, if $f$ and $f'$ are not relatively prime, then they have a common root in some field extension $K$, hence $f$ has a multiple root there.
> 

> [!proposition] 
> Let $f$ be an irreducible polynomial in $F[x]$, where $F$ is a field. Then $f$ has no multiple root in any field extension of $F$ unless the derivative $f'$ is the zero polynomial.

> [!proof]
> We shall show that $f$ and $f'$ are relatively prime unless $f'$ is the zero polynomial. Since $f$ is irreducible, $f$ and $f'$ are not relatively prime if and only if $f\mid f'$. And unless $f'=0$, $f'$ should have degree no less than $\deg(f)$, however, $\deg(f')\leq \deg(f)$. Thus, $f'$ must be the zero polynomial.

> [!corollary]
> Let $f$ be an irreducible polynomial in $F[x]$, where $F$ is a field of characteristic zero, then $f$ has no multiple root in any field extension of $F$.
> 

> [!proof]
> In a field of characteristic zero, the derivative of a polynomial is never the zero polynomial.
> 

## Separable Extensions

> [!definition] Separable Polynomial
> An irreducible polynomial $f\in F[x]$ is *separable* if it has no multiple roots in the splitting field of $f$. An arbitrary polynomial $f(x)$ is *separable* if each of its irreducible factors has no multiple roots in $K$.
> 

^concept-cc8eb36f3f88

<u><b>e.g.</b></u>  It does not necessarily mean that the polynomial itself has no multiple roots. For example, $(x^{2}-2)^{2}$ in $\Q[x]$ is separable because its irreducible factor $x^{2}-2$ has no multiple roots in $\Q(\sqrt{2})$, but $(x^{2}-2)^{2}$ has a multiple root in $\Q(\sqrt{2})$.

> [!definition] Separable Extension
> Suppose $K/F$ is a field extension. An element $\alpha\in K$ is *separable over $F$* if it is either transcendental or its [[Mathematics/Ring Theory/Fields and Field Extensions#^concept-3d7e2d2c8120|minimal polynomial]] over $F$ is separable. 
> The extension $K/F$ is *separable* if every element of $K$ is separable over $F$. ^971fa1

<u><b>e.g.</b></u>  We will see that most extensions in real life is separable ([[Multiple Roots and Separable Extensions#^2ab654|see the following proposition]]), but here is one that is not: Consider the field $\mathbb{F}_p(t)$ of rational functions over the finite field $\mathbb{F}_p$. The polynomial $f(x)=x^{p}-t\in \mathbb{F}_p(t)[x]$ is irreducible, but $x^{p}-t=(x-t^{1/p})^{p}$ in the splitting field $\mathbb{F}_p(t^{1/p})$, because it is of characteristic $p$. Thus the extension $\mathbb{F}_p(t^{1/p})/\mathbb{F}_p(t)$ is not separable.

The following proposition follows immediately from the definition:

> [!proposition]
> Every subextension of a separable extension is separable. ^a6e860

> [!definition] Perfect Field
> A *perfect field* is a [[Mathematics/Ring Theory/Ring, Field and Integral Domain#^575174|field]] $F$ for which every algebraic extension of $F$ is [[Mathematics/Galois Theory/Multiple Roots and Separable Extensions#^971fa1|separable]].
> 

It turns out that perfect fields are fully classified and most number fields that we encounter in practice are perfect:

> [!proposition]
> A field $F$ is perfect if and only if it satisfies either of the following conditions:
> 1. $F$ has characteristic zero;
> 2. $F$ has characteristic $p>0$ and every element of $F$ is a $p$th power in $F$, i.e., for every $a\in F$, there exists $b\in F$ such that $b^{p}=a$.
>
> In particular, every finite field is perfect. ^2ab654

> [!definition] Separable Degree
> Suppose $K/F$ is a finite extension. The *separable degree* of $K/F$, denoted by $[K:F]_{\text{s}}$, is the number of $F$-morphisms $\tilde{\varphi}\colon K \hookrightarrow \overline{F}$, where $\overline{F}/F$ is an algebraic closure of $F$.
> 

Separability of a field extension allows us to find the order of its Galois group. This is the other side of the isomorphism lifting lemma, aside from the version for finite normal extensions that we have seen.

> [!lemma] Isomorphism Lifting Lemma for Separable Extensions
> Suppose $K/F$ is a finite extension, and $\varphi\colon F \to F'$ is a field isomorphism. Denote $\overline{F'}$ as the algebraic closure of $F'$. Then the number of field embeddings $\tilde{\varphi}\colon K \to \overline{F'}$ that extend $\varphi$ is at most $[K:F]$, with equality holding iff $K/F$ is separable. 
> In particular, $[K:F]_{\text{s}}\leq [K:F]$ with equality holding iff $K/F$ is separable. ^af041b

*Proof*  We first prove the result for [[Mathematics/Ring Theory/Constructing Fields from Polynomials#^concept-c6bdfe922e2e|simple extensions]] and then generalize it using a tower of field extensions. 