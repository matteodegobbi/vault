---
aliases: [general solution, particular solution, linear systems, kernel and image, null space, column space]
tags: [linalg]
---
#linalg

# Solutions of Linear Systems

> [!summary] TL;DR
> For a linear system $Ax = b$ with $A \in \mathbb{R}^{m \times n}$ and associated linear mapping $\Phi : \mathbb{R}^n \to \mathbb{R}^m,\; x \mapsto Ax$:
> - **Existence** is governed by the **image** (column space): a solution exists $\iff b \in \operatorname{Im}(\Phi)$.
> - **Uniqueness** is governed by the **kernel** (null space): a solution is unique $\iff \ker(\Phi) = \{0\}$.
> - **Structure of all solutions** (the **general solution**):
> $$\boxed{\mathcal{S} = x_p + \ker(\Phi) = \{x_p + x_h : x_h \in \ker(\Phi)\}}$$
> where $x_p$ is any single **particular solution** ($Ax_p = b$) and $x_h$ ranges over all **homogeneous solutions** ($Ax_h = 0$).

---

## 1. Linear systems as linear mappings

A system of $m$ linear equations in $n$ unknowns is written compactly as
$$Ax = b, \qquad A \in \mathbb{R}^{m \times n},\; x \in \mathbb{R}^n,\; b \in \mathbb{R}^m.$$

We can view $A$ as the transformation matrix of a **linear mapping** (with respect to the standard bases):
$$\Phi : \mathbb{R}^n \to \mathbb{R}^m, \qquad \Phi(x) = Ax.$$

Writing $A = [a_1, \dots, a_n]$ in terms of its columns, the system asks for weights $x_1, \dots, x_n$ such that
$$x_1 a_1 + x_2 a_2 + \dots + x_n a_n = b.$$

- If $b = 0$, the system $Ax = 0$ is called **homogeneous** (it always has at least the trivial solution $x = 0$).
- If $b \neq 0$, the system $Ax = b$ is called **inhomogeneous**.

---

## 2. Image and kernel: existence and uniqueness

The two fundamental subspaces associated with $\Phi(x) = Ax$ completely determine how many solutions $Ax = b$ has.

| Subspace                 | Definition                                                                                     | Lives in                  | Dimension                  | Role for $Ax = b$                                                        |
| ------------------------ | ---------------------------------------------------------------------------------------------- | ------------------------- | -------------------------- | ------------------------------------------------------------------------ |
| **Image / Column space** | $\operatorname{Im}(\Phi) = \{Ax : x \in \mathbb{R}^n\} = \operatorname{span}[a_1, \dots, a_n]$ | $\mathbb{R}^m$ (codomain) | $\operatorname{rk}(A)$     | **Existence:** $Ax = b$ is solvable $\iff b \in \operatorname{Im}(\Phi)$ |
| **Kernel / Null space**  | $\ker(\Phi) = \{x \in \mathbb{R}^n : Ax = 0\}$                                                 | $\mathbb{R}^n$ (domain)   | $n - \operatorname{rk}(A)$ | **Uniqueness:** solution is unique $\iff \ker(\Phi) = \{0\}$             |

### Existence via the image
A solution exists if and only if $b$ can be "reached" by $\Phi$, i.e., $b$ is a linear combination of the columns of $A$:
$$b \in \operatorname{Im}(\Phi) \iff \operatorname{rk}(A) = \operatorname{rk}(A \mid b).$$

### Uniqueness via the kernel
$\Phi$ is **injective** (one-to-one) if and only if $\ker(\Phi) = \{0\}$. When $\ker(\Phi)$ contains non-zero vectors, adding any of them to a solution produces another valid solution, yielding infinitely many solutions.

### Rank–Nullity Theorem
The dimensions of the kernel and image always sum to the dimension of the domain:
$$\boxed{\dim(\ker(\Phi)) + \dim(\operatorname{Im}(\Phi)) = n}$$
Equivalently, $\dim(\ker(\Phi)) = n - \operatorname{rk}(A)$, which equals the number of **free variables** (non-pivot columns).

> [!tip] Underdetermined systems ($m < n$)
> Whenever there are more unknowns than equations, $\operatorname{rk}(A) \le m < n$, so $\dim(\ker(\Phi)) \ge 1$. Thus $Ax = 0$ always has infinitely many solutions, and $Ax = b$ can never have a *unique* solution (only $0$ or $\infty$).

In the [[Injectivity, Surjectivity and Invertibility of Linear Functions]] note considerations on why an invertible matrix must be square in relation to rank-nullity theorem.

---

## 3. Particular and general solutions

When $b \in \operatorname{Im}(\Phi)$, the entire solution set is built from two pieces:

### 3.1 Particular solution ($x_p$)
A **particular solution** (or *special solution*) is **any single vector** $x_p \in \mathbb{R}^n$ satisfying $Ax_p = b$.
- It only needs to work once—it does not describe all solutions.
- It is **not unique** whenever $\ker(\Phi) \neq \{0\}$; any valid solution can play the role of $x_p$.

### 3.2 General solution ($\mathcal{S}$)
The **general solution** is the complete set of all vectors $x \in \mathbb{R}^n$ satisfying $Ax = b$:
$$\mathcal{S} = \{x_p + x_h : x_h \in \ker(\Phi)\} = x_p + \ker(\Phi).$$

> [!proof]- Why every solution has the form $x_p + x_h$
> 1. **($\supseteq$)** Let $x_h \in \ker(\Phi)$, so $Ax_h = 0$. By linearity:
>    $$A(x_p + x_h) = Ax_p + Ax_h = b + 0 = b.$$
>    Hence $x_p + x_h$ is a solution.
> 2. **($\subseteq$)** Let $x$ be *any* solution to $Ax = b$. Define $x_h := x - x_p$. Then:
>    $$Ax_h = A(x - x_p) = Ax - Ax_p = b - b = 0 \implies x_h \in \ker(\Phi).$$
>    Therefore $x = x_p + x_h \in x_p + \ker(\Phi)$. $\blacksquare$

---

## 4. Geometry: affine subspaces

- The kernel $\ker(\Phi)$ is a **vector subspace** of $\mathbb{R}^n$: it always passes through the origin $0$.
- The general solution $\mathcal{S} = x_p + \ker(\Phi)$ is an **affine subspace** of $\mathbb{R}^n$ of dimension $n - \operatorname{rk}(A)$:
  - $x_p$ is the **support point** (the shift away from the origin).
  - $\ker(\Phi)$ is the **direction space**.

Geometrically, the solution set of $Ax = b$ is simply the kernel **translated** by $x_p$ (e.g., a point, a line, a plane, or a hyperplane parallel to $\ker(\Phi)$).

> [!note] Homogeneous = special case
> When $b = 0$, we can choose $x_p = 0$, so the affine subspace passes through the origin and reduces to the vector subspace $\ker(\Phi)$.

---

## 5. How to compute them

1. **Reduce to RREF:** Apply [[Gaussian Elimination]] to the augmented matrix $[A \mid b]$ to obtain reduced row-echelon form.
   - Check consistency: if any row reads $[0 \;\cdots\; 0 \mid c]$ with $c \neq 0$, then $b \notin \operatorname{Im}(\Phi)$ and there is **no solution**.
2. **Find a particular solution $x_p$:** Set all **free variables** (non-pivot columns) to $0$ and read off the **basic variables** (pivot columns) directly from the right-hand side.
3. **Find a basis of $\ker(\Phi)$:** Express each non-pivot column as a linear combination of the pivot columns, or use the **Minus-1 Trick**:
   - Insert rows of the form $[0, \dots, 0, -1, 0, \dots, 0]$ into the RREF of $A$ so that every diagonal entry is either $1$ or $-1$.
   - The columns containing $-1$ on the diagonal form a **basis of $\ker(\Phi)$**.
4. **Combine:** Write $x = x_p + \sum_{j=1}^{n - \operatorname{rk}(A)} \lambda_j v_j$ with $\lambda_j \in \mathbb{R}$.

---

## 6. Worked example

Consider $Ax = b$ with $A \in \mathbb{R}^{2 \times 4}$ already in RREF:
$$\begin{bmatrix} 1 & 0 & 8 & -4 \\ 0 & 1 & 2 & 12 \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \\ x_3 \\ x_4 \end{bmatrix} = \begin{bmatrix} 42 \\ 8 \end{bmatrix}.$$

- **Image & existence:** The first two columns are $e_1, e_2 \in \mathbb{R}^2$, so $\operatorname{Im}(\Phi) = \mathbb{R}^2$ and $\operatorname{rk}(A) = 2$. Every $b \in \mathbb{R}^2$ has a solution.
- **Dimension of kernel:** By Rank–Nullity, $\dim(\ker(\Phi)) = 4 - 2 = 2$.

### Step 1: Particular solution ($x_p$)
Set the free variables $x_3 = 0, x_4 = 0$ and read off $x_1 = 42, x_2 = 8$:
$$x_p = \begin{bmatrix} 42 \\ 8 \\ 0 \\ 0 \end{bmatrix}.$$

### Step 2: Kernel basis via the Minus-1 Trick
Extend $A$ to a $4 \times 4$ matrix $\tilde{A}$ by inserting $-1$ rows for the missing diagonal pivots (rows 3 and 4):
$$\tilde{A} = \begin{bmatrix} 1 & 0 & \mathbf{8} & \mathbf{-4} \\ 0 & 1 & \mathbf{2} & \mathbf{12} \\ 0 & 0 & \mathbf{-1} & 0 \\ 0 & 0 & 0 & \mathbf{-1} \end{bmatrix}.$$
Reading the columns with $-1$ on the diagonal gives:
$$\ker(\Phi) = \operatorname{span}\!\left[\begin{bmatrix} 8 \\ 2 \\ -1 \\ 0 \end{bmatrix},\; \begin{bmatrix} -4 \\ 12 \\ 0 \\ -1 \end{bmatrix}\right].$$

### Step 3: General solution
$$\mathcal{S} = \left\{ x \in \mathbb{R}^4 : x = \begin{bmatrix} 42 \\ 8 \\ 0 \\ 0 \end{bmatrix} + \lambda_1 \begin{bmatrix} 8 \\ 2 \\ -1 \\ 0 \end{bmatrix} + \lambda_2 \begin{bmatrix} -4 \\ 12 \\ 0 \\ -1 \end{bmatrix},\; \lambda_1, \lambda_2 \in \mathbb{R} \right\}.$$
Geometrically, $\mathcal{S}$ is a $2$-dimensional affine plane in $\mathbb{R}^4$.

---

## 7. Quick reference / cheat sheet

| Case | $b \in \operatorname{Im}(\Phi)$? | $\ker(\Phi)$ | Rank condition | Geometric shape in $\mathbb{R}^n$ |
|---|---|---|---|---|
| **No solution** | ❌ | any | $\operatorname{rk}(A) < \operatorname{rk}(A \mid b)$ | Empty set $\emptyset$ |
| **Unique solution** | ✅ | $\{0\}$ | $\operatorname{rk}(A) = \operatorname{rk}(A \mid b) = n$ | Single point $\{x_p\}$ |
| **Infinitely many** | ✅ | $\dim = n - \operatorname{rk}(A) \ge 1$ | $\operatorname{rk}(A) = \operatorname{rk}(A \mid b) < n$ | Affine subspace $x_p + \ker(\Phi)$ |

---

## 8. Common pitfalls

- **Assuming $x_p$ is unique:** Any solution $x_p' \in \mathcal{S}$ gives the exact same general solution ($x_p' + \ker(\Phi) = x_p + \ker(\Phi)$).
- **Calling $\mathcal{S}$ a vector subspace:** For $b \neq 0$, $0 \notin \mathcal{S}$, so $\mathcal{S}$ is an **affine subspace**, not a vector subspace.
- **Mixing up $\mathbb{R}^n$ and $\mathbb{R}^m$:** $\ker(\Phi) \subseteq \mathbb{R}^n$ (width of $A$), while $\operatorname{Im}(\Phi) \subseteq \mathbb{R}^m$ (height of $A$).
- **Overloaded term "kernel":** In linear algebra, *kernel* = null space $\ker(\Phi)$. In ML, *kernel* can also refer to a positive-definite kernel function $k(x, y)$ (SVMs/RKHS) or a smoothing kernel (KDE).

---

## Related
- [[Linear Mappings]]
- [[Gaussian Elimination]]
- [[Rank-Nullity Theorem]]
- [[Affine Subspaces]]
- [[Vector Subspaces]]