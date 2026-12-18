---
aliases:
  - Gaussian elimination
  - Minus-1 Trick
  - REF
  - RREF
  - linear system solutions
tags:
  - linalg
---
#linalg
### Solving Systems & Gaussian Elimination

> [!summary] TL;DR
> Any system of linear equations $\boldsymbol{Ax} = \boldsymbol{b}$ can be solved systematically in **three steps**:
> 1. Find a **particular solution** to $\boldsymbol{Ax} = \boldsymbol{b}$.
> 2. Find all solutions to the **homogeneous system** $\boldsymbol{Ax} = \mathbf{0}$.
> 3. Combine them into the **general solution**.
>
> **Gaussian elimination** uses elementary row operations on the augmented matrix $[\boldsymbol{A} \mid \boldsymbol{b}]$ to reach **Reduced Row-Echelon Form (RREF)**, from which both particular and homogeneous solutions (via the **Minus-1 Trick**) and matrix inverses ($[\boldsymbol{A} \mid \boldsymbol{I}_n] \leadsto [\boldsymbol{I}_n \mid \boldsymbol{A}^{-1}]$) can be read directly.

---

#### 1. Particular and General Solution
For a linear system $\boldsymbol{Ax} = \boldsymbol{b}$ ($\boldsymbol{A} \in \mathbb{R}^{m \times n}, \boldsymbol{b} \in \mathbb{R}^m$), let $\boldsymbol{c}_i$ denote the $i$-th column of $\boldsymbol{A}$ so that $\sum_{i=1}^n x_i \boldsymbol{c}_i = \boldsymbol{b}$.

##### The 3-Step Method
1. **Particular (special) solution $\boldsymbol{x}_p$:** Find one vector satisfying $\boldsymbol{Ax}_p = \boldsymbol{b}$.
2. **Homogeneous solutions:** Find all vectors $\boldsymbol{x}_h$ satisfying $\boldsymbol{Ax}_h = \mathbf{0}$ (non-trivial linear combinations of the columns of $\boldsymbol{A}$ that yield $\mathbf{0}$).
3. **General solution:** Combine them:
   $$\boxed{\boldsymbol{x} = \boldsymbol{x}_p + \boldsymbol{x}_h}$$
   Adding any solution of $\boldsymbol{Ax} = \mathbf{0}$ to $\boldsymbol{x}_p$ does not change $\boldsymbol{Ax}_p = \boldsymbol{b}$.

> [!note] Non-uniqueness
> Neither the **particular solution** nor the **general solution** representation is unique.

> [!example] Intuition with a simple system
> Consider:
> $$\begin{bmatrix} 1 & 0 & 8 & -4 \\ 0 & 1 & 2 & 12 \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \\ x_3 \\ x_4 \end{bmatrix} = \begin{bmatrix} 42 \\ 8 \end{bmatrix}$$
> - Particular solution: $\boldsymbol{b} = 42\boldsymbol{c}_1 + 8\boldsymbol{c}_2 \implies \boldsymbol{x}_p = \begin{bmatrix} 42 & 8 & 0 & 0 \end{bmatrix}^\top$.
> * **Homogeneous solutions:** Express the 3rd and 4th columns using the first two:
>   * $\boldsymbol{c}_3 = 8\boldsymbol{c}_1 + 2\boldsymbol{c}_2 \implies 8\boldsymbol{c}_1 + 2\boldsymbol{c}_2 - \boldsymbol{c}_3 = \mathbf{0}$
>   * $\boldsymbol{c}_4 = -4\boldsymbol{c}_1 + 12\boldsymbol{c}_2 \implies -4\boldsymbol{c}_1 + 12\boldsymbol{c}_2 - \boldsymbol{c}_4 = \mathbf{0}$
> * **General solution:**
>   $$\boldsymbol{x} = \begin{bmatrix} 42 \\ 8 \\ 0 \\ 0 \end{bmatrix} + \lambda_1 \begin{bmatrix} 8 \\ 2 \\ -1 \\ 0 \end{bmatrix} + \lambda_2 \begin{bmatrix} -4 \\ 12 \\ 0 \\ -1 \end{bmatrix}, \quad \lambda_1, \lambda_2 \in \mathbb{R}$$

---

#### 2. Elementary Transformations & Augmented Matrices
To bring any system into a simple form without changing its solution set, we write the **augmented matrix** $[\boldsymbol{A} \mid \boldsymbol{b}]$ and apply **elementary transformations** (denoted $\leadsto$):

| Operation | Action | Preserves solution set? |
| --- | --- | --- |
| **Row swap** | Exchange two equations (rows) | ✅ |
| **Row scaling** | Multiply a row by $\lambda \in \mathbb{R} \setminus \{0\}$ | ✅ |
| **Row addition** | Add a multiple of one row to another | ✅ |

---

#### 3. Row-Echelon Form (REF), RREF, and Gaussian Elimination
##### Row-Echelon Form (REF)
A matrix is in **row-echelon form** if:
1. All zero rows are at the bottom (every nonzero row is above every all-zero row).
2. Looking at nonzero rows only, the first nonzero entry from the left—the **pivot** (or **leading coefficient**)—is always **strictly to the right** of the pivot in the row above it ("staircase" structure).

* **Basic variables:** Variables corresponding to pivot columns.
* **Free variables:** Variables corresponding to non-pivot columns.
* **Particular solution from REF:** Express $\boldsymbol{b} = \sum_{i=1}^P \lambda_i \boldsymbol{p}_i$ using the pivot columns $\boldsymbol{p}_i$ (working from the rightmost pivot column to the left) and set all free variables to $0$.

##### Reduced Row-Echelon Form (RREF)
A system is in **reduced row-echelon form** (row-reduced echelon form / row canonical form) if:
1. It is in **REF**.
2. Every pivot equals **$1$**.
3. Each pivot is the **only nonzero entry in its column**.

**Gaussian elimination** is the algorithm that uses elementary transformations to bring a system of linear equations into **RREF**.

> [!warning] Inconsistency check
> If row reduction produces a row $[0, \dots, 0 \mid c]$ with $c \neq 0$ (i.e., $0 = c$), the system has **no solution**.

---

#### 4. The Minus-1 Trick (Homogeneous Solutions from RREF)
Let $\boldsymbol{A} \in \mathbb{R}^{k \times n}$ be in **RREF** with all zero rows removed. Its pivot columns $j_1, \dots, j_k$ are the standard unit vectors $\boldsymbol{e}_1, \dots, \boldsymbol{e}_k \in \mathbb{R}^k$.

##### Recipe
1. Extend $\boldsymbol{A}$ ($k \times n$) to an $n \times n$ matrix $\tilde{\boldsymbol{A}}$ by inserting $n - k$ rows of the form
   $$[0, \dots, 0, -1, 0, \dots, 0]$$
   at the positions where diagonal pivots are missing, so that every diagonal entry of $\tilde{\boldsymbol{A}}$ is either $1$ or $-1$.
2. Read off the **columns of $\tilde{\boldsymbol{A}}$ that have $-1$ on the diagonal**.
3. These $n - k$ columns form a **basis** of the solution space of $\boldsymbol{Ax} = \mathbf{0}$ (the **kernel** / **null space**).

> [!example] Minus-1 Trick
> Given the RREF matrix:
> $$\boldsymbol{A} = \begin{bmatrix} \mathbf{1} & 3 & 0 & 0 & 3 \\ 0 & 0 & \mathbf{1} & 0 & 9 \\ 0 & 0 & 0 & \mathbf{1} & -4 \end{bmatrix}$$
> Pivots are in columns $1, 3, 4$, so diagonal pivots are missing at rows/columns $2$ and $5$. Insert $-1$ rows there:
> $$\tilde{\boldsymbol{A}} = \begin{bmatrix} 1 & \color{red}{3} & 0 & 0 & \color{red}{3} \\ 0 & \color{red}{-1} & 0 & 0 & \color{red}{0} \\ 0 & \color{red}{0} & 1 & 0 & \color{red}{9} \\ 0 & \color{red}{0} & 0 & 1 & \color{red}{-4} \\ 0 & \color{red}{0} & 0 & 0 & \color{red}{-1} \end{bmatrix}$$
> Reading columns $2$ and $5$ directly gives all solutions to $\boldsymbol{Ax} = \mathbf{0}$:
> $$\boldsymbol{x} = \lambda_1 \begin{bmatrix} 3 \\ -1 \\ 0 \\ 0 \\ 0 \end{bmatrix} + \lambda_2 \begin{bmatrix} 3 \\ 0 \\ 9 \\ -4 \\ -1 \end{bmatrix}, \quad \lambda_1, \lambda_2 \in \mathbb{R}$$

---

#### 5. Computing Matrix Inverses via Gaussian Elimination
To find $\boldsymbol{A}^{-1}$ for a square invertible matrix $\boldsymbol{A} \in \mathbb{R}^{n \times n}$, solve $\boldsymbol{AX} = \boldsymbol{I}_n$ simultaneously for all columns of $\boldsymbol{X}$:
$$\boxed{[\boldsymbol{A} \mid \boldsymbol{I}_n] \leadsto \dots \leadsto [\boldsymbol{I}_n \mid \boldsymbol{A}^{-1}]}$$
Once the left block is reduced to $\boldsymbol{I}_n$ (RREF), the right block is $\boldsymbol{A}^{-1}$.

---

#### 6. Practical Algorithms for $\boldsymbol{Ax} = \boldsymbol{b}$
Assuming a solution exists (otherwise approximate via linear regression):

* **Direct inverse ($\boldsymbol{x} = \boldsymbol{A}^{-1}\boldsymbol{b}$):** Only possible if $\boldsymbol{A}$ is square and invertible.
* **Moore–Penrose pseudo-inverse:** If $\boldsymbol{A}$ has linearly independent columns:
  $$\boldsymbol{Ax} = \boldsymbol{b} \iff \boldsymbol{A}^\top\boldsymbol{Ax} = \boldsymbol{A}^\top\boldsymbol{b} \iff \boldsymbol{x} = (\boldsymbol{A}^\top\boldsymbol{A})^{-1}\boldsymbol{A}^\top\boldsymbol{b}$$
  This also gives the minimum-norm least-squares solution.
* **Gaussian elimination:** Works well up to thousands of variables (and also computes determinants, rank, linear independence, bases, and inverses), but scales **cubically** ($\mathcal{O}(n^3)$) in the number of equations—impractical for millions of variables.
* **Large-scale systems (indirect / iterative methods):** Set up an iteration $\boldsymbol{x}^{(k+1)} = \boldsymbol{C}\boldsymbol{x}^{(k)} + \boldsymbol{d}$ that reduces the residual error $\|\boldsymbol{x}^{(k+1)} - \boldsymbol{x}^*\|$ at each step:
  * **Stationary iterative methods:** Richardson, Jacobi, Gauß–Seidel, successive over-relaxation (SOR).
  * **Krylov subspace methods:** Conjugate gradients (CG), generalized minimal residual (GMRES), biconjugate gradients.

> [!warning] Numerical precision
> In practice, explicitly computing $\boldsymbol{A}^{-1}$ or the pseudo-inverse $(\boldsymbol{A}^\top\boldsymbol{A})^{-1}\boldsymbol{A}^\top$ is **generally discouraged** due to computational cost and loss of numerical precision.

---

#### 7. Quick Reference / Cheat Sheet
| Goal | Method / Form | Output |
| --- | --- | --- |
| Solve $\boldsymbol{Ax} = \boldsymbol{b}$ | $[\boldsymbol{A} \mid \boldsymbol{b}] \leadsto \text{REF / RREF}$ | Particular $\boldsymbol{x}_p$ + homogeneous $\boldsymbol{x}_h$ |
| Solve $\boldsymbol{Ax} = \mathbf{0}$ | RREF + **Minus-1 Trick** ($\tilde{\boldsymbol{A}}$) | Basis of kernel / null space |
| Compute $\boldsymbol{A}^{-1}$ | $[\boldsymbol{A} \mid \boldsymbol{I}_n] \leadsto [\boldsymbol{I}_n \mid \boldsymbol{A}^{-1}]$ | Inverse on the right-hand side |
| Huge sparse systems | Stationary iterative or Krylov methods | Convergent approximation $\boldsymbol{x}^{(k)} \to \boldsymbol{x}^*$ |

---

#### Related
* [[2.1 Systems of Linear Equations]]
* [[2.2 Matrices]]
* [[2.5 Linear Independence]]
* [[2.6 Basis and Rank]]
* [[2.7 Linear Mappings]]