---
aliases:
  - vector space
  - inner operation
  - outer operation
tags:
  - linalg
---
> [!summary] TL;DR
> A real-valued **vector space** $V = (V, +, \cdot)$ is a set $V$ equipped with:
> * an **inner operation** $+ : V \times V \to V$ (**vector addition**), making $(V, +)$ an Abelian group (see [[Group]])
> * an **outer operation** $\cdot : \mathbb{R} \times V \to V$ (**multiplication by scalars** / scaling)
>
> Subsets of $V$ that remain closed under these operations form a [[Vector Subspace]].

---

#### 1. Definition & Axioms
A real-valued **vector space** $V = (V, +, \cdot)$ is a set $V$ with two operations $+ : V \times V \to V$ and $\cdot : \mathbb{R} \times V \to V$ satisfying:

| Axiom                        | Statement                                                                                                                                                                               | Meaning                                                                                                                    |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **Abelian group**            | $(V, +)$ is an Abelian group                                                                                                                                                            | Addition is closed, associative, commutative, with zero vector $\mathbf{0}$ and inverses $-\boldsymbol{x}$ (see [[Group]]) |
| **Distributivity (vectors)** | $\forall \lambda \in \mathbb{R},\ \boldsymbol{x}, \boldsymbol{y} \in V : \lambda \cdot (\boldsymbol{x} + \boldsymbol{y}) = \lambda \cdot \boldsymbol{x} + \lambda \cdot \boldsymbol{y}$ | Scaling distributes over vector addition                                                                                   |
| **Distributivity (scalars)** | $\forall \lambda, \psi \in \mathbb{R},\ \boldsymbol{x} \in V : (\lambda + \psi) \cdot \boldsymbol{x} = \lambda \cdot \boldsymbol{x} + \psi \cdot \boldsymbol{x}$                        | Scalar addition distributes over scaling                                                                                   |
| **Associativity (outer)**    | $\forall \lambda, \psi \in \mathbb{R},\ \boldsymbol{x} \in V : \lambda \cdot (\psi \cdot \boldsymbol{x}) = (\lambda\psi) \cdot \boldsymbol{x}$                                          | Sequential scaling matches scalar multiplication                                                                           |
| **Neutral element (outer)**  | $\forall \boldsymbol{x} \in V : 1 \cdot \boldsymbol{x} = \boldsymbol{x}$                                                                                                                | Scaling by $1$ leaves vectors unchanged                                                                                    |

* **Vectors:** elements $\boldsymbol{x} \in V$; the neutral element of $(V, +)$ is the **zero vector** $\mathbf{0} = [0, \dots, 0]^\top$.
* **Scalars:** elements $\lambda \in \mathbb{R}$.
* **Shorthand:** $V$ denotes $(V, +, \cdot)$ when $+$ and $\cdot$ are the standard operations.

> [!warning] Terminology pitfalls
> * **Inner/outer operations** (addition and scaling) have **nothing to do with** inner/outer products.
> * **Multiplication by scalars** ($\lambda \cdot \boldsymbol{x}$) is **not** a *scalar product* ($\boldsymbol{a}^\top \boldsymbol{b} \in \mathbb{R}$).

> [!note] Vector Spaces over fields
> In this note we define vector spaces with outer operations over scalars in $\mathbb R$, however the general definition of Vector Space considers any field $\mathbb F$.

---

#### 2. Standard Examples & Column Convention
* **$\mathbb{R}^n$ ($n \in \mathbb{N}$):** componentwise addition and scalar multiplication.
* **$\mathbb{R}^{m \times n}$ ($m, n \in \mathbb{N}$):** elementwise matrix addition and scalar multiplication (equivalent to $\mathbb{R}^{mn}$).
* **$\mathbb{C}$:** complex numbers with standard addition.

> [!note] Column vs. Row Vectors
> $\mathbb{R}^n$ and $\mathbb{R}^{n \times 1}$ are identified so $n$-tuples are written as **column vectors** $\boldsymbol{x} = [x_1, \dots, x_n]^\top$ by default. **Row vectors** ($\mathbb{R}^{1 \times n}$) are distinguished and written as the transpose $\boldsymbol{x}^\top$ to avoid confusion with matrix multiplication.

---

#### Related
* [[Group]]
* [[Vector Subspace]]
