---
created: 2025-10-21
updated: 2026-12-05
---
## Introduction
Galois theory is a branch of abstract algebra that studies the symmetries of algebraic equations. It provides a deep connection between field theory and group theory, revealing the hidden structure behind the solutions of polynomial equations. In particular, all polynomials of degree higher than five do not have a general formula for roots. The theory is named after Évariste Galois, a French mathematician who made significant contributions to the field before his untimely death at the age of 20.

<img src="https://raw.githubusercontent.com/yiran-frank-mao/image_repo/master/Obsidian/intro_galois_theory.png" alt="intro_galois_theory" style="width:30%;">

## Contents

```mermaid
graph TD
    subgraph TOP[" "]
        direction LR
        G[Fields and Field Extensions] --> I[Finite Fields]
    end

    TOP --> H[Constructing Fields from Polynomials]
    H --> A
    H --> B

    A[Symmetric Polynomial, Splitting Fields and Normal Extensions] --> C[Fixed Fields and Galois Extensions]
    B[Multiple Roots and Separable Extensions] --> C

    C --> F[Cubic and Quartic Equations]
    C --> D[Kummer Extensions and Roots of Unity]
    C --> E[Radical Extensions and Solvability]

    style TOP fill:none,stroke:none

    class A,B,C,D,E,F,G,H,I internal-link;

```

## Other Resources
[Tom Leinster, Galois Theory](https://arxiv.org/abs/2408.07499)
[Math Visualized, Galois Theory Explained Simply](https://www.youtube.com/watch?v=Ct2fyigNgPY)