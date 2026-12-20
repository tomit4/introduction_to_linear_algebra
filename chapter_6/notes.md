Page 299

## 6.1 Introduction to Eigenvalues

---

Page 299

1. An **eigenvector** $x$ lies along the same line as $Ax$:
   $\boxed{Ax = \lambda x}$. The **eigenvalue** is $\lambda$.

2. If $Ax = \lambda x$ then $A^2x = \lambda^2x$ and $A^{-1}x = \lambda^{-1}x$
   and $(A + cI)x = (\lambda + c)x$: the same $x$.

3. If $Ax = \lambda x$ then $(A - \lambda I)x = \mathbf{0}$ and $A - \lambda I$
   is singular and $\boxed{\det(A - \lambda I) = \mathbf{0}}$. $n$ eigenvalues.

4. Check $\lambda$'s by $\det A = (\lambda_1)(\lambda_2)\cdots(\lambda_n)$ and
   diagonal sum
   $a_{11} + a_{22} + \cdots + a_{nn} = \text{sum of } \lambda\text{'s}$.

5. Projections have $\lambda = 1$ and $0$. Reflections have $1$ and $-1$.
   Rotations have $e^{i\theta}$ and $e^{-i\theta}$: _complex_!

---

Page 302

The projection matrix
$P = \left[\begin{array}{cc}.5 & .5 \\.5 & .5 \\\end{array}\right]$ has
eigenvalues $\lambda = 1$ and $\lambda = 0$.

---

Page 302

The reflection matrix
$R = \left[\begin{array}{cc}0 & 1 \\1 & 0 \\\end{array}\right]$ has eigenvalues
$1$ and $-1$.

---

Page 303

**Eigenvalues**

The number $\lambda$ is an eigenvalue of $A$ if and only if $A - \lambda I$ is
singular.

**Equation for the eigenvalues**

$$ \det(A - \lambda I) = 0 $$

---

Page 303

For each eigenvalue $\lambda$f solve $(A - \lambda I)x = \mathbf{0}$ or
$Ax = \lambda x$ to find an eigenvector $x$.

---

Page 303

$\det(A - \lambda I) = \lambda^2 - 5\lambda = 0$ yields the eigenvalues
$\lambda_1 = 0$ and $\lambda_2 = 5$.

---

Page 304

**Summary**

To solve the eigenvalue problem for an $n$ by $n$ matrix, follow these steps:

1. _Compute the determinant of $A - \lambda I$._ With $\lambda$ subtracted along
   the diagonal, this determinant starts with $\lambda^n$ or $-\lambda^n$. It is
   a polynomial in $\lambda$ of degree $n$.

2. _Find the roots of this polynomial,_ by solving $\det(A - \lambda I) = 0$.
   The $n$ roots are the $n$ eigenvalues of $A$. They make $A - \lambda I$
   singular.

3. For each eigenvalue $\lambda$, _solve $(A - \lambda I)x = \mathbf{0}$ to find
   an eigenvector $x$_.

---

Page 305

The product of the $n$ eigenvalues equals the determinant. The sum of the $n$
eigenvalues equals the sum of the $n$ diagonal entries.

---

Page 305

The sum of the entries along the main diagonal is called the _trace_ of $A$:

$$ \lambda_1 + \lambda_2 + \cdots + \lambda_n = \textit{trace} = a_{11} + a{22} + \cdots + a_{nn} $$

---

Page 305

The $90\degree$ rotation
$Q = \left[\begin{array}{rr}0 & -1 \\1 & 0 \\\end{array}\right]$ has no real
eigenvectors. Its eigenvalues are $\lambda_1 = i$ and $\lambda_2 = -i$. Then
$\lambda_1 + \lambda_2 = \textbf{trace} = 0$ and
$\lambda_1\lambda_2 = \textit{determinant} = 1$.

---

Page 307

$A$ and $B$ share the same $n$ _independent_ eigenvectors if and only if
$AB = BA$.

---

Page 315

## 6.2 Diagonalizing a Matrix

---

Page 315

1. The columns of $AX = X\Lambda$ are $Ax_k = \lambda_kx_k$. The eigenvalue
   matrix $\Lambda$ is diagonal.

2. $n$ independent eigenvectors in $X$ diagonalize $A$
   $\boxed{A = X\Lambda X^{-1} \text{ and } \Lambda = X^{-1}AX}$

3. The eigenvector matrix $X$ also diagonalizes all powers $A^k$:
   $\boxed{A^k = X\Lambda^kX^{-1}}$

4. Solve $u_{k + 1} = Au_k$ by
   $u_k = A^ku_0 = X\Lambda^kX^{-1}u_0 = \boxed{c_1(\lambda_1)^kx_1 + \cdots + c_n(\lambda_n)^kx_n}$

5. **No equal eigenvalues** $\Leftrightarrow X$ is invertible and $A$ can be
   diagonalized.

   **Equal eigenvalues** $\Leftrightarrow A$ _might_ have too few independent
   eigenvectors. Then $X^{-1}$ fails.

6. Every matrix $C = B^{-1}AB$ has the **same eigenvalues** as $A$. These $C$'s
   are "**similar**" to $A$.

---

Page 315

**Diagonalization** Suppose the $n$ by $n$ matrix $A$ has $n$ linearly
independent eigenvectors $x_1, \dots, x_n$. Put them into the columns of an
_eigenvector matrix_ $X$. Then $X^{-1}AX$ is the _eigenvalue matrix_ $\Lambda$:

**Eigenvector matrix $X$**

**Eigenvalue matrix $\Lambda$**

$$ X^{-1}AX = \Lambda =
\left[\begin{array}{ccc}
\lambda_1 & \text{\ } & \text{\ } \\
\text{\ } & \ddots & \text{\ } \\
\text{\ } & \text{\ } & \lambda_n \\
\end{array}\right]
$$

---

Page 316

$$ AX = X\Lambda \text{ is } X^{-1}AX = \Lambda \text{ or } A = X\Lambda X^{-1} $$

---

Page 317

**Independent $x$ from different $\lambda$**

Eigenvectors $x_1, \dots, x_j$ that correspond to distinct (all different)
eigenvalues are linearly independent. An $n$ by $n$ matrix that has $n$
different eigenvalues (no repeated $\lambda$'s) must be diagonlizable.

---

Page 318

**Same $X$ for $A^2$**

$$ A^2 = X\Lambda X^{-1}X\Lambda X^{-1} = X\Lambda^2X^{-1} $$

---

Page 318

**Question**

When does $A^k \to$ zero matrix?

**Answer**

All $|\lambda| < 1$.

---

Page 319

All matrices $A = BCB^{-1}$ are "similar." They all share the eigenvalues of
$C$.

---

Page 319

The sequence $0, 1, 1, 2, 3, 5, 8, 13, \dots$ comes from
$F_{k + 2} = F_{k + 1} + F_k$.
