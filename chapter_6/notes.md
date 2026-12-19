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
