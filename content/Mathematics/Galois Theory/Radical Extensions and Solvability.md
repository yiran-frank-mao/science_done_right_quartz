## Radical Extensions

> [!definition] Pure Extension & Radical Extension
> A *pure extension* or *simple radical extension* of a field $F$ of type $m$ is a field extension $F(\alpha)/F$ such that $\alpha^{m}\in F$.
> A field extension $K/F$ is called a *radical extension* if there is a tower of intermediate fields $$F=K_{0}\subseteq K_{1} \subseteq \cdots \subseteq K_{n}=K $$
> in which every $K_{i+1}/K_{i}$ is a pure extension. ^concept-d862b90db143

> [!definition] Solvable Polynomials
> Suppose $K$ is the splitting field of $f\in F[x]$. We say that $f$ is *solvable (by radicals)* if a radical extension is also an extension of $K$. ^concept-890bcda0dff3

<u><b>e.g.</b></u>
- Consider $f(x)=x^{n}-1$ over $\newcommand{\Q}{\mathbb{Q}}\Q$. Then the splitting field of $f$ is a [[Radical Extensions and Solvability#^concept-d862b90db143|pure extension]];
- Consider $f(x)=x^{3}-2$ over $\Q$. Then the splitting field of $f$ is a radical extension of $\Q$: $$\Q \subset \Q(\sqrt{-3})\subset \Q(\sqrt{-3},\sqrt[3]{2}).$$

> [!proposition]
> Suppose $F$ is a field of characteristic $p \nmid m$. If $\zeta_{m}$ is a primitive $m$-th root of unity, then $F(\zeta_{m})/F$ is Galois with an abelian Galois group.
> 

> [!proof]
> Denote $(\mathbb{Z}/m)^\times$ as the group of units in the ring $\mathbb{Z}/m$. $F(\zeta_{m})$ is the splitting field of $x^{m} - 1$. Each $\sigma\in\Gal(F(\zeta_{m})/F)$ sends $\zeta_{m}$ to another primitive root, $\sigma(\zeta_{m}) = \zeta_{m}^{k_{\sigma}}$ with $k_{\sigma} \in (\mathbb{Z}/m)^\times$ (i.e., $\gcd(k_{\sigma}, m)=1$). Then $\sigma\tau(\zeta) = \zeta^{k_\sigma k_\tau}$, so $\sigma \mapsto k_\sigma$ is an injective homomorphism into the abelian group $(\mathbb{Z}/m)^\times$.
> 

> [!proposition]
> If $R/F$ is a separable radical extension with characteristic $p$, then there is a field $L \supseteq R$ such that $L/F$ is Galois and there is a tower 
> $$
> F = L_{0} \subseteq L_{1} \subseteq \cdots \subseteq L_{n} = L
> $$
> in which every $L_{i+1}/L_i$ is Galois with abelian Galois group.

Write $R = F(\alpha_1, \dots, \alpha_n)$ with $\alpha_i^{m_i} \in F(\alpha_1,\dots,\alpha_{i-1})$. Let $E$ be the splitting field over $F$ of the product of the minimal polynomials of $\alpha_{i}$'s, and let $G = \Gal(E/F)$. Then $E$ is generated over $F$ by all the conjugates $\sigma(\alpha_i)$ with $\sigma \in G$.

> [!theorem]
> If a polynomial $f \in F[x]$ is solvable by radicals, then $\Gal(f)$ is a solvable group. Moreover, if $\newcommand{\char}{\operatorname{char}}\char F=0$, the converse is also true.
> 

Let $m_{1},\cdots,m_{n}$ be types of the pure extensions occurring in the radical extension arising from $f$ being solvable by radicals. Let $K/F$ be the splitting field of $f$. Define $m:=m_{1}\cdots m_{n}$, $K'$ to be the splitting field of $x^{m}-1$ over $K$, and $F'$ to be the splitting field of $x^{m}-1$ over $F$. By  , we know that $\Gal(K'/F')$ is solvable. 
<img src="https://raw.githubusercontent.com/yiran-frank-mao/image_repo/master/Obsidian/solvable_polynomial_has_solvable_Galois_group.svg" style="width:14%;"/>
Note that every field extension here is normal, so [[Fixed Fields and Galois Extensions#^59b620|the lemma]] implies that $\Gal(K'/F')\triangleleft \Gal(K'/F)$, and $\Gal(K'/F)/\Gal(K'/F')\cong \Gal(F'/F)$. Now $\Gal(K'/F')$ is solvable, and $\Gal(F'/F)$ is abelian (thus solvable), so $\Gal(K'/F)$ is solvable. Similarly, we have $\Gal(K'/K)\triangleleft \Gal(K'/F)$ and $\Gal(K/F)\cong \Gal(K'/F)/\Gal(K'/K)$, which is [[Abelianisation of Groups#^25874a|solvable as a quotient of a solvable group]].


## Quintic Equations

The most famous result in Galois theory is the Abel-Ruffini theorem, which states that there is no general solution in radicals to polynomial equations of degree five or higher. We will prove it here using radical extensions.

> [!theorem] Abel-Ruffini Theorem
> For every $n \ge 5$ there is a polynomial of degree $n$ over $\mathbb{Q}$ that is not solvable by radicals.



