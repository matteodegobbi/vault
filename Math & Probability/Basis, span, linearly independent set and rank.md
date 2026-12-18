---
aliases:
  - basis
  - generating set
  - span
  - dimension
  - rank
  - full rank
  - rank deficient
tags:
  - linalg
---
> [!summary] TL;DR
> * A **generating set** $A$ spans $V$ ($V = \operatorname{span}[A]$) if every vector in $V$ is a linear combination of vectors in $A$.
> * A **basis** $B$ of $V$ is a **minimal generating set**—equivalently, a **maximal linearly independent set**. Every vector in $V$ has a **unique** representation in $B$.
> * The **dimension** $\dim(V)$ is the number of basis vectors of $V$.
> * The **rank** $\operatorname{rk}(\boldsymbol{A})$ of a matrix $\boldsymbol{A} \in \mathbb{R}^{m \times n}$ is its number of linearly independent columns (= number of linearly independent rows).

---

#### 1. Generating Set, Span, and Basis
##### Generating Set & Span
Consider a [[Vector Space]] $V = (V, +, \cdot)$ and a set of vectors $A = \{\boldsymbol{x}_1, \dots, \boldsymbol{x}_k\} \subseteq V$.
* **Generating set:** $A$ is a **generating set** of $V$ if every vector $\boldsymbol{v} \in V$ can be expressed as a linear combination of $\boldsymbol{x}_1, \dots, \boldsymbol{x}_k$.
* **Span:** The set of all linear combinations of vectors in $A$ is the **span** of $A$. If $A$ spans $V$, we write:
  $$V = \operatorname{span}[A] \quad \text{or} \quad V = \operatorname{span}[\boldsymbol{x}_1, \dots, \boldsymbol{x}_k]$$

##### Basis
A generating set $A$ of $V$ is **minimal** if there exists no smaller subset $\tilde{A} \subsetneq A \subseteq V$ that spans $V$. Every linearly independent generating set of $V$ is minimal and is called a **basis** of $V$.

For any $B \subseteq V$ with $B \neq \emptyset$, the following statements are **equivalent**:
1. $B$ is a **basis** of $V$.
2. $B$ is a **minimal generating set** of $V$.
3. $B$ is a **maximal linearly independent set** in $V$ (adding any other vector makes it linearly dependent; see [[Linear Independence]]).
4. Every $\boldsymbol{x} \in V$ is a **unique** linear combination of vectors from $B$.

##### Dimension
* Every vector space $V$ possesses a basis $B$. Bases are **not unique**, but **all bases of $V$ have the same number of elements** (basis vectors).
* For a finite-dimensional vector space $V$, this number is the **dimension** $\dim(V)$—intuitively, the number of independent directions in $V$.
* If $U \subseteq V$ is a [[Vector Subspace]] of $V$, then $\dim(U) \le \dim(V)$, and $\dim(U) = \dim(V) \iff U = V$.

##### Determining a Basis via Gaussian Elimination
Given $U = \operatorname{span}[\boldsymbol{x}_1, \dots, \boldsymbol{x}_m] \subseteq V$:
1. Write $\boldsymbol{x}_1, \dots, \boldsymbol{x}_m$ as the **columns** of a matrix $\boldsymbol{A}$.
2. Apply **Gaussian elimination** to bring $\boldsymbol{A}$ into **row-echelon form (REF)** (see [[Gaussian Elimination]]).
3. The **pivot columns** indicate which original vectors $\boldsymbol{x}_i$ are linearly independent and form a **basis** of $U$.

> [!example] Finding a basis of a subspace in $\mathbb{R}^5$
> Given $U = \operatorname{span}[\boldsymbol{x}_1, \boldsymbol{x}_2, \boldsymbol{x}_3, \boldsymbol{x}_4] \subseteq \mathbb{R}^5$:
> $$\begin{bmatrix} 1 & 2 & 3 & -1 \\ 2 & -1 & -4 & 8 \\ -1 & 1 & 3 & -5 \\ -1 & 2 & 5 & -6 \\ -1 & -2 & -3 & 1 \end{bmatrix} \leadsto \dots \leadsto \begin{bmatrix} \mathbf{1} & 2 & 3 & -1 \\ 0 & \mathbf{1} & 2 & -2 \\ 0 & 0 & 0 & \mathbf{1} \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \end{bmatrix}$$
> Pivots are in columns $1, 2, 4$, so $\{\boldsymbol{x}_1, \boldsymbol{x}_2, \boldsymbol{x}_4\}$ is a basis of $U$ (and $\dim(U) = 3$).

---

#### 2. Rank of a Matrix
The number of linearly independent columns of a matrix $\boldsymbol{A} \in \mathbb{R}^{m \times n}$ equals the number of linearly independent rows and is called the **rank** of $\boldsymbol{A}$, denoted $\operatorname{rk}(\boldsymbol{A})$.

##### Key Properties

| Property | Statement | Meaning / Use |
| --- | --- | --- |
| **Row rank = Column rank** | $\operatorname{rk}(\boldsymbol{A}) = \operatorname{rk}(\boldsymbol{A}^\top)$ | Independent rows always equal independent columns |
| **Column space (image)** | Columns span $U \subseteq \mathbb{R}^m$ with $\dim(U) = \operatorname{rk}(\boldsymbol{A})$ | Basis = pivot columns of $\boldsymbol{A}$ via Gaussian elimination |
| **Row space** | Rows span $W \subseteq \mathbb{R}^n$ with $\dim(W) = \operatorname{rk}(\boldsymbol{A})$ | Basis found via Gaussian elimination on $\boldsymbol{A}^\top$ |
| **Invertibility** | For $\boldsymbol{A} \in \mathbb{R}^{n \times n}$: $\boldsymbol{A}$ is regular $\iff \operatorname{rk}(\boldsymbol{A}) = n$ | Square matrix is invertible iff it has full rank |
| **Solvability of $\boldsymbol{Ax} = \boldsymbol{b}$** | $\boldsymbol{Ax} = \boldsymbol{b}$ has a solution $\iff \operatorname{rk}(\boldsymbol{A}) = \operatorname{rk}(\boldsymbol{A} \mid \boldsymbol{b})$ | $\boldsymbol{b}$ lies in the column space of $\boldsymbol{A}$ |
| **Kernel / Null space** | Solution space of $\boldsymbol{Ax} = \mathbf{0}$ has dimension $n - \operatorname{rk}(\boldsymbol{A})$ | Number of free variables in $\boldsymbol{Ax} = \mathbf{0}$ |
| **Full rank** | $\operatorname{rk}(\boldsymbol{A}) = \min(m, n)$ | Largest possible rank for an $m \times n$ matrix |
| **Rank deficient** | $\operatorname{rk}(\boldsymbol{A}) < \min(m, n)$ | Columns (or rows) have linear dependencies |

> [!example] Computing rank via Gaussian elimination
> $$\boldsymbol{A} = \begin{bmatrix} 1 & 2 & 1 \\ -2 & -3 & 1 \\ 3 & 5 & 0 \end{bmatrix} \leadsto \dots \leadsto \begin{bmatrix} \mathbf{1} & 2 & 1 \\ 0 & \mathbf{1} & 3 \\ 0 & 0 & 0 \end{bmatrix}$$
> There are $2$ pivot columns (and $2$ nonzero rows), so $\operatorname{rk}(\boldsymbol{A}) = 2$. Since $\operatorname{rk}(\boldsymbol{A}) < 3$, $\boldsymbol{A}$ is **rank deficient** (and not invertible).

---

#### Related
* [[Linear Independence]]
* [[Vector Space]]
* [[Vector Subspace]]
* [[Solutions of Linear Systems]]
* [[Linear Mappings]]
