---
title: "Moore–Penrose Pseudoinverse"
date: 2026-11-30
permalink: /posts/inverse/
tags:
  - Linear Algebra
---

Calculating the Moore–Penrose Pseudoinverse via SVD

# Calculating the Moore–Penrose Pseudoinverse via SVD

## 1. Problem setup

Given $A \in \mathbb{R}^{m\times n}$ and $y \in \mathbb{R}^m$, we want $x \in \mathbb{R}^n$ such that

$$
Ax = y.
$$

If $m = n$ and $A$ is invertible, the unique solution is $x = A^{-1}y$. In general a solution may not exist or may not be unique, so we look for a generalized inverse $A^+$.

## 2. Definition of the Moore–Penrose pseudoinverse

A matrix $A^+ \in \mathbb{R}^{n\times m}$ is the **Moore–Penrose pseudoinverse** of $A \in \mathbb{R}^{m\times n}$ if it satisfies the four **Penrose conditions**:

1. $AA^+A = A$
2. $A^+AA^+ = A^+$
3. $(AA^+)^\top = AA^+$
4. $(A^+A)^\top = A^+A$

For every real matrix $A$, $A^+$ exists and is unique. The SVD gives a constructive proof of existence.

## 3. Singular value decomposition

**Definition (orthonormal vectors).** A set $\{q_1,\dots,q_n\}$ is orthonormal if

$$
q_i^\top q_j =
\begin{cases}
0, & i \neq j,\\
1, & i = j.
\end{cases}
$$

**Definition (orthonormal matrix).** $Q = [q_1, \dots, q_n]$ is orthonormal if $Q^\top Q = I_n$.

**Theorem (SVD).** Let $A \in \mathbb{R}^{m\times n}$ with $\operatorname{rank}(A) = r$. Then there exist orthonormal matrices $U \in \mathbb{R}^{m\times m}$, $V \in \mathbb{R}^{n\times n}$ and a rectangular matrix $\Sigma \in \mathbb{R}^{m\times n}$ such that

$$
A = U\Sigma V^\top, \qquad U^\top U = UU^\top = I_m, \qquad V^\top V = VV^\top = I_n,
$$

where

$$
\Sigma =
\begin{pmatrix}
\Sigma_r & 0\\
0 & 0
\end{pmatrix},
\qquad
\Sigma_r = \operatorname{diag}(\sigma_1,\dots,\sigma_r), \quad \sigma_1 \ge \cdots \ge \sigma_r > 0.
$$

Useful identities:

- $AV = U\Sigma$
- $A^\top A = V\,\Sigma^\top\Sigma\,V^\top$, so the columns of $V$ are eigenvectors of $A^\top A$
- $AA^\top = U\,\Sigma\Sigma^\top\,U^\top$, so the columns of $U$ are eigenvectors of $AA^\top$
- $\sigma_i^2$ are the nonzero eigenvalues of $A^\top A$ (equivalently of $AA^\top$)

## 4. Pseudoinverse of $\Sigma$

**Square diagonal case.** For $\Sigma_1 = \operatorname{diag}(\sigma_1,\dots,\sigma_p)$, replace each nonzero entry by its reciprocal and leave zeros as zero:

$$
\sigma_i^+ =
\begin{cases}
1/\sigma_i, & \sigma_i \neq 0,\\
0, & \sigma_i = 0.
\end{cases}
$$

**Rectangular case.** For $\Sigma \in \mathbb{R}^{m\times n}$ as above,

$$
\Sigma^+ =
\begin{pmatrix}
\Sigma_r^{-1} & 0\\
0 & 0
\end{pmatrix} \in \mathbb{R}^{n\times m},
\qquad
\Sigma_r^{-1} = \operatorname{diag}\!\left(\frac{1}{\sigma_1},\dots,\frac{1}{\sigma_r}\right).
$$

Note that the dimensions are reversed: $\Sigma \in \mathbb{R}^{m\times n}$ but $\Sigma^+ \in \mathbb{R}^{n\times m}$.

**Check.** Directly,

$$
\Sigma\Sigma^+\Sigma = \Sigma, \qquad \Sigma^+\Sigma\Sigma^+ = \Sigma^+ .
$$

Moreover,

$$
\Sigma\Sigma^+ =
\begin{pmatrix} I_r & 0\\ 0 & 0\end{pmatrix}_{m\times m},
\qquad
\Sigma^+\Sigma =
\begin{pmatrix} I_r & 0\\ 0 & 0\end{pmatrix}_{n\times n}
$$

are diagonal with entries 0 or 1, hence symmetric. So $\Sigma^+$ is the Moore–Penrose pseudoinverse of $\Sigma$.

## 5. Constructing $A^+$

Given $A = U\Sigma V^\top$, define

$$
\boxed{A^+ = V\,\Sigma^+\,U^\top}
$$

Equivalently, using only the $r$ nonzero singular values (compact SVD $A = U_r\Sigma_r V_r^\top$):

$$
A^+ = V_r\,\Sigma_r^{-1}\,U_r^\top = \sum_{i=1}^{r} \frac{1}{\sigma_i}\, v_i u_i^\top .
$$

## 6. Verifying the four Penrose conditions

Throughout, use $U^\top U = I_m$ and $V^\top V = I_n$.

**(1) $AA^+A = A$**

$$
AA^+A = (U\Sigma V^\top)(V\Sigma^+U^\top)(U\Sigma V^\top)
= U\,\Sigma\Sigma^+\Sigma\,V^\top
= U\Sigma V^\top = A.
$$

**(2) $A^+AA^+ = A^+$**

$$
A^+AA^+ = (V\Sigma^+U^\top)(U\Sigma V^\top)(V\Sigma^+U^\top)
= V\,\Sigma^+\Sigma\Sigma^+\,U^\top
= V\Sigma^+U^\top = A^+.
$$

**(3) $(AA^+)^\top = AA^+$**

$$
AA^+ = U\,\Sigma\Sigma^+\,U^\top .
$$

Since $\Sigma\Sigma^+$ is diagonal, it is symmetric, so

$$
(AA^+)^\top = U(\Sigma\Sigma^+)^\top U^\top = U\Sigma\Sigma^+U^\top = AA^+.
$$

**(4) $(A^+A)^\top = A^+A$**

$$
A^+A = V\,\Sigma^+\Sigma\,V^\top .
$$

Since $\Sigma^+\Sigma$ is diagonal, it is symmetric, so

$$
(A^+A)^\top = V(\Sigma^+\Sigma)^\top V^\top = V\Sigma^+\Sigma V^\top = A^+A.
$$

Hence $A^+ = V\Sigma^+U^\top$ satisfies all four Penrose conditions, and **every real matrix has a Moore–Penrose pseudoinverse**:

$$
A = U\Sigma V^\top \;\Longrightarrow\; A^+ = V\Sigma^+U^\top .
$$

## 7. Geometric meaning

- $AA^+ = U_rU_r^\top$ is the orthogonal projection onto the column space $\mathcal{C}(A)$.
- $A^+A = V_rV_r^\top$ is the orthogonal projection onto the row space $\mathcal{C}(A^\top)$.
- $I_n - A^+A$ is the orthogonal projection onto the null space $\mathcal{N}(A)$.

$A^+$ maps $y$ back from $\mathcal{C}(A)$ to the row space by inverting each nonzero singular direction ($u_i \mapsto v_i/\sigma_i$), and sends everything orthogonal to $\mathcal{C}(A)$ to zero.

## 8. Connection to least squares

The set of all least-squares solutions of $\min_x \|Ax - y\|_2$ is

$$
\{\, A^+y + (I_n - A^+A)z \;:\; z \in \mathbb{R}^n \,\},
$$

and $x^+ = A^+y$ is the **minimum-norm** least-squares solution.

## 9. Worked example

$$
A = \begin{pmatrix} 1 & 3\\ 2 & 6 \end{pmatrix}, \qquad \operatorname{rank}(A) = 1.
$$

**Step 1: $A^\top A$ and its eigen-decomposition.**

$$
A^\top A = \begin{pmatrix} 5 & 15\\ 15 & 45 \end{pmatrix},
$$

with eigenvalues $50$ and $0$. The unit eigenvector for $50$ is

$$
v_1 = \frac{1}{\sqrt{10}}\begin{pmatrix} 1\\ 3 \end{pmatrix},
\qquad \sigma_1 = \sqrt{50}.
$$

**Step 2: left singular vector.**

$$
u_1 = \frac{Av_1}{\sigma_1}
= \frac{1}{\sqrt{50}\sqrt{10}}\begin{pmatrix} 10\\ 20 \end{pmatrix}
= \frac{1}{\sqrt{5}}\begin{pmatrix} 1\\ 2 \end{pmatrix}.
$$

So the compact SVD is $A = \sigma_1 u_1 v_1^\top$.

**Step 3: pseudoinverse.**

$$
A^+ = \frac{1}{\sigma_1}\, v_1 u_1^\top
= \frac{1}{\sqrt{50}}\cdot\frac{1}{\sqrt{10}\sqrt{5}}
\begin{pmatrix} 1\\ 3 \end{pmatrix}\begin{pmatrix} 1 & 2 \end{pmatrix}
= \frac{1}{50}\begin{pmatrix} 1 & 2\\ 3 & 6 \end{pmatrix}.
$$

**Step 4: minimum-norm solution.** For $y = (1, 2)^\top$,

$$
x^+ = A^+y = \frac{1}{50}\begin{pmatrix} 1 + 4\\ 3 + 12 \end{pmatrix}
= \begin{pmatrix} 1/10\\ 3/10 \end{pmatrix}.
$$

This matches the complete solution $x = (1,0)^\top + t(-3,1)^\top$ at $t = 3/10$, the point on the solution line closest to the origin.

## 10. Algorithm summary

1. Compute the SVD $A = U\Sigma V^\top$ (or the compact SVD $U_r\Sigma_r V_r^\top$).
2. Invert each nonzero singular value: $\sigma_i \mapsto 1/\sigma_i$; leave zeros as zero. In floating point, treat $\sigma_i < \text{tol}$ as zero, e.g. $\text{tol} = \max(m,n)\,\varepsilon\,\sigma_1$.
3. Transpose the shape of $\Sigma$ to get $\Sigma^+ \in \mathbb{R}^{n\times m}$.
4. Return $A^+ = V\Sigma^+U^\top = \sum_{i=1}^r \sigma_i^{-1} v_i u_i^\top$.

```python
import numpy as np

def pinv_svd(A, rtol=None):
    U, s, Vt = np.linalg.svd(A, full_matrices=False)
    if rtol is None:
        rtol = max(A.shape) * np.finfo(s.dtype).eps
    s_inv = np.where(s > rtol * s.max(), 1.0 / s, 0.0)
    return (Vt.T * s_inv) @ U.T

A = np.array([[1., 3.], [2., 6.]])
print(pinv_svd(A) * 50)   # [[1. 2.] [3. 6.]]
```
