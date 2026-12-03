> [!definition] Unitary Representation
> A *unitary representation* of a [[Mathematics/Group Theory/Groups, Order and Subgroups#^6e0960|group]] $G$ on a (complex) Hilbert space $\H$ is a group homomorphism $\rho\colon G \to U(\H)$, where $U(\H)$ denotes the group of unitary operators on $\H$. ^concept-a4eb5576f3a4

<u><b>e.g.</b></u>  Every group has at least the following two unitary representations:
- The *trivial representation* $\rho\colon G \to U(\H)$, defined by $\rho(g) = I$ for all $g \in G$, where $I$ is the identity operator on $\H$;
- The *regular representation* $\rho\colon G \to U(\ell^2(G))$, defined by $\rho(g)(f)(h) = f(g^{-1}h)$ for all $f \in \ell^2(G)$ and $h \in G$.

> [!definition] Positive Definite Function
> Let $G$ be a group. A function $\varphi\colon G\to \C$ is *positive definite* if the matrix $[\varphi(g_{j}^{-1}g_{i})]_{i,j=1}^n$ is positive semidefinite for any finite set of elements $g_1, g_2, \ldots, g_n \in G$.
> 

<u><b>e.g.</b></u>  Suppose $\rho\colon G \to U(\H)$ is a unitary representation and fix some $\xi\in\H$. Consider the function $\varphi_\xi\colon G \to \C$ defined by $\varphi_\xi(g) = \langle \rho(g)\xi, \xi\rangle$. Then $\varphi_\xi$ is positive definite. To see this, let $g_1, g_2, \ldots, g_n \in G$ and $\lambda_{1}, \lambda_{2}, \ldots, \lambda_{n} \in \C$. Then we have $$\sum_{i,j=1}^{n} \lambda_i \overline{\lambda_j} \varphi_\xi(g_{j}^{-1}g_{i}) = \sum_{i,j=1}^{n} \lambda_i \overline{\lambda_j} \langle \rho(g_{j}^{-1}g_{i})\xi, \xi\rangle = \left\langle \sum_{i=1}^{n}\lambda_{i}\rho_{i}(g_{i}) \xi, \sum_{j=1}^{n}\lambda_{j}\rho(g_{j})\xi \right\rangle =\left\| \sum_{i=1}^{n}\lambda_{i}\rho_{i}(g_{i}) \xi \right\|^{2}\geq 0.$$

This shows that unitary representations give rise to positive definite functions. In fact, all positive definite functions actually come from unitary representations.

> [!lemma]
> Let $\varphi\colon G\to \C$ be positive definite. The for all $g\in G$, $\varphi(g^{-1})=\overline{\varphi(g)}$. In particular, $|\varphi(g)|\leq \varphi(e)$ and $\varphi(e)\geq 0$ where $e$ is the identity element of $G$.
> 

*Proof*  Since $\varphi$ is positive definite, the matrix $\begin{pmatrix} \varphi(e) & \varphi(g^{-1}) \\ \varphi(g) & \varphi(e) \end{pmatrix}\in \C^{2\times 2}$ is positive semidefinite for all $g\in G$, so the diagonal entries non-negative, i.e., $\varphi(e)\geq 0$, and it is Hermitian, i.e., $\varphi(g^{-1})=\overline{\varphi(g)}$. The determinant of the matrix is non-negative, so we have $\varphi(e)^2-|\varphi(g)|^2\geq 0$, which implies $|\varphi(g)|\leq \varphi(e)$. $\square$

> [!proposition] 
> Let $\varphi\colon G\to \C$ be a positive definite function. Then there exists a unitary representation $\rho\colon G\to U(\H)$ and a cyclic vector $\xi\in \H$ such that $\varphi(g)=\langle \rho(g)\xi, \xi\rangle$ for all $g\in G$.
> Moreover, the cyclic representation is unique up to unitary equivalence preserving the distinguished vector, and if $G$ is countable, $\H$ is separable.
> 

*Proof*  Consider the group algebra $\C[G]$, we define a positive semidefinite sesquilinear form $\langle\cdot,\cdot\rangle_{\varphi}$ on $\C[G]$ by $\langle g,h \rangle_{\varphi} := \varphi(h^{-1} g)$ (and extend sesquilinearly). Then $\langle h,g\rangle_{\varphi}=\varphi(g^{-1}h)=\overline{\varphi(h^{-1}g)}=\overline{\langle g, h\rangle_{\varphi}}$, so $\langle\cdot,\cdot\rangle_{\varphi}$ is Hermitian. Now, as $\varphi$ is positive definite, for any $v=\sum_{i=1}^{n}\lambda_{i}g_{i}\in \C[G]$, we have $\langle v,v\rangle_{\varphi} = \sum_{i,j=1}^{n}\lambda_{i}\overline{\lambda}_{j} \varphi(g_{j}^{-1}g_{i})\geq 0$. Let $N:=\ker(v\mapsto \langle v,v\rangle_{\varphi})$, be a subspace of $\C[G]$. Let $\H_{\varphi}$ be the completion of the quotient space $\C[G]/N$ with respect to the inner product induced by $\langle\cdot,\cdot\rangle_{\varphi}$. Fox some $s\in G$, consider the linear map induced by the left translation: $l_{s}\colon \C[G] \to \C[G]$ by $l_{s}(h)=sh$. Observe that for any $v=\sum_{i=1}^{n}\lambda_{i}g_{i}$, $w=\sum_{j}\eta_{j}h_{j}$, there holds $$ \langle gv, gw\rangle_{\varphi}= \sum_{i,j} \lambda_{i}\overline{\eta}_{j}\varphi(h_{j}^{-1} s^{-1} s g_{i}) = \sum_{i,j} \lambda_{i}\overline{\eta}_{j}\varphi(h_{j}^{-1} g_{i})=\langle v,w\rangle_{\varphi}, $$so $N\subset \ker l_{g}$, $l_{g}$ descends to a linear isometry $\C[G]/N \to \C[G]/N$, and further extends to a linear isometry $\tilde{l}_{g} \colon \H_{\varphi} \to \H_{\varphi}$ by continuity. 