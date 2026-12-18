---
aliases:
tags:
  - "#linalg"
---

> [!summary] TL;DR
> For a linear map $\phi(x) = Ax$ with $A \in \mathbb{R}^{m \times n}$, the **Rank-Nullity Theorem** ($\text{rank}(A) + \dim(\ker A) = n$) governs both invertibility and geometric behavior:
>
> - **Injective ($\dim \ker A = 0 \iff \text{rank}(A) = n$):** Requires $m \ge n$ (tall or square). Guarantees a **left inverse** ($BA = I_n$).
> - **Surjective ($\text{rank}(A) = m$):** Requires $m \le n$ (wide or square). Guarantees a **right inverse** ($AB = I_m$).
> - **Invertible (Bijective):** Requires **both** conditions simultaneously, forcing $m = n$ (**square**) and $\text{rank}(A) = n$ so $A^{-1}A = AA^{-1} = I_n$.
>If $A$ is a square matrix then it's either both injective and surjective (when $\det(A) \ne 0$, and it is also invertible) or alternatively it is neither injective nor surjective (singular/noninvertible, with $\det(A) = 0$)


Consider a linear map $\phi: \mathbb{R}^n \to \mathbb{R}^m$ defined by $\phi(x) = Ax$, where $A \in \mathbb{R}^{m \times n}$ ($m$ rows, $n$ columns).

---

## 1. The Rank–Nullity Theorem

The fundamental constraint governing any linear map is the **Rank–Nullity Theorem**:

$$\text{rank}(A) + \text{nullity}(A) = n$$

* **$\text{rank}(A)$**: Dimension of the column space $\text{Im}(\phi)$ (number of linearly independent columns/rows).
* **$\text{nullity}(A)$**: Dimension of the kernel $\ker(\phi) = \{x \in \mathbb{R}^n : Ax = 0\}$.
* **Universal Upper Bound**: Since rank cannot exceed the number of rows or columns:
  $$\text{rank}(A) \le \min(m, n)$$

---

## 2. Injectivity vs. Surjectivity

### Injectivity (One-to-One)
A linear map $\phi$ is **injective** if distinct inputs always produce distinct outputs ($Ax_1 = Ax_2 \implies x_1 = x_2$).

* **Condition:** $\ker(\phi) = \{0\}$, meaning $\text{nullity}(A) = 0$.
* **Rank Requirement:** By Rank–Nullity, $\text{rank}(A) = n$ (**full column rank**).
* **Dimension Constraint:** Since $\text{rank}(A) \le m$, we must have:
  $$m \ge n$$
* **Takeaway:** A **tall** matrix ($m \gt n$) **can** be injective (e.g., $A = \begin{pmatrix} 1 \\ 0 \end{pmatrix}$ maps $\mathbb{R}^1 \to \mathbb{R}^2$ injectively). A **wide** matrix ($m \lt n$) can **never** be injective because $\text{nullity}(A) = n - \text{rank}(A) \ge n - m \gt 0$.

### Surjectivity (Onto)
A linear map $\phi$ is **surjective** if its image covers the entire codomain ($\text{Im}(\phi) = \mathbb{R}^m$).

* **Condition:** The columns of $A$ span all of $\mathbb{R}^m$.
* **Rank Requirement:** $\text{rank}(A) = m$ (**full row rank**).
* **Dimension Constraint:** Since $\text{rank}(A) \le n$, we must have:
  $$m \le n$$
* **Takeaway:** A **tall** matrix ($m \gt n$) can **never** be surjective because $\text{rank}(A) \le n \lt m$. Geometrically, an $n$-dimensional subspace cannot fill a higher-dimensional space $\mathbb{R}^m$.

---

## 3. Summary by Matrix Shape

| Matrix Shape | Dimensions | Can it be Injective? | Can it be Surjective? | One-Sided Inverse (if full rank) |
| :--- | :---: | :---: | :---: | :--- |
| **Tall** | $m \gt n$ | **Yes** (if $\text{rank}(A) = n$) | **No** ($\text{rank}(A) \le n \lt m$) | **Left inverse** ($BA = I_n$) |
| **Wide** | $m \lt n$ | **No** ($\text{nullity}(A) \ge n - m \gt 0$) | **Yes** (if $\text{rank}(A) = m$) | **Right inverse** ($AB = I_m$) |
| **Square** | $m = n$ | **Yes** (if $\text{rank}(A) = n$) | **Yes** (if $\text{rank}(A) = n$) | **Two-sided inverse** ($A^{-1}$) |

---

## 4. Why an Invertible Matrix Must Be Square

A matrix $A$ is **invertible** if there exists a matrix $A^{-1}$ that undoes $A$ from **both sides**:

$$A^{-1}A = I_n \quad \text{and} \quad AA^{-1} = I_m$$

This corresponds to $\phi$ being a **bijection** (both injective and surjective):

1. **Left inverse ($BA = I_n$) requires injectivity:** To uniquely recover every input $x$ from $Ax$, no information can be lost ($\text{nullity}(A) = 0$), which requires $m \ge n$.
2. **Right inverse ($AB = I_m$) requires surjectivity:** To reach every target $b \in \mathbb{R}^m$ via $A(Bb) = b$, the image must cover $\mathbb{R}^m$ ($\text{rank}(A) = m$), which requires $m \le n$.

Combining both requirements in the Rank–Nullity Theorem forces the dimensions to match:

$$\underbrace{\text{rank}(A)}_{m} + \underbrace{\text{nullity}(A)}_{0} = n \implies m = n$$

### Intuition for Non-Square Full-Rank Matrices
* **Tall ($m \gt n$) $\implies$ Left inverse only:** You can uniquely recover $x$ from $Ax$ (e.g., via the pseudoinverse $A^+ = (A^T A)^{-1}A^T$), because no two inputs collide. However, there is no right inverse because most vectors in $\mathbb{R}^m$ lie outside the column space of $A$.
* **Wide ($m \lt n$) $\implies$ Right inverse only:** You can always find *at least one* input $x$ for every target $b \in \mathbb{R}^m$ (e.g., via $A^+ = A^T(AA^T)^{-1}$). However, there is no left inverse because infinitely many inputs map to the same output.
