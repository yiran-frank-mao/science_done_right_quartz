---
created: 2026-03-08
updated: 2026-12-06
---
## Equalizers

> [!definition] Equalizer
> In any category $\mathsf{C}$, given parallel morphisms $f,g \colon A\to B$, an *equalizer* of $f$ and $g$ consists of $E$ and $e \colon E \to A$, universal such that:$f\circ e=g\circ e$. That is, given $z \colon Z \to A$ with $f \circ z = g \circ z$ there is a unique $u \colon Z \to E$ with $e \circ u = z$ all as in the diagram:
> <img src="https://raw.githubusercontent.com/yiran-frank-mao/image_repo/master/Obsidian/equalizer.svg" style="width:40%;"/> ^concept-a1eefc7bba8b

> [!proposition]
> If $e \colon E \to A$ is an equalizer of some pair of morphisms, then $e$ is [[Morphisms#^4e0259|monic]].

*Proof*  Suppose $e$ is the equalizer of $f,g\colon A\to B$. Then for all object $Z$ with morphisms $x,y \colon Z\to E$ and $e\circ x = e\circ y$, we have $$f \circ (e \circ x) = (f\circ e) \circ x = (g \circ e) \circ x = g \circ (e\circ x)$$Hence there exists unique $u \colon Z \to E$ with $e \circ u = e \circ x = e \circ y$, that is $x=y=u$. $\square$

<u><b>e.g.</b></u> 
- In $\mathsf{Set}$, given functions $f, g \colon A \to B$, their equalizer is the injection into $A$ of the equationally defined subset $e\colon E=\{x\in A\mid f(x)=g(x)\}\hookrightarrow A$. Since if $fh(z) = gh(z)$ for some $h \colon Z \to A$, then $h(z) ∈ E$ for all $z\in Z$. Then there is a unique $u \colon Z \to E$ with $z \mapsto b$ such that $e(b)=h(z)$ as $e$ is [[Morphisms#^4e0259|monic]].
- Given a set $A$, every subset $U ⊆ A$ is an equalizer for some pair of functions. In fact, Let set $2=\{\top,\bot\}$. Then consider the characteristic function $\chi_{V}\colon A\to2$ for any subset $V\subset A$:$$\chi_{U}(x)=\begin{cases}\top&x\in V\\\bot&x\notin V\end{cases}$$Then we have $U=\{x\in A\mid\chi_U(x)=\top\}$. So the following diagram makes it an equalizer:
  <img src="https://raw.githubusercontent.com/yiran-frank-mao/image_repo/master/Obsidian/every_subset_is_an_equalizer.svg" style="width:40%;"/>
  Moreover, for every function $\varphi\colon A\to2$ we can form the equational subset: $$V_\varphi=\{x\in A\mid\varphi(x)=\top\}$$as an equalizer, in the same way.


**Prop**  Write $P(A)$ as power set of $A$, we have $\Hom(A, 2) \cong P (A)$ in $\mathbf{Sets}$.
**Proof**  Inherit the notation from the above proof, clearly we can derive that $\chi_{U}$ and $V_{\phi}$ are mutually inverse. Then $$f \colon \Hom(A,2) \to P(A), \quad \varphi \mapsto V_{\phi} $$indeed forms an isomorphism. Thus $\Hom(A, 2) \cong P (A)$.

**Prop**  In the category $\mathsf{Ab}$ of abelian groups, given $f,g \colon A \to B$, the arbitrary homomorphism $h\colon \ker(f-g) \to A$ forms an equalizer:
![ker|350](https://svgshare.com/i/14C2.svg)

> [!proposition]
> Products preserve equalizers. That is, if $e_{1} \colon E_{1} \to A_{1}$ is an equalizer of $f_{1},g_{1} \colon A_{1} \to B_{1}$ and $e_{2} \colon E_{2} \to A_{2}$ is an equalizer of $f_{2},g_{2} \colon A_{2} \to B_{2}$, then the morphism $e_{1}\times e_{2} \colon E_{1}\times E_{2} \to A_{1}\times A_{2}$ is an equalizer of $f_{1}\times f_{2}$ and $g_{1} \times g_{2}$.

*Proof*  The following diagram tells the whole story:
<img src="https://raw.githubusercontent.com/yiran-frank-mao/image_repo/master/Obsidian/products_preserve_equalizers.svg" style="width:55%;"/>
$\square$

## Coequalizers

> [!definition] Coequalizer
> For any parallel morphisms $f,g \colon A \to B$ in a category $\mathsf{C}$, a *coequalizer* consists of $Q$ and $q \colon B \to Q$, universal with the property $q\circ f = q \circ g$, as in 
> <img src="https://raw.githubusercontent.com/yiran-frank-mao/image_repo/master/Obsidian/coequalizer.svg" style="width:36%;"/>
> That is, given any $Z$ and $z \colon B \to Z$, if $z\circ f = z\circ g$, then there exists a unique $u \colon Q \to Z$ such that $u\circ q = z$. ^9b92cf

> [!proposition]
> If $q \colon B \to Q$ is a coequalizer of some pair of morphisms, then $q$ is [[Mathematics/Category Theory/Morphisms#^09ba17|epic]].

*Proof*  Observe by duality, we know that such a coequalizer $q$ in a category $\mathsf{C}$ is an equalizer in $\mathsf{C}^\text{op}$, hence monic by the [[Mathematics/Category Theory/Duality#^cbde93|proposition]], and so $q$ is epic in $\mathsf{C}$. $\square$

> [!proposition]
> The coequalizer of a pair of morphisms $f,g \colon A \to B$ is unique up to isomorphism. ^06c338

*Proof*  We use epicness and the universal property:
<img src="https://raw.githubusercontent.com/yiran-frank-mao/image_repo/master/Obsidian/coequalizer_is_unique.svg" style="width:45%;"/>
$\square$

<u><b>e.g.</b></u>  
- Let $R ⊆ X \times X$ be an [[Mathematics/Set Theory/Relations and Functions#^14741d|equivalence relation]] on a set $X$ with $r_{1},r_{2}\colon R \to X$ are the two projections of the inclusion $i\colon R \to X \times X$. The canonical projection $\pi\colon X\to X/R$ defined by $x\mapsto [x]$ is then a coequalizer: <img src="https://raw.githubusercontent.com/yiran-frank-mao/image_repo/master/Obsidian/coeq_set.svg" style="width:40%;"/>
  In fact, the coequalizer in $\mathsf{Set}$ of an arbitrary parallel pair of functions $f,g \colon A\to B$ can be constructed by quotienting $B$ by the equivalence relation generated by the equations $f(x) = g(x)$ for all $x ∈ A$.
- The [[Mathematics/Topology/General Topology/Constructions on Topological Spaces#^d57887|quotient map]] $q\colon X\to Y$ in $\mathsf{Top}$ is a coequalizer of the two projections $p_{1},p_{2}\colon R\to X$ of the equivalence relation $R=\{(x,y)\in X\times X\mid q(x)=q(y)\}$. In fact, all coequalizers in $\mathsf{Top}$ are quotient maps.
- Every [[Mathematics/Category Theory/Morphisms#^concept-4f86c293e68b|split epimorphism]] $r\colon B\to Q$ is a coequalizer of some pair of morphisms. In fact, if $s\colon Q\to B$ is a section of $r$, then $r$ is the coequalizer of $sr\circ q$ and $\text{id}_{B}$.
 

> [!proposition]
> 
> 



**Prop**  For every [[Free Groups and Relations#^587eee|monoid]] $M$ there are sets $G$ and $R$ and a coequalizer diagram, with $F (G)$ and $F (R)$ free, thus $M \cong F (G)/(r1 = r2)$.
