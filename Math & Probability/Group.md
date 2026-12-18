---
aliases:
  - group
  - abelian group
  - general linear group
tags:
  - linalg
---
> [!summary] TL;DR
> A **group** $\mathcal{G} := (G, \otimes)$ is a set $G$ equipped with an operation $\otimes : G \times G \to G$ that satisfies **closure**, **associativity**, a **neutral element**, and **inverse elements**.
> * If $\otimes$ is also **commutative** ($x \otimes y = y \otimes x$), $\mathcal{G}$ is an **Abelian group**.
> * **Vector spaces** $(V, +, \cdot)$ are built on top of Abelian groups: $(V, +)$ must be an Abelian group.

---

#### 1. Definition & Axioms
Given a set $G$ and an operation $\otimes : G \times G \to G$, $\mathcal{G} := (G, \otimes)$ is a **group** if:

| Axiom | Statement | Meaning |
| --- | --- | --- |
| **Closure** | $\forall x, y \in G : x \otimes y \in G$ | Applying $\otimes$ never leaves $G$ |
| **Associativity** | $\forall x, y, z \in G : (x \otimes y) \otimes z = x \otimes (y \otimes z)$ | Grouping doesn't matter |
| **Neutral element** | $\exists e \in G\ \forall x \in G : x \otimes e = x \text{ and } e \otimes x = x$ | An "identity" element exists |
| **Inverse element** | $\forall x \in G\ \exists y \in G : x \otimes y = e \text{ and } y \otimes x = e$ | Every element can be "undone" (written $x^{-1}$) |

If additionally **commutativity** holds:
$$\forall x, y \in G : x \otimes y = y \otimes x$$
then $(G, \otimes)$ is called an **Abelian group**.

> [!warning] Inverse notation
> $x^{-1}$ denotes the inverse **with respect to $\otimes$**—it does **not** necessarily mean $\frac{1}{x}$ (e.g., under $+$, the inverse of $x$ is $-x$).

---

#### 2. Examples & Non-Examples

| Set & Operation | Group? | Abelian? | Why / Details |
| --- | --- | --- | --- |
| $(\mathbb{Z}, +)$ | ✅ | ✅ | Standard integer addition |
| $(\mathbb{N}_0, +)$ | ❌ | — | Has neutral element $0$, but **inverses are missing** |
| $(\mathbb{Z}, \cdot)$ | ❌ | — | Has neutral element $1$, but **inverses missing** for $z \neq \pm 1$ |
| $(\mathbb{R}, \cdot)$ | ❌ | — | **$0$ has no inverse** |
| $(\mathbb{R} \setminus \{0\}, \cdot)$ | ✅ | ✅ | Removing $0$ restores all inverses |
| $(\mathbb{R}^n, +)$, $(\mathbb{Z}^n, +)$ | ✅ | ✅ | Componentwise $+$; $e = (0,\dots,0)$, $x^{-1} = (-x_1,\dots,-x_n)$ |
| $(\mathbb{R}^{m \times n}, +)$ | ✅ | ✅ | Componentwise matrix addition |
| $GL(n, \mathbb{R})$ | ✅ | ❌ | Regular (invertible) $n \times n$ matrices under $\cdot$; **not commutative** |

---

#### 3. General Linear Group $GL(n, \mathbb{R})$
Under standard matrix multiplication $(\mathbb{R}^{n \times n}, \cdot)$:
* **Closure & associativity** hold by definition of matrix multiplication.
* **Neutral element:** the identity matrix $\boldsymbol{I}_n$.
* **Inverse element:** exists if and only if $\boldsymbol{A}$ is **regular (invertible)** ($\boldsymbol{A}^{-1}$).

The set of all invertible matrices $\boldsymbol{A} \in \mathbb{R}^{n \times n}$ with matrix multiplication forms the **general linear group $GL(n, \mathbb{R})$**. Because matrix multiplication is not commutative, $GL(n, \mathbb{R})$ is **not Abelian**.

---

#### Related
* [[Vector Space]]
