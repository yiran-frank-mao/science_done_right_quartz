---
created: 2026-12-02
updated: 2026-12-04
---
> [!definition] Unitary Representation
> A *unitary representation* of a [[Mathematics/Group Theory/Groups, Order and Subgroups#^6e0960|group]] $G$ on a [[Mathematics/Functional Analysis/Hilbert Spaces#^concept-309eb44da4da|(complex) Hilbert space]] $\newcommand{\H}{\mathcal{H}}\H$ is a [[Mathematics/Group Theory/Homomorphisms, Normal Subgroup & Conjugation#^concept-99cd09958525|group homomorphism]] $\rho\colon G \to U(\H)$, where $U(\H)$ denotes the group of unitary operators on $\H$. ^concept-a4eb5576f3a4
> 

<u><b>e.g.</b></u>  Every group has at least the following two unitary representations:
- The *trivial representation* $\rho\colon G \to U(\H)$, defined by $\rho(g) = \operatorname{id}$ for all $g \in G$;
- The *regular representation* $\rho\colon G \to U(\ell^2(G))$, defined by $\rho(g)(f)(h) = f(g^{-1}h)$ for all $f \in \ell^2(G)$ and $h \in G$.

> [!definition] Positive Definite Function
> Let $G$ be a [[Mathematics/Group Theory/Groups, Order and Subgroups#^6e0960|group]]. A function $\varphi\colon G\to \C$ is *positive definite* if the matrix $[\varphi(g_{j}^{-1}g_{i})]_{i,j=1}^n$ is positive semidefinite for any finite set of elements $g_1, g_2, \ldots, g_n \in G$.
> 

<u><b>e.g.</b></u>  Suppose $\rho\colon G \to U(\H)$ is a unitary representation and fix some $\xi\in\H$. Consider the function $\varphi_\xi\colon G \to \C$ defined by $\varphi_\xi(g) = \langle \rho(g)\xi, \xi\rangle$. Then $\varphi_\xi$ is positive definite. To see this, let $g_1, g_2, \ldots, g_n \in G$ and $\lambda_{1}, \lambda_{2}, \ldots, \lambda_{n} \in \C$. Then we have $$\sum_{i,j=1}^{n} \lambda_i \overline{\lambda_j} \varphi_\xi(g_{j}^{-1}g_{i}) = \sum_{i,j=1}^{n} \lambda_i \overline{\lambda_j} \langle \rho(g_{j}^{-1}g_{i})\xi, \xi\rangle = \left\langle \sum_{i=1}^{n}\lambda_{i}\rho_{i}(g_{i}) \xi, \sum_{j=1}^{n}\lambda_{j}\rho(g_{j})\xi \right\rangle =\left\| \sum_{i=1}^{n}\lambda_{i}\rho_{i}(g_{i}) \xi \right\|^{2}\geq 0.$$

This shows that unitary representations give rise to positive definite functions. In fact, all positive definite functions actually come from unitary representations.

> [!lemma]
> Let $\varphi\colon G\to \C$ be positive definite. The for all $g\in G$, $\varphi(g^{-1})=\overline{\varphi(g)}$. In particular, $|\varphi(g)|\leq \varphi(e)$ and $\varphi(e)\geq 0$ where $e$ is the identity element of $G$.
> 

*Proof*  Since $\varphi$ is positive definite, the matrix $\begin{pmatrix} \varphi(e) & \varphi(g^{-1}) \\ \varphi(g) & \varphi(e) \end{pmatrix}\in \C^{2\times 2}$ is positive semidefinite for all $g\in G$, so the diagonal entries non-negative, i.e., $\varphi(e)\geq 0$, and it is Hermitian, i.e., $\varphi(g^{-1})=\overline{\varphi(g)}$. The determinant of the matrix is non-negative, so we have $\varphi(e)^2-|\varphi(g)|^2\geq 0$, which implies $|\varphi(g)|\leq \varphi(e)$. $\square$

> [!proposition] 
> Let $\varphi\colon G\to \C$ be a positive definite function. Then there exists a cyclic unitary representation $\rho\colon G\to U(\H)$ with a cyclic vector $\xi\in \H$ such that $\varphi(g)=\langle \rho(g)\xi, \xi\rangle$ for all $g\in G$. Moreover, 
> 1. if $G$ is [[Mathematics/Set Theory/Equinumerous and Countability#^79eb6c|countable]], $\H$ is [[Mathematics/Topology/General Topology/Closure, Interior and Boundary#^acb78f|separable]];
> 2. the cyclic representation is unique up to unique unitary equivalence preserving the distinguished cyclic vector.
>

> [!proof]
> Consider the group algebra $\C[G]$, we define a positive semidefinite sesquilinear form $\langle\cdot,\cdot\rangle_{\varphi}$ on $\C[G]$ by $\langle g,h \rangle_{\varphi} := \varphi(h^{-1} g)$ (and extend sesquilinearly). Then $\langle h,g\rangle_{\varphi}=\varphi(g^{-1}h)=\overline{\varphi(h^{-1}g)}=\overline{\langle g, h\rangle_{\varphi}}$, so $\langle\cdot,\cdot\rangle_{\varphi}$ is Hermitian. Now, as $\varphi$ is positive definite, for any $v=\sum_{i=1}^{n}\lambda_{i}g_{i}\in \C[G]$, we have $\langle v,v\rangle_{\varphi} = \sum_{i,j=1}^{n}\lambda_{i}\overline{\lambda}_{j} \varphi(g_{j}^{-1}g_{i})\geq 0$. Let $N:=\ker(v\mapsto \langle v,v\rangle_{\varphi})$, be a subspace of $\C[G]$. Let $\H_{\varphi}$ be the completion of the quotient space $\C[G]/N$ with respect to the inner product induced by $\langle\cdot,\cdot\rangle_{\varphi}$. Fox some $s\in G$, consider the linear map induced by the left translation: $l_{s}\colon \C[G] \to \C[G]$ by $l_{s}(h)=sh$. Observe that for any $v=\sum_{i=1}^{n}\lambda_{i}g_{i}$, $w=\sum_{j}\eta_{j}h_{j}$, there holds $$ \langle gv, gw\rangle_{\varphi}= \sum_{i,j} \lambda_{i}\overline{\eta}_{j}\varphi(h_{j}^{-1} s^{-1} s g_{i}) = \sum_{i,j} \lambda_{i}\overline{\eta}_{j}\varphi(h_{j}^{-1} g_{i})=\langle v,w\rangle_{\varphi}, $$so $N\subset \ker l_{g}$, $l_{g}$ descends to a linear isometry $\C[G]/N \to \C[G]/N$, and further extends to a linear isometry $\tilde{l}_{g} \colon \H_{\varphi} \to \H_{\varphi}$ by continuity. Moreover, $l_{g^{-1}}$ is the inverse of $l_{g}$, so $\tilde{l}_{g^{-1}}$ must be the inverse of $\tilde{l}_{g}$, so $\tilde{l}_{g}$ is surjective and hence unitary. Define $\rho\colon G \to U(\H_{\varphi})$ by $\rho(g)=\tilde{l}_{g}$. Then $\rho$ is a unitary representation of $G$. Let $\xi=[e]\in \H_{\varphi}$, where $e$ is the identity element of $G$. This is clearly cyclic. Then for any $g\in G$, we have $$\langle \rho(g)\xi, \xi\rangle = \langle [g], [e]\rangle_{\varphi} = \varphi(e^{-1} g) = \varphi(g),$$as desired. Now, if $G$ is countable, though $\C[G]$ is uncountable, we can take $\Q(i)\subset \C$ as a countable subfield, and $\Q(i)[G]\subset \C[G]$ is countable, so the constructed $\H_{\varphi}$ is separable.
> For the second "moreover" part, suppose $(\H_{1},\rho_{1},\xi_{1})$ and $(\H_{2},\rho_{2},\xi_{2})$ are two cyclic unitary representations of $G$ satisfying $\varphi(g)=\langle \rho_{1}(g)\xi_{1},\xi_{1}\rangle_{1}=\langle \rho_{2}(g)\xi_{2},\xi_{2}\rangle_{2}$. Note that $$\langle \rho_{i}(g)\xi_{i},\rho_{i}(h)\xi_{i}\rangle_{i}=\langle \rho_{i}(h^{-1}g)\xi_{i},\xi_{i}\rangle_{i}=\varphi(h^{-1}g)$$ for $i=1,2$, so $\langle \rho_{1}(g)\xi_{1},\rho_{1}(h)\xi_{1}\rangle_{1}=\langle \rho_{2}(g)\xi_{2},\rho_{2}(h)\xi_{2}\rangle_{2}$, i.e., the inner products are determined by $\varphi$. Let $D_{i}:=\span\{\rho_{i}(g)\xi_{i} : g\in G\}$, by cyclicity, $D_{i}$ is dense in $\H_{i}$ for both $i=1,2$. Define $F\colon D_{1}\to D_{2}$ by $\sum_{j=1}^{n}\lambda_{j}\rho_{1}(g_{j})\xi_{1} \mapsto \sum_{j=1}^{n}\lambda_{j}\rho_{2}(g_{j})\xi_{2}$. To check that $F$ is well-defined, we need to check $F(0)=0$. Observe that for $i=1,2$, $$ \left\| \sum_{j=1}^{n}\lambda_{j}\rho_{i}(g_{j})\xi_{i} \right\|_{i}^{2}=\sum_{j,k=1}^{n}\lambda_{j}\overline{\lambda}_{k} \langle \rho_{i}(g_{j})\xi_{i}, \rho_{i}(g_{k})\xi_{i}\rangle_{i}=\sum_{j,k=1}^{n}\lambda_{j}\overline{\lambda}_{k} \varphi(g_{k}^{-1}g_{j}),$$in particular, $\left\| \sum_{j=1}^{n}\lambda_{j}\rho_{1}(g_{j})\xi_{1} \right\|_{1}=\left\| \sum_{j=1}^{n}\lambda_{j}\rho_{2}(g_{j})\xi_{2} \right\|_{2}$, therefore, $\sum_{j=1}^{n}\lambda_{j}\rho_{1}(g_{j})\xi_{1}=0$ if and only if $\sum_{j=1}^{n}\lambda_{j}\rho_{2}(g_{j})\xi_{2}=0$, i.e., $F(0)=0$ and $F$ is an isometric isomorphism. Hence $F$ extends to a unitary operator $\tilde{F}\colon \H_{1}\to \H_{2}$ that sends $\xi_{1}$ to $\xi_{2}$. Now we show that $F$ is unique by showing that it is an intertwiner (i.e., a morphism between representations). Indeed, $$F \rho_{1}(g)(\rho_{1}(h) \xi_{1})=F\rho_{1}(gh)\xi_{1}=\rho_{2}(gh)\xi_{2}=\rho_{2}(g) F (\rho_{1}(h)\xi_{2})$$for any $g,h\in G$, so $F \rho_{1}(g)=\rho_{2}(g) F$, thus $F$ is an intertwiner, so is unique.
> 

> [!remark]
> This is essentially the famous [[The Gelfand-Naimark Theorem#^f8665d|Gelfand–Naimark–Segal (GNS) construction]]! In fact, if we take the [[Mathematics/Functional Analysis/Operator Algebras/C*-Algebras#^e4fdc6|C\*-algebra]] generated by the group, then the above proposition is simply a special case.
> 

> [!lemma]
> The set of positive definite functions on $G$ is a convex cone (in $\operatorname{Func}(G)$). In particular, the set of positive definite functions $\varphi$ with $\varphi(e)=1$, denoted $\operatorname{PD}_{1}(G)$, is convex.
> 

> [!proof]
> This is clear, because if $\varphi_{1},\varphi_{2}$ are positive definite, then for any $g_1,\ldots,g_n\in G$, $\lambda_1,\ldots,\lambda_n\in \C$, and $\theta_{1},\theta_{2}\geq 0$, the matrix $[\theta_{1}\varphi_{1}(g_{j}^{-1}g_{i})+\theta_{2}\varphi_{1}(g_{j}^{-1}g_{i})]_{i,j=1}^{n}$ is also semi-definite (In fact, [[Convex Sets#^cf045a|positive semidefinite matrices are convex cones]]). 
> Moreover, if we fix $\varphi(e)=1$, then for any $\theta_{1},\theta_{2}\geq 0$ with $\theta_{1}+\theta_{2}=1$, we have $(\theta_{1}\varphi_{1}+\theta_{2}\varphi_{2})(e)=\theta_{1}\varphi_{1}(e)+\theta_{2}\varphi_{2}(e)=\theta_{1}+\theta_{2}=1$. So the set of positive definite functions $\varphi$ with $\varphi(e)=1$ is convex.
> 

> [!proposition]
> Let $G$ be a group. Then $\varphi\in \operatorname{PD}_{1}(G)$ is an extreme point of $\operatorname{PD}_{1}(G)$ iff the cyclic representation $(\H_{\varphi},\rho_{\varphi},\xi_{\varphi})$ associated to $\varphi$ is irreducible.
> 

> [!proof]
> Assume that $\rho_{\varphi}$ is reducible, $\newcommand{\K}{\mathcal{K}}\rho_{\pi}\K=\K$ for some proper closed subspace $\K\subset\H$. We show that $\varphi$ is not an extreme point of $\operatorname{PD}_{1}(G)$. Denote $P_{\K}$ the orthogonal projection onto $\K$. Then $P_{\K}\rho_{\varphi}(g)=\rho_{\varphi}(g)P_{\K}$ for all $g\in G$. Let $\varphi_{1}(g):=\langle \rho_{\varphi}(g)P_{\K}\xi_{\varphi}, \xi_{\varphi}\rangle$ and $\varphi_{2}(g):=\langle \rho_{\varphi}(g)(\operatorname{id}-P_{\K})\xi_{\varphi},\xi_{\varphi}\rangle$. Then $\varphi_{1}(g)=\langle \rho_{\varphi}(g)P_{\K}\xi_{\varphi},\xi_{\varphi} \rangle=\langle P_{\K}\rho_{\varphi}(g)P_{\K} \xi_{\varphi},\xi_{\varphi}\rangle=\langle \rho_{\varphi}(g)P_{\K}\xi_{\varphi},P_{\K}\xi_{\varphi}\rangle$, and similarly $\varphi_{2}(g):=\langle \rho_{\varphi}(g)(\operatorname{id}-P_{\K})\xi_{\varphi},(\operatorname{id}-P_{\K})\xi_{\varphi}\rangle$, so $\varphi_{1},\varphi_{2}$ are positive definite functions, and $\varphi=\varphi_{1}+\varphi_{2}$. But note that they are not normalized yet, i.e., $\varphi_{1}(e)$ can not be $1$ in general! To address this, let $\alpha=\varphi_{1}(e)$, then automatically $\varphi_{2}(e)=1-\alpha$. If $\alpha=0$ or $\alpha=1$, then either $P_{\K}\xi_{\varphi}=0$ or $(\operatorname{id}-P_{\K})\xi_{\varphi}=0$, which implies that $\xi_{\varphi}\in \K$ or $\xi_{\varphi}\in \K^{\perp}$, contradicting the cyclicity of $\xi_{\varphi}$ (since $\K$ is a proper subspace). Therefore, we must have $0<\alpha<1$. Now we can define normalized positive definite functions by $\tilde{\varphi}_{1}:=\frac{1}{\alpha}\varphi_{1}$ and $\tilde{\varphi}_{2}:=\frac{1}{1-\alpha}\varphi_{2}$. Then we have $$\varphi=\alpha \tilde{\varphi}_{1}+(1-\alpha)\tilde{\varphi}_{2},$$with $0<\alpha<1$, so $\varphi$ is not an extreme point of $\operatorname{PD}_{1}(G)$.
> 

> [!theorem]
> Let $G$ be a group and $g,h\in G$ two distinct elements in $G$. There exists an irreducible unitary representation $(\rho,\H)$ of $G$ satisfying $\rho(g)\neq \rho(h)$. In other words, a countable group admits sufficiently many irreducible representations to separate the group elements.

