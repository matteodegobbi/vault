---
aliases:
  - vector subspace
  - linear subspace
  - subspace
tags:
  - linalg
---
> [!summary] TL;DR
> A **vector subspace** (or **linear subspace**) $U \subseteq V$ is a nonempty subset of a [[Vector Space]] $V$ that is itself a vector space under the same operations $+, \cdot$ restricted to $U$.
>
> Because $U$ inherits associativity, commutativity, and distributivity from $V$, checking if $U$ is a subspace only requires verifying **$U \neq \emptyset$ (i.e., $\mathbf{0} \in U$)** and **closure** under addition and scalar multiplication.

---

#### 1. Definition
Let $V = (V, +, \cdot)$ be a [[Vector Space]] and $U \subseteq V$ with $U \neq \emptyset$. Then $U = (U, +, \cdot)$ is a **vector subspace** (or **linear subspace**) of $V$ if $U$ is a vector space with the operations $+$ and $\cdot$ restricted to $U \times U$ and $\mathbb{R} \times U$.

We write **$U \subseteq V$** to denote that $U$ is a subspace of $V$.

---

#### 2. Subspace Test (What to Check)
Because $U \subseteq V$, the Abelian group properties (see [[Group]]), distributivity, associativity, and the outer neutral element are **automatically inherited** from $V$. You only need to verify:

1. **Nonempty (contains zero):** $U \neq \emptyset$, in particular $\mathbf{0} \in U$.
2. **Closure of $U$:**
   * **Outer operation (scaling):** $\forall \lambda \in \mathbb{R},\ \forall \boldsymbol{x} \in U : \lambda \boldsymbol{x} \in U$
   * **Inner operation (addition):** $\forall \boldsymbol{x}, \boldsymbol{y} \in U : \boldsymbol{x} + \boldsymbol{y} \in U$

> [!tip] Intuition
> Performing vector space operations on elements inside a subspace **never leaves the subspace**. In machine learning, subspaces are used, for example, in dimensionality reduction.

---

#### 3. Examples & Non-Examples

| Subset                                                                                | Subspace? | Why                                                                                                            |
| ------------------------------------------------------------------------------------- | --------- | -------------------------------------------------------------------------------------------------------------- |
| $V$ and $\{\mathbf{0}\}$                                                              | ✅         | The **trivial subspaces** of any vector space $V$                                                              |
| Solution set of $\boldsymbol{Ax} = \mathbf{0}$ ($\boldsymbol{x} \in \mathbb{R}^n$)    | ✅         | Contains $\mathbf{0}$ and is closed under $+$ and $\cdot$. Therefore it's a subspace of $\mathbb R$            |
| Intersection $\bigcap_i U_i$ of subspaces                                             | ✅         | Intersection of arbitrarily many subspaces is always a subspace                                                |
| Solution set of $\boldsymbol{Ax} = \boldsymbol{b}$ ($\boldsymbol{b} \neq \mathbf{0}$) | ❌         | Does not contain $\mathbf{0}$ (and is not closed under $+$ or $\cdot$)                                         |
| Subsets in $\mathbb{R}^2$ missing $\mathbf{0}$ or not closed                          | ❌         | Either $\mathbf{0} \notin U$, or $\boldsymbol{x} + \boldsymbol{y} \notin U$ / $\lambda\boldsymbol{x} \notin U$ |

> [!note] Connection to Homogeneous Systems
> Every subspace $U \subseteq (\mathbb{R}^n, +, \cdot)$ is the solution space of a homogeneous system of linear equations $\boldsymbol{Ax} = \mathbf{0}$ for $\boldsymbol{x} \in \mathbb{R}^n$.

---

#### Related
* [[Vector Space]]
* [[Group]]
* [[Solutions of Linear Systems]]

