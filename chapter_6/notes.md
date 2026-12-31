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

---

Page 330

## 6.3 Systems of Differential Equations

1. If $Ax = \lambda x$ then $u(t) = e^{\lambda t}x$ will solve
   $\dfrac{du}{dt} = Au$. Each $\lambda$ and $x$ give a solution
   $e^{\lambda t}x$.

2. If $A = X\Lambda X^{-1}$ then
   $\boxed{u(t) = e^{At}u(0) = Xe^{\Lambda t}X^{-1}u(0) = c_1e^{\lambda_1t}x_1 + \cdots + c_ne^{\lambda_nt}x_n}$.

3. $A$ is **stable** and $u(t) \to \mathbf{0}$ and $e^{At} \to 0$ when all
   eigenvalues of $A$ have real part $< 0$.

4. **Matrix exponential**
   $e^{At} = I + At + \cdots + (At)^n/n! + \cdots = Xe^{\Lambda t}X^{-1}$ if $A$
   is diagonalizable.

5. **Second order equation First order system** $u'' + Bu' + Cu = 0$ is
   equivalent to
   $\begin{bmatrix}{}u\\u'\end{bmatrix}' = \left[\begin{array}{rr}0 & 1 \\-C & -B \\\end{array}\right]\begin{bmatrix}{}u\\u'\end{bmatrix}$.

---

Page 330

**System of $n$ equations**

$$ \frac{du}{dt} = Au $$

starting from the vector

$$ u(0) = \begin{bmatrix}{}u_1(0)\\\cdots\\u_n(0)\end{bmatrix} $$

at $t = 0$.

---

Page 331

Choose $u = e^{\lambda t}x$ when $Ax = \lambda x$

$$ \frac{du}{dtd} = \lambda e^{\lambda t}x $$

agrees with

$$ Au = Ae^{\lambda t}x $$

---

Page 332

1. Write $u(0)$ as a **combination** $c_1x_1 + \cdots + c_nx_n$ **of the
   eigenvectors of $A$**.

2. Multiply each eigenvector $x_i$ by **its growth factor** $e^{\lambda_i t}$.

3. The solution is the same combination of those pure solutions
   $e^{\lambda t}x$:

$$ \frac{du}{dt} = Au $$

$$ u(t) = c_1e^{\lambda_1 t}x_1 + \cdots + c_ne^{\lambda_n t}x_n $$

---

Page 336

**Stability**

$A$ is _stable_ and $u(t) \to \mathbf{0}$ when all eigenvalues $\lambda$ have
_negative real parts_. The $2$ by $2$ matrix
$A = \left[\begin{array}{cc}a & b \\c & d \\\end{array}\right]$ must pass two
tests:

$$ \lambda_1 + \lambda_2 < 0 $$

The trace $T = a + d$ must be negative.

$$ \lambda_1\lambda_2 > 0 $$

The determinant $D = ad - bc$ must be positive.

---

Page 337

**Matrix exponential $e^{At}$

$$ e^{At} = I + At +\frac{1}{2}(At)^2 + \frac{1}{6}(At)^3 + \cdots $$

Its $t$ derivative is $Ae^{At}$

$$ A + A^2t + \frac{1}{2}A^3t^2 + \cdots = Ae^{At} $$

Its eigenvalues are $e^{\lambda t}$

$$ \left(I + At + \frac{1}{2}(At)^2 + \cdots\right)x = \left(1 + \lambda t + \frac{1}{2}(\lambda t)^2 + \cdots\right)x $$

---

Page 338

1. $u(0) = c_1x_1 + \cdots c_nx_n = Xc$. Here we need $n$ independent
   eigenvectors.

2. Multiply each $x_i$ by its growth factor $e^{\lambda_i t}$ to follow it
   forward in time.

3. The best form of $e^{At}u(0)$ is
   $u(t) = c_1e^{\lambda_1 t}x_1 + \cdots + c_ne^{\lambda_n t}x_n$.

---

Page 349

## 6.4 Symmetric Matrices

---

Page 349

1. A symmetric matrix $S$ has $n$ **real eigenvalues** $\lambda_i$ and $n$
   **orthonormal eigenvectors** $q_1, \dots, q_n$.

2. Every real symmetric $S$ can be diagonalized:
   $\boxed{S = Q\Lambda Q^{-1} = Q\Lambda Q^{\mathbf{T}}}$

3. The number of positive eigenvalues of $S$ equals the number of positive
   pivots.

4. Antisymmetric matrices $A = -A^{\mathbf{T}}$ have _imaginary_ $\lambda$'s and
   _orthonormal_ (_complex_) $q$'s.

5. Section 9.2 explains why the test $S = S^{\mathbf{T}}$ becomes
   $S = \overline{S^{\mathbf{T}}}$ for _complex matrices_.

$$ S =
\left[\begin{array}{rr}
0 & i \\
-i & 0 \\
\end{array}\right] = \overline{S^{\mathbf{T}}}
$$

has real $\lambda = 1, -1$.

$$ A =
\left[\begin{array}{cc}
0 & i \\
i & 0 \\
\end{array}\right] = \overline{-A^{\mathbf{T}}}
$$

has $\lambda = i, -i$.

---

Page 349

1. A symmetric matrix has only _real eigenvalues_.

2. The _eigenvectors_ can be chosen _orthonormal_.

---

Page 350

**(Spectral Theorem)** Every symmetric matrix has the factorization
$S = Q\Lambda Q^{\mathbf{T}}$ with real eigenvalues in $\Lambda$ and orthonormal
eigenvectors in the columns of $Q$:

**Symmetric diagonalization**

$$ S = Q\Lambda Q^{-1} = Q\Lambda Q^{\mathbf{T}} \text{ with } Q^{-1} = Q^{\mathbf{T}} $$

---

Page 350

**Real Eigenvalues**

All the eigenvalues of a real symmetric matrix are real.

---

Page 351

**Orthogonal Eigenvectors**

Eigenvectors of a real symmetric matrix (when they correspond to different
$\lambda$'s) are always perpendicular.

---

Page 351

Symmetric matrices $S$ have orthogonal eigenvector matrices $Q$. Look at this
again:

**Symmetry**

$$ S = X\Lambda X^{-1} \text{ becomes } S = Q\Lambda Q^{\mathbf{T}} \text{ with } Q^{\mathbf{T}}Q = I $$

This says that every $2$ by $2$ symmetric matrix is
(**rotation**)(**stretch**)(**rotate back**)

$$ S = Q\Lambda Q^{\mathbf{T}} =
\left[\begin{array}{ccc}
\text{\ } & \text{\ } & \text{\ } \\
q_1 & \text{\ } & q_2 \\
\text{\ } & \text{\ } & \text{\ } \\
\end{array}\right]
\left[\begin{array}{ccc}
\lambda_1 & \text{\ } & \text{\ } \\
\text{\ } & \ddots & \text{\ } \\
\text{\ } & \text{\ } & \lambda_2 \\
\end{array}\right]
\begin{bmatrix}{}q_1^{\mathbf{T}}\\q_2^{\mathbf{T}}\end{bmatrix}
$$

Columns $q_1$ and $q_2$ multiply rows $\lambda_1q_1^{\mathbf{T}}$ and
$\lambda_2q_2^{\mathbf{T}}$ to produce
$S = \lambda_1q_1q_1^{\mathbf{T}} + \lambda_2q_2q_2^{\mathbf{T}}$.

---

Page 352

Every symmetric matrix

$$ S = Q\Lambda Q^{\mathbf{T}} = \lambda_1q_1q_1^{\mathbf{T}} + \cdots + \lambda_nq_nq_n^{\mathbf{T}} $$

---

Page 352

$S$ has correct eigenvectors

$$ Sq_i = (\lambda_1q_1q_1^{\mathbf{T}} + \cdots + \lambda_nq_nq_n^{\mathbf{T}})q_i = \lambda_iq_i $$

Those $q$'s are orthonormal

---

Page 352

For real matrices, complex $lambda$'s and $x$'s come in "conjugate pairs."

$$ \lambda = a + ib $$

$$ \overline{\lambda} = a - ib $$

If $Ax = \lambda x$ then $A\overline{x} = \overline{\lambda}\overline{x}$.

---

Page 361

## 6.5 Positive Definite Matrices

---

Page 361

1. **Symmetric $S$:** all eigenvalues $> 0 \Leftrightarrow$ all pivots
   $> 0 \Leftrightarrow$ all upper left determinants $> 0$.

2. The matrix $S$ is then **positive definite**. The energy test is
   $x^{\mathbf{T}}Sx > 0$ for all vectors $x \neq \mathbf{0}$.

3. One more test for positive definiteness: $S = A^{\mathbf{T}}A$ with
   independent columns in $A$.

4. **Positive semidefinite** $S$ allows $\lambda = 0$, pivot $= 0$, determinant
   $= 0$, energy $x^{\mathbf{T}}Sx = 0$.

5. The equation $x^{\mathbf{T}}Sx = q$ gives an ellipse in $\R^n$ when $S$ is
   symmetric positive definite.

---

Page 361

Test: the eigenvalues of $S$ are positive if and only if $a > 0$ and
$ac - b^2 > 0$.

---

Page 362

Test: the eigenvalues of $S$ are positive if and only if the pivots are
positive:

$$ a > 0 \quad \text{and} \quad \frac{ac - b^2}{a} > 0 $$

---

Page 363

**Definition**

$S$ is _positive definite if $x^{\mathbf{T}}Sx > 0$ for every nonzero vector
$x$:_

$2$ by $2$

$$ x^{\mathbf{T}}Sx =
\left[\begin{array}{cc}
x & y \\
\end{array}\right]
\left[\begin{array}{cc}
a & b \\
b & c \\
\end{array}\right]
\begin{bmatrix}{}x\\y\end{bmatrix} =
ax^2 + 2bxy + cy^2 > 0
$$

---

Page 363

When a symmetric matrix $S$ has one of these five properties, it has them all:

1. All $n$ _pivots_ of $S$ are positive.

2. All $n$ _upper left determinants_ are positive.

3. All $n$ _eigenvalues_ of $S$ are positive.

4. $x^{\mathbf{T}}Sx$ is positive except at $x = \mathbf{0}$. This is the
   _energy-based_ definition.

5. $S$ equals $A^{\mathbf{T}}A$ for a matrix $A$ with _independent columns_.

---

Page 367

$S = Q\Lambda Q^{\mathbf{}}$ is positive definite when all $\lambda_i > 0$. The
graph of $x^{\mathbf{T}}Sx = 1$ is an ellipse:

**Ellipse**

$$
\left[\begin{array}{cc}
x & y \\
\end{array}\right]
Q\Lambda Q^{\mathbf{T}}
\begin{bmatrix}{}x\\y\end{bmatrix} =
\left[\begin{array}{cc}
X & Y \\
\end{array}\right]
\Lambda
\begin{bmatrix}{}X\\Y\end{bmatrix} =
\lambda_1X^2 + \lambda_2Y^2 = 1
$$

The axes point along eigenvectors of $S$. The half-lengths are
$\dfrac{1}{\sqrt{\lambda_1}}$ and $\dfrac{1}{\sqrt{\lambda_2}}$.
