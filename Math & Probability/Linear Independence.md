---
aliases:
  - linear independence
  - linear dependence
  - linear combination
tags:
  - linalg
---
> [!summary] TL;DR
> A **linear combination** of vectors $\boldsymbol{x}_1, \dots, \boldsymbol{x}_k \in V$ is any vector $\boldsymbol{v} = \sum_{i=1}^k \lambda_i \boldsymbol{x}_i \in V$ ($\lambda_i \in \mathbb{R}$).
> * **Linearly independent:** $\mathbf{0} = \sum_{i=1}^k \lambda_i \boldsymbol{x}_i$ holds **only** for the trivial solution $\lambda_1 = \dots = \lambda_k = 0$.
> * **Linearly dependent:** there exists a **non-trivial** solution (at least one $\lambda_i \neq 0$).
>
> Intuitively, linearly independent vectors have **no redundancy**—removing any vector from the set loses something.

---

#### 1. Linear Combinations & Definition
Consider a [[Vector Space]] $V$ and a finite set of vectors $\boldsymbol{x}_1, \dots, \boldsymbol{x}_k \in V$.

##### Linear Combination
Every $\boldsymbol{v} \in V$ of the form
$$\boldsymbol{v} = \lambda_1\boldsymbol{x}_1 + \dots + \lambda_k\boldsymbol{x}_k = \sum_{i=1}^k \lambda_i\boldsymbol{x}_i \in V, \quad \lambda_1, \dots, \lambda_k \in \mathbb{R}$$
is a **linear combination** of $\boldsymbol{x}_1, \dots, \boldsymbol{x}_k$.

Note that $\mathbf{0}$ can always be written as the trivial linear combination $\mathbf{0} = \sum_{i=1}^k 0\boldsymbol{x}_i$.

##### Linear (In)dependence
Consider the equation
$$\mathbf{0} = \sum_{i=1}^k \lambda_i\boldsymbol{x}_i$$
* **Linearly dependent:** there exists a **non-trivial** linear combination with at least one $\lambda_i \neq 0$.
* **Linearly independent:** **only** the trivial solution exists, i.e., $\lambda_1 = \dots = \lambda_k = 0$.

> [!example] Geometric intuition (Nairobi → Kigali)
> To describe Kigali from Nairobi on a 2D plane:
> * *"506 km Northwest (to Kampala), then 374 km Southwest"* → **linearly independent** (neither vector can be written using the other).
> * Adding *"751 km West"* → **linearly dependent**, because this third vector is a linear combination of the first two and adds redundant information.

---

#### 2. Useful Properties & Quick Checks
* ==🟠**Zero or duplicate vectors:** If at least one $\boldsymbol{x}_i = \mathbf{0}$, or if two vectors are identical, the set is **linearly dependent**.==
* **Dichotomy:** $k$ vectors are either linearly dependent or linearly independent—there is no third option.
* **Redundancy equivalence:** A set of nonzero vectors $\{\boldsymbol{x}_1, \dots, \boldsymbol{x}_k\}$ ($k \ge 2$) is linearly dependent **if and only if** at least one vector is a linear combination of the others (in particular, if $\boldsymbol{x}_i = \lambda\boldsymbol{x}_j$ for some $\lambda \in \mathbb{R}$).
* **More vectors than generators:** In a vector space $V$, $m$ linear combinations of $k$ vectors $\boldsymbol{x}_1, \dots, \boldsymbol{x}_k$ are **linearly dependent if $m > k$**.

---

#### 3. Checking Linear Independence via Gaussian Elimination
To test whether $\boldsymbol{x}_1, \dots, \boldsymbol{x}_k \in V$ are linearly independent:
1. Write $\boldsymbol{x}_1, \dots, \boldsymbol{x}_k$ as the **columns** of a matrix $\boldsymbol{A}$.
2. Apply **Gaussian elimination** **row-echelon form (REF)** (RREF is unnecessary here; see [[Solutions of Linear Systems]] and [[Gaussian Elimination]]).
3. Inspect the columns:
   * **Pivot columns** indicate vectors that are linearly independent of the columns to their left.
   * **Non-pivot columns** can be expressed as linear combinations of the pivot columns to their left.

$$\boxed{\text{All columns are pivot columns} \iff \boldsymbol{x}_1, \dots, \boldsymbol{x}_k \text{ are linearly independent}}$$

If there is at least one non-pivot column, the vectors are **linearly dependent**.

> [!example] Checking vectors in $\mathbb{R}^4$
> Test $\boldsymbol{x}_1 = \begin{bmatrix} 1 \\ 2 \\ -3 \\ 4 \end{bmatrix},\ \boldsymbol{x}_2 = \begin{bmatrix} 1 \\ 1 \\ 0 \\ 2 \end{bmatrix},\ \boldsymbol{x}_3 = \begin{bmatrix} -1 \\ -2 \\ 1 \\ 1 \end{bmatrix}$ by solving $\lambda_1\boldsymbol{x}_1 + \lambda_2\boldsymbol{x}_2 + \lambda_3\boldsymbol{x}_3 = \mathbf{0}$:
> $$\begin{bmatrix} 1 & 1 & -1 \\ 2 & 1 & -2 \\ -3 & 0 & 1 \\ 4 & 2 & 1 \end{bmatrix} \leadsto \dots \leadsto \begin{bmatrix} \mathbf{1} & 1 & -1 \\ 0 & \mathbf{1} & 0 \\ 0 & 0 & \mathbf{1} \\ 0 & 0 & 0 \end{bmatrix}$$
> Every column is a pivot column, so only $\lambda_1 = \lambda_2 = \lambda_3 = 0$ solves the system $\implies$ $\boldsymbol{x}_1, \boldsymbol{x}_2, \boldsymbol{x}_3$ are **linearly independent**.

---

#### 4. Linear Independence of Linear Combinations
Suppose $\boldsymbol{b}_1, \dots, \boldsymbol{b}_k \in V$ are linearly independent, and define $m$ linear combinations $\boldsymbol{x}_j = \sum_{i=1}^k \lambda_{ij}\boldsymbol{b}_i = \boldsymbol{B}\boldsymbol{\lambda}_j$ ($j = 1, \dots, m$), where $\boldsymbol{B} = [\boldsymbol{b}_1, \dots, \boldsymbol{b}_k]$.

Testing $\sum_{j=1}^m \psi_j\boldsymbol{x}_j = \mathbf{0}$ gives:
$$\sum_{j=1}^m \psi_j\boldsymbol{x}_j = \sum_{j=1}^m \psi_j\boldsymbol{B}\boldsymbol{\lambda}_j = \boldsymbol{B}\sum_{j=1}^m \psi_j\boldsymbol{\lambda}_j$$
Therefore, $\{\boldsymbol{x}_1, \dots, \boldsymbol{x}_m\}$ are **linearly independent if and only if** the coefficient vectors $\{\boldsymbol{\lambda}_1, \dots, \boldsymbol{\lambda}_m\}$ are **linearly independent**.

---

#### Related
* [[Vector Space]]
* [[Vector Subspace]]
* [[Solutions of Linear Systems]]
* [[Gaussian Elimination]]
* [[Basis, span, linearly independent set and rank]]
