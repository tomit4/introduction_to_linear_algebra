Page 309

## Problem Set 6.1

1. The example at the start of the chapter has powers of this matrix $A$:

$$ A =
\left[\begin{array}{cc}
.8 & .3 \\
.2 & .7 \\
\end{array}\right]
$$

and

$$ A^2 =
\left[\begin{array}{cc}
.70 & .45 \\
.30 & .55 \\
\end{array}\right]
$$

and

$$ A^{\infty} =
\left[\begin{array}{cc}
.6 & .6 \\
.4 & .4 \\
\end{array}\right]
$$

Find the eigenvalues of these matrices. All powers have the same eigenvectors.

a. Show from $A$ how a row exchange can produce different eigenvalues.

b. Why is a zero eigenvalue _not_ changed by the steps of elimination?

2. Find the eigenvalues and the eigenvectors of these two matrices:

$$ A =
\left[\begin{array}{cc}
1 & 4 \\
2 & 3 \\
\end{array}\right]
$$

and

$$ A + I =
\left[\begin{array}{cc}
2 & 4 \\
2 & 4 \\
\end{array}\right]
$$

$A + I$ has the ____ eigenvectors as $A$. Its eigenvalues are ____ by $1$.

3. Compute the eigenvalues and eigenvectors of $A$ and $A^{-1}$. Check the
   trace!

$$ A =
\left[\begin{array}{cc}
0 & 2 \\
1 & 1 \\
\end{array}\right]
$$

and

$$ A^{-1} =
\left[\begin{array}{rr}
-\dfrac{1}{2} & 1 \\
\dfrac{1}{2} & 0 \\
\end{array}\right]
$$

$A^{-1}$ has the ____ eigenvectors of $A$. When $A$ has eigenvalues $\lambda_1$
and $\lambda_2$, its inverse has eigenvalues ____.

4. Compute the eigenvalues and eigenvectors of $A$ and $A^2$:

$$ A =
\left[\begin{array}{rr}
-1 & 3 \\
2 & 0 \\
\end{array}\right]
$$

and

$$ A^2 =
\left[\begin{array}{rr}
7 & -3 \\
-2 & 6 \\
\end{array}\right]
$$

$A^2$ has the same ____ as $A$. When $A$ has eigenvalues $\lambda_1$ and
$\lambda_2$, $A^2$ has eigenvalues ____. In this example, why is
$\lambda_1^2 + \lambda_2^2 = 13$?

5. Find the eigenvalues of $A$ and $B$ (easy for triangular matrices) and
   $A + B$:

$$ A =
\left[\begin{array}{cc}
3 & 0 \\
1 & 1 \\
\end{array}\right]
$$

and

$$ B =
\left[\begin{array}{cc}
1 & 1 \\
0 & 3 \\
\end{array}\right]
$$

and

$$ A + B =
\left[\begin{array}{cc}
4 & 1 \\
1 & 4 \\
\end{array}\right]
$$

Eigenvalues of $A + B$ (_are equal to_)(_are not equal to_) eigenvalues of $A$
plus eigenvalues of $B$.

6. Find the eigenvalues of $A$ and $B$ and $AB$ and $BA$:

$$ A =
\left[\begin{array}{cc}
1 & 0 \\
1 & 1 \\
\end{array}\right]
$$

and

$$ B =
\left[\begin{array}{cc}
1 & 2 \\
0 & 1 \\
\end{array}\right]
$$

and

$$ AB =
\left[\begin{array}{cc}
1 & 2 \\
1 & 3 \\
\end{array}\right]
$$

and

$$ BA =
\left[\begin{array}{cc}
3 & 2 \\
1 & 1 \\
\end{array}\right]
$$

a. Are the eigenvalues of $AB$ equal to eigenvalues of $A$ times eigenvalues of
$B$?

b. Are the eigenvalues of $AB$ equal to the eigenvalues of $BA$?

7. Elimination produces $A = LU$. The eigenvalues of $U$ are on its diagonal;
   they are the ____. The eigenvalues of $L$ are on its diagonal; they are all
   ____. The eigenvalues of $A$ are not the same as ____.

8.

a. If you know that $x$ is an eigenvector, the way to find $\lambda$ is to ____.

b. If you know that $\lambda$ is an eigenvalue, the way to find $x$ is to ____.

9. What do you do to the equation $Ax = \lambda x$, in order to prove (a), (b),
   and \(c\)?

a. $\lambda^2$ is an eigenvalue of $A^2$, as in Problem 4.

b. $\lambda^{-1}$ is an eigenvalue of $A^{-1}$, as in Problem 3.

c. $\lambda + 1$ is an eigenvalue of $A + I$, as in Problem 2.

10. Find the eigenvalues and eigenvectors for both of these Markov matrices $A$
    and $A^{\infty}$. Explain from those answers why $A^{100}$ is close to
    $A^{\infty}$.

$$ A =
\left[\begin{array}{cc}
.6 & .2 \\
.4 & .8 \\
\end{array}\right]
$$

and

$$ A^{\infty} =
\left[\begin{array}{cc}
\frac{1}{3} && \frac{1}{3} \\
\frac{2}{3} && \frac{2}{3} \\
\end{array}\right]
$$

11. Here is a strange fact about $2$ by $2$ matrices with eigenvalues
    $\lambda_1 \neq \lambda_2$: The columns of $A - \lambda_1I$ are multiples of
    the eigenvector $x_2$. Any idea why this should be?

12. Find three eigenvectors for this matrix $P$ (projection matrices have
    $\lambda = 1$ and $0$):

**Projection matrix**

$$ P =
\left[\begin{array}{ccc}
.2 & .4 & 0 \\
.4 & .8 & 0 \\
0 & 0 & 1 \\
\end{array}\right]
$$

If two eigenvectors share the same $\lambda$, so do all their linear
combinations. Find an eigenvector of $P$ with no zero components.

13. From the unit vector
    $u = \left(\dfrac{1}{6}, \dfrac{1}{6}, \dfrac{3}{6}, \dfrac{5}{6}\right)$
    construct the rank one projection matrix $P = uu^{\mathbf{T}}$. This matrix
    has $P^2 = P$ because $u^{\mathbf{T}}u = 1$.

a. $Pu = u$ comes from $(uu^{\mathbf{T}})u = u(\text{\_\_\_\_})$. Then $u$ is an
eigenvector with $\lambda = 1$.

b. If $v$ is perpendicular to $u$ show that $Pv = \mathbf{0}$. Then
$\lambda = 0$.

c. Find three independent eigenvectors of $P$ all with eigenvalue $\lambda = 0$.

14. Solve $\det(Q - \lambda I) = 0$ by the quadratic formula to reach
    $\lambda = \cos\theta \pm i\sin\theta$:

$$ Q =
\left[\begin{array}{rr}
\cos\theta & -\sin\theta \\
\sin\theta & \cos\theta
\end{array}\right]
$$

rotates the $xy$ plane by the angle $\theta$. No real $\lambda$'s.

Find the eigenvectors of $Q$ by solving $(Q - \lambda I)x = \mathbf{0}$. Use
$i^2 = -1$.

15. Every permutation matrix leaves $x = (1, 1, \dots, 1)$ unchanged. Then
    $\lambda = 1$. Find two more $\lambda$'s (possibly complex) for these
    permutations, from $\det(P - \lambda I) = 0$:

$$ P =
\left[\begin{array}{ccc}
0 & 1 & 0 \\
0 & 0 & 1 \\
1 & 0 & 0 \\
\end{array}\right]
$$

and

$$ P =
\left[\begin{array}{cc}
0 & 0 & 1 \\
0 & 1 & 0 \\
1 & 0 & 0 \\
\end{array}\right]
$$

16. The determinant of $A$ equals the product
    $\lambda_1\lambda_2\cdots\lambda_n$. Start with the polynomial
    $\det(A - \lambda I)$ separated into its $n$ factors (always possible). Then
    set $\lambda = 0$:

$$ \det(A - \lambda I) = (\lambda_1 - \lambda)(\lambda_2 - \lambda)\cdots(\lambda_n - \lambda) $$

so $\det A =$ ____.

Check this rule in Example 1 where the Markov matrix has $\lambda = 1$ and
$\dfrac{1}{2}$.

17. The sum of the diagonal entries (the _trace_) equals the sum of the
    eigenvalues:

$$ A =
\left[\begin{array}{cc}
a & b \\
c & d \\
\end{array}\right]
$$

has

$$ \det(A - \lambda I) = \lambda^2 - (a + d)\lambda + ad - bc = 0 $$

The quadratic formula gives the eigenvalues
$\lambda = \dfrac{(a + d + \sqrt{\text{\ \ \ }})}{2}$ and $\lambda =$ ____.
Their sum is ____. If $A$ has $\lambda_1 = 3$ and $\lambda_2 = 4$ then
$\det(A - \lambda I) =$ ____.

18. If $A$ has $\lambda_1 = 4$ and $\lambda_2 = 5$ then
    $\det(A - \lambda I) = (\lambda - 4)(\lambda - 5) = \lambda^2 - 9\lambda + 20$.
    Find three matrices that have trace $a + d = 9$ and determinant $20$ and
    $\lambda = 4, 5$.

19. A $3$ by $3$ matrix $B$ is known to have eigenvalues $0, 1, 2$. This
    information is enough to find three of these (give the answers where
    possible):

a. the rank of $B$

b. The determinant of $B^{\mathbf{T}}B$

c. the eigenvalues of $B^{\mathbf{T}}B$

d. the eigenvalues of $(B^2 + I)^{-1}$.

20. Choose the last rows of $A$ and $C$ to give eigenvalues $4, 7$ and
    $1, 2, 3$:

**Companion matrices**

$$ A =
\left[\begin{array}{cc}
0 & 1 \\
\text{*} & \text{*} \\
\end{array}\right]
$$

$$ C =
\left[\begin{array}{ccc}
0 & 1 & 0 \\
0 & 0 & 1 \\
\text{*} & \text{*} & \text{*} \\
\end{array}\right]
$$

21. The eigenvalues of $A$ equal the eigenvalues of $A^{\mathbf{T}}$. This is
    because $\det(A - \lambda I)$ equals $\det(A^{\mathbf{T}} - \lambda I)$.
    That is true because ____. Show by an example that the eigenvectors of $A$
    and $A^{\mathbf{T}}$ are _not_ the same.

22. Construct any $3$ by $3$ Markov matrix $M$: positive entries down each
    column add to $1$. Show that $M^{\mathbf{T}}(1, 1, 1) = (1, 1, 1)$. By
    Problem 21, $\lambda = 1$ is also an eigenvalue of $M$. Challenge: A $3$ by
    $3$ singular Markov matrix with trace $\dfrac{1}{2}$ has what $\lambda$'s?

23. Find three $2$ by $2$ matrices that have $\lambda_1 = \lambda_2 = 0$. The
    trace is zero and the determinant is zero. $A$ might not be the zero matrix
    but check that $A^2 = 0$.

24. This matrix is singular with rank one. Find three $\lambda$'s and three
    eigenvectors:

$$ A =
\begin{bmatrix}{}1\\2\\1\end{bmatrix}
\left[\begin{array}{ccc}
2 & 1 & 2 \\
\end{array}\right] =
\left[\begin{array}{ccc}
2 & 1 & 2 \\
4 & 2 & 4 \\
2 & 1 & 2 \\
\end{array}\right]
$$

25. Suppose $A$ and $B$ have the same eigenvalues $\lambda_1, \dots, \lambda_n$
    with the same independent eigenvectors $x_1, \dots, x_n$. Then $A = B$.
    _Reason_: Any vector $x$ is a combination $c_1x_1 + \cdots + c_nx_n$. What
    is $Ax$? What is $Bx$?

26. The block $B$ has eigenvalues $1, 2$ and $C$ has eigenvalues $3, 4$ and $D$
    has eigenvalues $5, 7$. Find the eigenvalues of the $4$ by $4$ matrix $A$:

$$ A =
\left[\begin{array}{cc}
B & C \\
0 & D \\
\end{array}\right] =
\left[\begin{array}{rrrr}
0 & 1 & 3 & 0 \\
-2 & 3 & 0 & 4 \\
0 & 0 & 6 & 1 \\
0 & 0 & 1 & 6 \\
\end{array}\right]
$$

27. Find the rank and the four eigenvalues of $A$ and $C$:

$$ A =
\left[\begin{array}{cccc}
1 & 1 & 1 & 1 \\
1 & 1 & 1 & 1 \\
1 & 1 & 1 & 1 \\
1 & 1 & 1 & 1 \\
\end{array}\right]
$$

and

$$ C =
\left[\begin{array}{cccc}
1 & 0 & 1 & 0 \\
0 & 1 & 0 & 1 \\
1 & 0 & 1 & 0 \\
0 & 1 & 0 & 1 \\
\end{array}\right]
$$

28. Subtract $I$ from the previous $A$. Find the $\lambda$'s and then the
    determinants of

$$ B = A - I =
\left[\begin{array}{cccc}
0 & 1 & 1 & 1 \\
1 & 0 & 1 & 1 \\
1 & 1 & 0 & 1 \\
1 & 1 & 1 & 0 \\
\end{array}\right]
$$

and

$$ C = I - A =
\left[\begin{array}{rrrr}
0 & -1 & -1 & -1 \\
-1 & 0 & -1 & -1 \\
-1 & -1 & 0 & -1 \\
-1 & -1 & -1 & 0 \\
\end{array}\right]
$$

29. (Review) Find the eigenvalues of $A, B$, and $C$:

$$ A =
\left[\begin{array}{ccc}
1 & 2 & 3 \\
0 & 4 & 5 \\
0 & 0 & 6 \\
\end{array}\right]
$$

and

$$ B =
\left[\begin{array}{ccc}
0 & 0 & 1 \\
0 & 2 & 0 \\
3 & 0 & 0 \\
\end{array}\right]
$$

and

$$ C =
\left[\begin{array}{ccc}
2 & 2 & 2 \\
2 & 2 & 2 \\
2 & 2 & 2 \\
\end{array}\right]
$$

30. When $a + b = c + d$ show that $(1, 1)$ is an eigenvector and find both
    eigenvalues:

$$ A =
\left[\begin{array}{cc}
a & b \\
c & d \\
\end{array}\right]
$$

31. If we exchange rows $1$ and $2$ _and_ columns $1$ and $2$, the eigenvalues
    don't change. Find eigenvectors of $A$ and $B$ for $\lambda = 11$. _Rank one
    gives_ $\lambda_2 = \lambda_3 = 0$.

$$ A =
\left[\begin{array}{ccc}
1 & 2 & 1 \\
3 & 6 & 3 \\
4 & 8 & 4 \\
\end{array}\right]
$$

and

$$ B = PAP^{\mathbf{T}} =
\left[\begin{array}{ccc}
6 & 3 & 3 \\
2 & 1 & 1 \\
8 & 4 & 4 \\
\end{array}\right]
$$

32. Suppose $A$ has eigenvalues $0, 3, 5$ with independent eigenvectors
    $u, v, w$.

a. Give a basis for the nullspace and a basis for the column space.

b. Find a particular solution to $Ax = v + w$. Find all solutions.

c. $Ax = u$ has no solution. If it did then ____ would be in the column space.
