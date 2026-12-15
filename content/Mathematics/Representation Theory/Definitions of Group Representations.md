> [!definition] Group Representation
> A *representation* of a group $G$ on a vector space $V$ over a field $F$ is a group homomorphism $\newcommand{\GL}{\mathrm{GL}}\rho\colon G \to \GL(V)$, where $\GL(V)$ is the general linear group of invertible linear transformations on $V$.
> 

> [!definition] Character
> The *character* of a representation $\rho\colon G \to \GL(V)$ is the function $\chi_{\rho}\colon G \to F$ defined by $\newcommand{\tr}{\operatorname{tr}}\chi_{\rho}(g) = \tr(\rho(g))$ for all $g \in G$, where $\tr$ denotes the [[Mathematics/Linear Algebra/Pairings and Copairings#^concept-aba4235d8faf|trace]] of a linear transformation.
> When $V$ is one-dimensional, the character is simply a homomorphism from $G$ to the multiplicative group $F^{\times}$, and is called a *linear character* of $G$. ^a38dbc

> [!theorem] Dedekind's Theorem
> Let $G$ be a group and $\K$ be a field. Suppose $\chi_{1},\ldots,\chi_{n}\colon G\to K^{\times}$ are pairwise distinct group homomorphisms. Then $\chi_{1},\ldots,\chi_{n}$ are linearly independent in the $\K$-vector space of all functions from $G$ to $\K$. ^concept-cf09ef9929ba

