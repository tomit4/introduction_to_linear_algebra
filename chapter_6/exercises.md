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

_Solution:_

For $A$:

To find the various eigenvalues, we'll need to find the determinant,
$|A - \lambda I|$:

$$ |A - \lambda I| =
\begin{vmatrix}
.8 - \lambda & .3 \\
.2 & .7 - \lambda \\
\end{vmatrix} = \\
(.8 - \lambda)(.7 - \lambda) - (.3)(.2) = \\
.56 - .7\lambda - .8\lambda + \lambda^2 - .06 = \\
.50 - 1.5\lambda + \lambda^2 = \\
\lambda^2 - \frac{3}{2}\lambda + \frac{1}{2} =
\left(\lambda - \frac{1}{2}\right)\left(\lambda - 1\right) \\
\to \lambda_1 = \frac{1}{2}, \lambda_2 = 1
$$

For $A^2$:

$$ |A^2 - \lambda I| =
\begin{vmatrix}
.70 - \lambda & .45 \\
.30 & .55 - \lambda \\
\end{vmatrix} \\
= (.70 - \lambda)(.55 - \lambda) - (.45)(.30) \\
= 0.385 - .55\lambda - .70\lambda + \lambda^2 - 0.135 \\
= 0.25 - 1.25\lambda + \lambda^2 \\
= \lambda^2 - \frac{5}{4}\lambda + \frac{1}{4} \\
= \left(\lambda - \frac{1}{4}\right)(\lambda - 1) \\
\to \lambda_1 = \frac{1}{4}, \lambda_2 = 1
$$

For $A^{\infty}$:

$$ |A^{\infty} - \lambda I| =
\begin{vmatrix}
.6 - \lambda & .6 \\
.4 & .4 - \lambda \\
\end{vmatrix} \\
= (.6 - \lambda)(.4 - \lambda) - (.6)(.4) \\
= 0.24 - .4\lambda - .6\lambda + \lambda^2 - .24  \\
= \lambda + \lambda^2 \\
= \lambda(\lambda + 1) \\
\to \lambda_1 = 0, \lambda_2 = -1
$$

a. Show from $A$ how a row exchange can produce different eigenvalues.

_Solution:_

$$ A =
\left[\begin{array}{cc}
.2 & .7 \\
.8 & .3 \\
\end{array}\right]
$$

$$ |A - \lambda I| =
\begin{vmatrix}
.2 - \lambda & .7 \\
.8 & .3 - \lambda \\
\end{vmatrix} \\
= (.2 - \lambda)(.3 - \lambda) - (.7)(.8) \\
= .06 - .5\lambda + \lambda^2 - .56 \\
= -.5 - .5\lambda + \lambda^2 \\
= \lambda^2 - \frac{1}{2}\lambda - \frac{1}{2} \\
= (\lambda - 1)\left(\lambda + \frac{1}{2}\right) \\
\to \lambda_1 = 1, \lambda_2 = -\frac{1}{2}
$$

b. Why is a zero eigenvalue _not_ changed by the steps of elimination?

_Solution:_

Singular matrices remain singular after the steps of elimination, and thus
$\lambda = 0$ does not change.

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

_Solution:_

For $A$:

$$ |A - \lambda I| =
\begin{vmatrix}
1 - \lambda & 4 \\
2 & 3 - \lambda \\
\end{vmatrix} \\
= (1 - \lambda)(3 - \lambda) - (4)(2) \\
= 3 - 4\lambda + \lambda^2 - 8 \\
= \lambda^2 - 4\lambda - 5 \\
= (\lambda - 5)(\lambda + 1) \\
\to \lambda_1 = 5, \lambda_2 = -1
$$

Eigenvalues found, now find eigenvectors $x_1, x_2$:

$$ (A - \lambda_1 I)x_1 = \mathbf{0} \to \\
\left[\begin{array}{rr}
-4 & 4 \\
2 & -2 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}1\\1\end{bmatrix}
$$

$$ (A - \lambda_2 I)x_2 = \mathbf{0} \to
\left[\begin{array}{cc}
2 & 4 \\
2 & 4 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}-2\\1\end{bmatrix}
$$

_$A + I$ has the (?) eigenvectors as $A$. Its eigenvalues are (?) by $1$:_

same; increased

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

_Solution:_

For $A$:

$$ |A - \lambda I| =
\begin{vmatrix}
0 - \lambda & 2 \\
1 & 1 - \lambda \\
\end{vmatrix} \\
= (-\lambda)(1 - \lambda) - (2)(1) \\
= \lambda^2 - \lambda - 2 \\
= (\lambda - 2)(\lambda + 1) \\
\to \lambda_1 = 2, \lambda_2 = -1
$$

$$ (A - \lambda_1 I)x_1 = \mathbf{0} \to \\
\left[\begin{array}{rr}
-2 & 2 \\
1 & -1 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}1\\1\end{bmatrix}
$$

$$ (A - \lambda_2 I)x_2 = \mathbf{0} \to \\
\left[\begin{array}{rr}
1 & 2 \\
1 & 2 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}-2\\1\end{bmatrix}
$$

Trace is equal to the sum of the eigenvalues:

$$ \text{trace} = \lambda_1 + \lambda_2 = 2 + (-1) = 1 $$

$$ |A| = (0)(1) - (2)(1) = -2 = \text{product of eigenvalues} = \lambda_1 \cdot \lambda_2 = (2)(-1) = -2 $$

For $A^{-1}$:

$$ |A^{-1} - \lambda I| =
\begin{vmatrix}
-\dfrac{1}{2} - \lambda & 1 \\
\dfrac{1}{2} & 0 - \lambda \\
\end{vmatrix} \\
= \left(-\frac{1}{2} - \lambda\right)(-\lambda) - (1)\left(\frac{1}{2}\right) \\
= \lambda^2 + \frac{1}{2}\lambda - \frac{1}{2} \\
= (\lambda + 1)\left(\lambda - \frac{1}{2}\right) \\
\to \lambda_1 = -1, \lambda_2 = \frac{1}{2}
$$

$$ (A^{-1} - \lambda_1 I)x_1 = \mathbf{0} \to \\
\left[\begin{array}{rr}
\dfrac{1}{2} & 1 \\
\dfrac{1}{2} & 1 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}-2\\1\end{bmatrix}
$$

$$ (A^{-1} - \lambda_2 I)x_2 = \mathbf{0} \to \\
\left[\begin{array}{rr}
-1 & 1 \\
\dfrac{1}{2} & -\dfrac{1}{2} \\
\end{array}\right] =
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}1\\1\end{bmatrix}
$$

Trace:

$$ \lambda_1 + \lambda_2 = -1 + \frac{1}{2} = -\frac{1}{2} $$

$$ |A^{-1}| = \left(-\frac{1}{2}\right)(0) - (1)\left(\frac{1}{2}\right) = -\frac{1}{2} = \lambda_1 \cdot \lambda_2 = (-1)\left(\frac{1}{2}\right) = -\frac{1}{2} $$

_$A^{-1}$ has the (?) eigenvectors of $A$. When $A$ has eigenvalues $\lambda_1$
and $\lambda_2$, its inverse has eigenvalues (?):_

same; $\lambda_1^{-1}, \lambda_2^{-1}$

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

_Solution:_

For $A$:

$$ |A - \lambda I| =
\begin{vmatrix}
-1 - \lambda & 3 \\
2 & 0 - \lambda \\
\end{vmatrix} \\
= (-1 - \lambda)(-\lambda) - (3)(2) \\
= \lambda^2 + \lambda - 6 \\
= (\lambda + 3)(\lambda - 2) \\
\to \lambda_1 = -3, \lambda_2 = 2
$$

$$ (A - \lambda_1 I)x_1 = \mathbf{0} \to \\
\left[\begin{array}{rr}
2 & 3 \\
2 & 3 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}-\frac{3}{2}\\1\end{bmatrix}
$$

$$ (A - \lambda_2 I)x_2 = \mathbf{0} \to \\
\left[\begin{array}{rr}
-3 & 3 \\
2 & -2 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}1\\1\end{bmatrix}
$$

For $A^2$:

$$ |A^2 - \lambda I| =
\begin{vmatrix}
7 - \lambda & -3 \\
-2 & 6 - \lambda \\
\end{vmatrix} \\
= (7 - \lambda)(6 - \lambda) - (-3)(-2) \\
= \lambda^2 - 13\lambda + 36 \\
= (\lambda - 9)(\lambda - 4) \\
\to \lambda_1 = 9, \lambda_2 = 4
$$

$$ (A^2 - \lambda_1 I)x_1 = \mathbf{0} \to \\
\left[\begin{array}{rr}
-2 & -3 \\
-2 & -3 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}-\frac{3}{2}\\1\end{bmatrix}
$$

$$ (A^2 - \lambda_2 I)x_2 = \mathbf{0} \to \\
\left[\begin{array}{rr}
3 & -3 \\
-2 & 2 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}1\\1\end{bmatrix}
$$

_$A^2$ has the same (?) as $A$. When $A$ has eigenvalues $\lambda_1$ and
$\lambda_2$, $A^2$ has eigenvalues (?):_

eigenvectors; $\lambda_1^2, \lambda_2^2$

_In this example, why is $\lambda_1^2 + \lambda_2^2 = 13$?:_

This is the trace of $A^2$, using the $\lambda$'s of $A$, only squared:

$$ \lambda_1^2 + \lambda_2^2 = (-3)^2 + (2)^2 = 9 + 4 = 13 $$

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

_Solution:_

For $A$:

$$ |A - \lambda I| =
\begin{vmatrix}
3 - \lambda & 0 \\
1 & 1 - \lambda \\
\end{vmatrix} \\
= (3 - \lambda)(1 - \lambda) - (0)(1) \\
= \lambda^2 - 4\lambda + 3 \\
= (\lambda - 1)(\lambda - 3) \\
\to \lambda_1 = 1, \lambda_2 = 3
$$

For $B$:

$$ |B - \lambda I| =
\begin{vmatrix}
1 - \lambda & 1 \\
0 & 3 - \lambda \\
\end{vmatrix} \\
= (1 - \lambda)(3 - \lambda) - (1)(0) \\
= \lambda^2 - 4\lambda + 3 \\
= (\lambda - 1)(\lambda - 3) \\
\to \lambda_1 = 1, \lambda_2 = 3
$$

For $A + B$:

$$ |(A + B) - \lambda I| =
\begin{vmatrix}
4 - \lambda & 1 \\
1 & 4 - \lambda \\
\end{vmatrix} \\
= (4 - \lambda)(4 - \lambda) - (1)(1) \\
= \lambda^2 - 8\lambda + 15 \\
= (\lambda - 5)(\lambda - 3) \\
\to \lambda_1 = 5, \lambda_2 = 3
$$

_Eigenvalues of $A + B$ (_are equal to_)(_are not equal to_) eigenvalues of $A$
plus eigenvalues of $B$:_

are not equal to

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

_Solution:_

For $A$:

$$ |A - \lambda I| =
\begin{vmatrix}
1 - \lambda & 0 \\
1 & 1 - \lambda \\
\end{vmatrix} \\
= (1 - \lambda)(1 - \lambda) - (0)(1) \\
= \lambda^2 - 2\lambda + 1 \\
= (\lambda - 1)(\lambda - 1) \\
\to \lambda_1 = 1, \lambda_2 = 1
$$

Notice $\lambda_1 = \lambda_2$.

For $B$:

$$ |B - \lambda I| =
\begin{vmatrix}
1 - \lambda & 2 \\
0 & 1 - \lambda \\
\end{vmatrix} \\
= (1 - \lambda)(1 - \lambda) - (2)(0) \\
= \lambda^2 - 2\lambda + 1 \\
= (\lambda - 1)(\lambda - 1) \\
\to \lambda_1 = 1, \lambda_2 = 1
$$

Again, the same as for $A$.

For $AB$:

$$ |AB - \lambda I| =
\begin{vmatrix}
1 - \lambda & 2 \\
1 & 3 - \lambda \\
\end{vmatrix} \\
= (1 - \lambda)(3 - \lambda) - (2)(1) \\
= \lambda^2 - 4\lambda + 1 \\
$$

$$ \lambda = \frac{-(-4) \pm \sqrt{(-4)^2 - 4(1)(1)}}{2(1)} $$

$$ \lambda = 2 \pm \sqrt{3} $$

$$ \to \lambda_1 = 2 + \sqrt{3}, \lambda_2 = 2 - \sqrt{3} $$

For $BA$:

$$ |BA - \lambda I| =
\begin{vmatrix}
3 - \lambda & 2 \\
1 & 1 - \lambda \\
\end{vmatrix} \\
= (3 - \lambda)(1 - \lambda) - (2)(1) \\
= \lambda^2 - 4\lambda + 1 \\
$$

$$ \lambda = \frac{-(-4) \pm \sqrt{(-4)^2 - 4(1)(1)}}{2(1)} $$

$$ \lambda = 2 \pm \sqrt{3} $$

$$ \to \lambda_1 = 2 + \sqrt{3}, \lambda_2 = 2 - \sqrt{3} $$

Notice same $\lambda$'s as $AB$.

a. Are the eigenvalues of $AB$ equal to eigenvalues of $A$ times eigenvalues of
$B$?

_Solution:_

No.

b. Are the eigenvalues of $AB$ equal to the eigenvalues of $BA$?

_Solution:_

Yes.

7. Elimination produces $A = LU$. The eigenvalues of $U$ are on its diagonal;
   they are the ____. The eigenvalues of $L$ are on its diagonal; they are all
   ____. The eigenvalues of $A$ are not the same as ____.

_Solution:_

_The eigenvalues of $U$ are on its diagonal; they are the (?):_

pivots of $A$

_The eigenvalues of $L$ are on its diagonal; they are all (?):_

$1$'s

_The eigenvalues of $A$ are not the same as (?):_

the eigenvalues of $U$ (the pivots)

8.

a. If you know that $x$ is an eigenvector, the way to find $\lambda$ is to ____.

_Solution:_

Solve $Ax = \lambda x$

b. If you know that $\lambda$ is an eigenvalue, the way to find $x$ is to ____.

_Solution:_

Solve $(A - \lambda)x = \mathbf{0}$

9. What do you do to the equation $Ax = \lambda x$, in order to prove (a), (b),
   and \(c\)?

a. $\lambda^2$ is an eigenvalue of $A^2$, as in Problem 4.

Take $Ax = \lambda x$, and then multiply both sides by $A$:

$$ AAx = A\lambda x = \lambda Ax $$

By substitution (and by the supposition):

$$ A^2x = \lambda(\lambda x) $$

$$ A^2x = \lambda^2x $$

b. $\lambda^{-1}$ is an eigenvalue of $A^{-1}$, as in Problem 3.

Take $Ax = \lambda x$, and apply $A^{-1}$ to both sides:

$$ A^{-1}Ax = A^{-1}\lambda x = \lambda A^{-1}x $$

$$ x = \lambda A^{-1}x $$

$$ A^{-1}x = \frac{1}{\lambda}x $$

$$ A^{-1}x = \lambda^{-1}x $$

c. $\lambda + 1$ is an eigenvalue of $A + I$, as in Problem 2.

Add $Ix$ to both sides of $Ax = \lambda x$:

$$ Ax + Ix = \lambda x + Ix $$

$$ (A + I)x = \lambda x + x $$

$$ (A + I)x = (\lambda + 1)x $$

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

_Solution:_

For $A$:

$$ |A - \lambda I| =
\begin{vmatrix}
.6 - \lambda & .2 \\
.4 & .8 - \lambda \\
\end{vmatrix} \\
= (.6 - \lambda)(.8 - \lambda) - (.2)(.4) \\
= \lambda^2 - 1.4\lambda + .4 \\
= (\lambda - .4)(\lambda - 1) \\
\to \lambda_1 = .4, \lambda_2 = 1
$$

$$ (A - \lambda_1 I)x_1 = \mathbf{0} \to \\
\left[\begin{array}{cc}
.2 & .2 \\
.4 & .4 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}-1\\1\end{bmatrix}
$$

$$ (A - \lambda_2 I)x_2 = \mathbf{0} \to \\
\left[\begin{array}{cc}
-.4 & .2 \\
.4 & -.2 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}1\\2\end{bmatrix}
$$

For $A^{\infty}$:

$$ |A^{\infty} - \lambda I| =
\begin{vmatrix}
\frac{1}{3} - \lambda && \frac{1}{3} \\
\frac{2}{3} && \frac{2}{3} - \lambda \\
\end{vmatrix} \\
= \left(\frac{1}{3} - \lambda\right)\left(\frac{2}{3} - \lambda\right) - \left(\frac{1}{3}\right)\left(\frac{2}{3}\right) \\
= \lambda^2 - \lambda \\
= \lambda(\lambda - 1) \\
\to \lambda_1 = 0, \lambda_2 = 1
$$

$$ (A^{\infty} - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{cc}
\frac{1}{3} && \frac{1}{3} \\
\frac{2}{3} && \frac{2}{3} \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}-1\\1\end{bmatrix}
$$

$$ (A^{\infty} - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{cc}
-\frac{2}{3} && \frac{1}{3} \\
\frac{2}{3} && -\frac{1}{3} \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}1\\2\end{bmatrix}
$$

_Explain from those answers why $A^{100}$ is close to $A^{\infty}$:_

Consider the $\lambda$'s for $A$: $\lambda_1 = .4, \lambda_2 = 1$. It has been
established in previous problems that as we take $A$ to various exponential
powers, (_i.e._ $A^2, A^3, \dots A^{100}$), that these $\lambda$'s are also
raised to the same exponential powers. So,
$\lambda_1^2 = .16, \lambda_1^3 = .064, \dots, \lambda^{100} = \text{number very close to } 0$.
Meanwhile, $\lambda_2 = 1$ means that no matter the power, the second $\lambda$
will remain $1$.

Thus, for $\lambda_1^n$, as $n \to \infty$, $\lambda_1^n \to 0$, and
$\lambda_2^n = 1$ no matter the value of $n$. This corresponds with our findings
for the $\lambda$'s of $A^{\infty}$, and thus we can infer that $A^{100}$ is
close to $A^{\infty}$ (or at least closer to $A^{\infty}$ than $A$ is).

11. Here is a strange fact about $2$ by $2$ matrices with eigenvalues
    $\lambda_1 \neq \lambda_2$: The columns of $A - \lambda_1I$ are multiples of
    the eigenvector $x_2$. Any idea why this should be?

Omitted.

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

_Solution:_

$$ |P - \lambda I| =
\begin{vmatrix}
.2 - \lambda & .4 & 0 \\
.4 & .8 - \lambda & 0 \\
0 & 0 & 1 - \lambda \\
\end{vmatrix} \\
= (.2 - \lambda)[(.8 - \lambda)(1 - \lambda) - (0)(1)] - (.4)[(.4)(1 - \lambda) - (0)(0)] + (0)[(.4)(0) - (.8 - \lambda)(0)] \\
= (.2 - \lambda)[\lambda^2 - 1.8\lambda + .8] - (.4)[.4 - .4\lambda] \\
= [.2\lambda^2 - \lambda^3 - .36\lambda + 1.8\lambda^2 + .16 - .8\lambda] - [.16 - .16\lambda] \\
= [-\lambda^3 + 2\lambda^2 - 1.16\lambda + .16] - [.16 - .16\lambda] \\
= -\lambda^3 + 2\lambda^2 - \lambda \\
= \lambda(-\lambda^2 + 2\lambda - 1) \\
= -\lambda(\lambda^2 - 2\lambda + 1) \\
= -\lambda(\lambda - 1)(\lambda - 1) \\
\to \lambda_1 = 0, \lambda_2 = 1, \lambda_3 = 1
$$

$$ (P - \lambda_1 I)x_1 = \mathbf{0} \to \\
\left[\begin{array}{ccc}
.2 & .4 & 0 \\
.4 & .8 & 0 \\
0 & 0 & 1 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\\x_{13}\end{bmatrix} =
\begin{bmatrix}{}0\\0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}-2\\1\\0\end{bmatrix}
$$

$$ (P - \lambda_2 I)x_2 = \mathbf{0} \to \\
\left[\begin{array}{ccc}
-.8 & .4 & 0 \\
.4 & -.2 & 0 \\
0 & 0 & 0 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\\x_{23}\end{bmatrix} =
\begin{bmatrix}{}0\\0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}1\\2\\0\end{bmatrix}
$$

Since $\lambda_2 = \lambda_3$, simply choose $x_{32} = 0, x_{33} = 1$ to find
$x_3$:

$$ x_3 = \begin{bmatrix}{}0\\0\\1\end{bmatrix} $$

_Find an eigenvector of $P$ with no zero components:_

Add $x_2 + x_3$:

$$ x_2 + x_3 =
\begin{bmatrix}{}1\\2\\0\end{bmatrix} + \begin{bmatrix}{}0\\0\\1\end{bmatrix} =
\begin{bmatrix}{}1\\2\\1\end{bmatrix}
$$

Because $x_2 + x_3$ is just a linear combination of two eigenvectors, it is also
an eigenvector for $P$, and in this case, we have found an eigenvector of $P$
that has no $0$ components. Note that this only works of $x_2, x_3$ are derived
from $\lambda_2 = \lambda_3$.

13. From the unit vector
    $u = \left(\dfrac{1}{6}, \dfrac{1}{6}, \dfrac{3}{6}, \dfrac{5}{6}\right)$
    construct the rank one projection matrix $P = uu^{\mathbf{T}}$. This matrix
    has $P^2 = P$ because $u^{\mathbf{T}}u = 1$.

_Solution:_

$$ P = uu^{\mathbf{T}} =
\begin{bmatrix}{}\frac{1}{6}\\\frac{1}{6}\\\frac{3}{6}\\\frac{5}{6}\end{bmatrix}
\left[\begin{array}{cccc}
\frac{1}{6} & \frac{1}{6} & \frac{3}{6} & \frac{5}{6} \\
\end{array}\right] =
\frac{1}{36}
\left[\begin{array}{cccc}
1 & 1 & 3 & 5 \\
1 & 1 & 3 & 5 \\
3 & 3 & 9 & 15 \\
5 & 5 & 25 & 25 \\
\end{array}\right]
$$

a. $Pu = u$ comes from $(uu^{\mathbf{T}})u = u(\text{\_\_\_\_})$. Then $u$ is an
eigenvector with $\lambda = 1$.

_Solution:_

$1$ since $u^{\mathbf{T}}u = 1$

b. If $v$ is perpendicular to $u$ show that $Pv = \mathbf{0}$. Then
$\lambda = 0$.

_Solution:_

$$ Pv = (uu^{\mathbf{T}})v = u(u^{\mathbf{T}}v) $$

Since $v \perp u$, it follows that $u^{\mathbf{T}v} = 0$

$$ Pv = (uu^{\mathbf{T}})v = u(u^{\mathbf{T}}v) = 0 $$

c. Find three independent eigenvectors of $P$ all with eigenvalue $\lambda = 0$.

_Solution:_

Notice the rows of $P$ are dependent, so we can just use the first row, choose
different values for $x_2, x_3, x_4$, and thus find three different
eigenvectors.

Choose $x_2 = 1, x_3 = 0, x_4 = 0$:

$$
x_1 + x_2 + 3x_3 + 5x_4 = 0 \to \\
x_1 + (1) + 3(0) + 5(0) = 0 \to \\
x_1 + 1 = 0 \to \\
x_1 = -1 \to \\
\text{eigenvector}_1 = \begin{bmatrix}{}-1\\1\\0\\0\end{bmatrix}
$$

Choose $x_2 = 0, x_3 = 1, x_4 = 0$:

$$
x_1 + x_2 + 3x_3 + 5x_4 = 0 \to \\
x_1 + (0) + 3(1) + 5(0) = 0 \to \\
x_1 + 3 = 0 \to \\
x_1 = -3 \to \\
\text{eigenvector}_2 = \begin{bmatrix}{}-3\\0\\1\\0\end{bmatrix}
$$

Choose $x_2 = 0, x_3 = 0, x_4 = 1$:

$$
x_1 + x_2 + 3x_3 + 5x_4 = 0 \to \\
x_1 + (0) + 3(0) + 5(1) = 0 \to \\
x_1 + 5 = 0 \to \\
x_1 = -5 \to \\
\text{eigenvector}_3 = \begin{bmatrix}{}-5\\0\\0\\1\end{bmatrix}
$$

14. Solve $\det(Q - \lambda I) = 0$ by the quadratic formula to reach
    $\lambda = \cos\theta \pm i\sin\theta$:

$$ Q =
\left[\begin{array}{rr}
\cos\theta & -\sin\theta \\
\sin\theta & \cos\theta \\
\end{array}\right]
$$

rotates the $xy$ plane by the angle $\theta$. No real $\lambda$'s.

Find the eigenvectors of $Q$ by solving $(Q - \lambda I)x = \mathbf{0}$. Use
$i^2 = -1$.

_Solution:_

_Solve $\det(Q - \lambda I) = 0$ by the quadratic formula to reach
$\lambda = \cos\theta \pm i\sin\theta$:_

$$ |Q - \lambda I| =
\begin{vmatrix}
\cos\theta - \lambda & -\sin\theta \\
\sin\theta & \cos\theta - \lambda \\
\end{vmatrix} \\
= (\cos\theta - \lambda)(\cos\theta - \lambda) - (-\sin\theta)(\sin\theta) \\
= (\lambda^2 - 2\lambda\cos\theta + \cos^2\theta) - (-\sin^2\theta) \\
= \lambda^2 - 2\lambda\cos\theta + \cos^2\theta + \sin^2\theta \\
= \lambda^2 - 2\cos\theta\lambda + 1 \\
$$

$$ \lambda = \frac{-(-2\cos\theta) \pm \sqrt{(2\cos\theta)^2 - 4(1)(1)}}{2(1)} $$

$$ \lambda = \frac{2\cos\theta \pm \sqrt{4\cos^2\theta - 4}}{2} $$

$$ \lambda = \frac{2\cos\theta \pm \sqrt{4(\cos^2\theta - 1)}}{2} $$

$$ \lambda = \frac{2\cos\theta \pm 2\sqrt{\cos^2\theta - 1}}{2} $$

$$ \lambda = \cos\theta \pm \sqrt{\cos^2\theta - 1} $$

$$ \lambda = \cos\theta \pm \sqrt{-\sin^2\theta} $$

$$ \lambda = \cos\theta \pm \sin\theta\sqrt{-1} $$

$$ \lambda = \cos\theta \pm i\sin\theta $$

$$ \lambda_1 = \cos\theta + i\sin\theta $$

$$ \lambda_2 = \cos\theta - i\sin\theta $$

_Find the eigenvectors of $Q$ by solving $(Q - \lambda I)x = \mathbf{0}$. Use
$i^2 = -1$:_

Finding $x_1$:

$$ (Q - \lambda_1 I) x_1 = \mathbf{0} \to \\
\left[\begin{array}{rr}
-i\sin\theta & -\sin\theta \\
\sin\theta & -i\sin\theta \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to \\
x_1 = \begin{bmatrix}{}\text{?}\\\text{?}\end{bmatrix}
$$

To solve,take $x_{12} = 1$, then:

$$ -i\sin\theta(x_{11}) = \sin\theta $$

$$ -ix_{11} = 1 $$

$$ ix_{11} = -1 $$

$$ iix_{11} = -1i $$

$$ -x_{11} = -i $$

$$ x_{11} = i $$

Thus:

$$ x_1 = \begin{bmatrix}{}i\\1\end{bmatrix} $$

Find $x_2$:

$$ (Q - \lambda_2 I) x_2 = \mathbf{0} \to \\
\left[\begin{array}{rr}
i\sin\theta & -\sin\theta \\
\sin\theta & i\sin\theta \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to \\
x_{22} = \begin{bmatrix}{}\text{?}\\\text{?}\end{bmatrix}
$$

To find $x_2$, set $x_{22} = 1$, then:

$$ i\sin\theta(x_{21}) = -\sin\theta $$

$$ i\sin\theta(x_{21}) = \sin\theta $$

$$ ix_{21} = 1 $$

$$ iix_{21} = 1i $$

$$ -x_{21} = i $$

$$ x_{21} = -i $$

Thus:

$$ x_2 = \begin{bmatrix}{}-i\\1\end{bmatrix} $$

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

_Solution:_

For first $P$:

$$ |P - \lambda I| =
\begin{vmatrix}
0 - \lambda & 1 & 0 \\
0 & 0 - \lambda & 1 \\
1 & 0 & 0 - \lambda \\
\end{vmatrix} \\
= (-\lambda)[(-\lambda)(-\lambda) - (1)(0)] - (1)[(0)(-\lambda) - (1)(1)] + (0)[(0)(0) - (-\lambda)(1)] \\
= (-\lambda)[\lambda^2] - (1)[-1] \\
= -\lambda^3 + 1 \\
\to \lambda^3 - 1 = 0 \\
$$

Since from the problem statement we know that one of our $\lambda$'s is $1$, we
know one of our factors is $(\lambda - 1)$. Then just use the
[difference of cubes](https://www.cuemath.com/difference-of-cubes-formula/)
formula:

_Difference of cubes formula:_

$$ a^3 - b^3 = (a - b)(a^2 + ab + b^2) $$

So, our new $\lambda$ expression is:

$$ = (\lambda - 1)(\lambda^2 + \lambda + 1) $$

Now, use the quadratic formula on the second term:

$$ \lambda = \frac{-(1) \pm \sqrt{(1)^2 - 4(1)(1)}}{2(1)} $$

$$ \lambda = \frac{-1 \pm \sqrt{-3}}{2} $$

$$ \lambda = \frac{-1 \pm i\sqrt{3}}{2} $$

Thus our two other lambda's are:

$$ \lambda_2 = -\frac{1}{2} + i\frac{\sqrt{3}}{2} $$

$$ \lambda_3 = -\frac{1}{2} - i\frac{\sqrt{3}}{2} $$

16. The determinant of $A$ equals the product
    $\lambda_1\lambda_2\cdots\lambda_n$. Start with the polynomial
    $\det(A - \lambda I)$ separated into its $n$ factors (always possible). Then
    set $\lambda = 0$:

$$ \det(A - \lambda I) = (\lambda_1 - \lambda)(\lambda_2 - \lambda)\cdots(\lambda_n - \lambda) $$

so $\det A =$ ____.

Check this rule in Example 1 where the Markov matrix has $\lambda = 1$ and
$\dfrac{1}{2}$.

_Solution:_

If we set $\lambda = 0$, notice that the given formula becomes:

$$ \det(A - (0)I) = \det(A) = (\lambda_1)(\lambda_2)\cdots(\lambda_n) $$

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

_Solution:_

$$ \lambda = \frac{-(-(a + d)) \pm \sqrt{(-(a + d))^2 - 4(1)(ad - bc)}}{2(1)} $$

$$ \lambda = \frac{-(-d - a) \pm \sqrt{(-d - a)^2 - 4(1)(ad - bc)}}{2(1)} $$

$$ \lambda = \frac{(a + d) \pm \sqrt{(-d - a)^2 - 4(1)(ad - bc)}}{2(1)} $$

$$ \lambda = \frac{(a + d) \pm \sqrt{d^2 - 2ad + a^2 + 4bc}}{2} $$

The quadratic formula gives these two eigenvalues.

Their sum is $a + d$.

If $A$ has $\lambda_1 = 3, \lambda_2 = 4$, then:

$$ \det(A - \lambda I) = (\lambda - 3)(\lambda - 4) = \lambda^2 - 7\lambda + 12 $$

18. If $A$ has $\lambda_1 = 4$ and $\lambda_2 = 5$ then
    $\det(A - \lambda I) = (\lambda - 4)(\lambda - 5) = \lambda^2 - 9\lambda + 20$.
    Find three matrices that have trace $a + d = 9$ and determinant $20$ and
    $\lambda = 4, 5$.

_Solution:_

The easiest strategy is use the original $\lambda$'s as main diagonals and then
add subtract from them, adjusting the reverse diagonal accordingly to ensure the
determinant is still $20$, and the trace is still $9$.

$$ A_1 =
\left[\begin{array}{cc}
4 & 0 \\
0 & 5 \\
\end{array}\right]
$$

$$ A_2 =
\left[\begin{array}{rr}
3 & -1 \\
2 & 6 \\
\end{array}\right]
$$

$$ A_3 =
\left[\begin{array}{cc}
2 & 3 \\
-2 & 7 \\
\end{array}\right]
$$

19. A $3$ by $3$ matrix $B$ is known to have eigenvalues $0, 1, 2$. This
    information is enough to find three of these (give the answers where
    possible):

a. the rank of $B$

Since one of the eigenvalues is $0$, we know that is one free variable, thus
$r = n - r = 3 - 1 = 2$.

b. The determinant of $B^{\mathbf{T}}B$

Since we know that $B$ is singular, we know that
$|B| = 0 \to |B^{\mathbf{T}}| = 0 \to |B^{\mathbf{T}}B| = 0$.

c. the eigenvalues of $B^{\mathbf{T}}B$

We cannot answer this directly without knowing the exact values of $B$.

d. the eigenvalues of $(B^2 + I)^{-1}$.

The eigenvalues of $B^2$ are the eigenvalues of $B$, each squared, $0, 1, 4$,
then shifted by $1$ since we add $I$, is $1, 2, 5$, then inverted, means that
they are $1/{\text{eigenvalue}}$: $1, \dfrac{1}{2}, \dfrac{1}{5}$.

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

_Solution:_

For $A$:

$$ |A - \lambda I| =
\begin{vmatrix}
0 -\lambda & 1 \\
\text{*} & \text{*} - \lambda \\
\end{vmatrix} \\
= (-\lambda)(\text{*} - \lambda) - (1)(\text{*}) \\
= \lambda^2 - \text{*}\lambda - \text{*}
$$

$$ (\lambda - 4)(\lambda - 7) = \lambda^2 - 11\lambda + 28 $$

$$ A = \left[\begin{array}{cc} 0 & 1 \\ -28 & 11 \\ \end{array}\right] $$

For $C$:

For differentiation sake, let's call each $\text{*}$ their own variable name:

$$ |C - \lambda I| =
\begin{vmatrix}
0 - \lambda & 1 & 0 \\
0 & 0 - \lambda & 1 \\
a & b & c - \lambda \\
\end{vmatrix} \\
= (0 - \lambda)[(0 - \lambda)(c - \lambda) - (1)(b)] - (1)[(0)(c - \lambda) - (1)(a)] + (0)[(0)(b) - (0 - \lambda)(a)] \\
= (-\lambda)[(-\lambda)(c - \lambda) - b] - [-a] \\
= (-\lambda)[\lambda^2 - c\lambda  - b] + a \\
= -\lambda^3 + c\lambda^2 + b\lambda + a \\
$$

$$
(\lambda - 1)(\lambda - 2)(\lambda - 3) = \\
(\lambda^2 - 3\lambda + 2)(\lambda - 3) = \\
\lambda^2(\lambda - 3) - 3\lambda(\lambda - 3) + 2(\lambda - 3) = \\
\lambda^3 - 3\lambda^2 - 3\lambda^2 + 9\lambda + 2\lambda - 6 = \\
\lambda^3 - 6\lambda^2 + 11\lambda - 6 = \\
-\lambda^3 + 6\lambda^2 - 11\lambda + 6 \\
$$

Now set equal:

$$ -\lambda^3 + 6\lambda^2 - 11\lambda + 6 = -\lambda^3 + c\lambda^2 + b\lambda + a $$

So, $a = 6, b = -11, c = 6$

$$ C =
\left[\begin{array}{rrr}
0 & 1 & 0 \\
0 & 0 & 1 \\
6 & -11 & 6 \\
\end{array}\right]
$$

21. The eigenvalues of $A$ equal the eigenvalues of $A^{\mathbf{T}}$. This is
    because $\det(A - \lambda I)$ equals $\det(A^{\mathbf{T}} - \lambda I)$.
    That is true because ____. Show by an example that the eigenvectors of $A$
    and $A^{\mathbf{T}}$ are _not_ the same.

_Solution:_

_That is true because (?):_

For all square matrices $A$:

$$ \det(A) = \det(A^{\mathbf{T}}) $$

_Show by an example that the eigenvectors of $A$ and $A^{\mathbf{T}}$ are _not_
the same:_

$$ A =
\left[\begin{array}{cc}
1 & 0 \\
1 & 0 \\
\end{array}\right]
$$

$$ |A - \lambda I| =
\begin{vmatrix}
1 - \lambda & 0 \\
1 & -\lambda \\
\end{vmatrix} \\
= (1 - \lambda)(-\lambda) - (0)(1) \\
= \lambda^2 - \lambda \\
= \lambda(\lambda - 1) \\
\to \lambda_1 = 0, \lambda_2 = 1
$$

$$ (A - \lambda_1 I)x_1 = \mathbf{0} \to \\
\left[\begin{array}{cc}
1 & 0 \\
1 & 0 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}0\\1\end{bmatrix}
$$

$$ (A - \lambda_2 I)x_2 = \mathbf{0} \to \\
\left[\begin{array}{cc}
0 & 0 \\
0 & -1 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}0\\1\end{bmatrix}
$$

$$ A^{\mathbf{T}} =
\left[\begin{array}{cc}
1 & 1 \\
0 & 0 \\
\end{array}\right]
$$

$$ (A^{\mathbf{T}} - \lambda_1 I)x_1 = \mathbf{0} \to \\
\left[\begin{array}{cc}
1 & 1 \\
0 & 0 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}-1\\1\end{bmatrix}
$$

$$ (A^{\mathbf{T}} - \lambda_2 I)x_2 = \mathbf{0} \to \\
\left[\begin{array}{cc}
0 & 1 \\
0 & -1 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}1\\-1\end{bmatrix}
$$

22. Construct any $3$ by $3$ Markov matrix $M$: positive entries down each
    column add to $1$. Show that $M^{\mathbf{T}}(1, 1, 1) = (1, 1, 1)$. By
    Problem 21, $\lambda = 1$ is also an eigenvalue of $M$. Challenge: A $3$ by
    $3$ singular Markov matrix with trace $\dfrac{1}{2}$ has what $\lambda$'s?

_Solution:_

_Construct any $3$ by $3$ Markov matrix $M$: positive entries down each column
add to $1$:_

All entries must be positive, and all columns must add to $1$ when their entries
are summed together.

$$ M =
\left[\begin{array}{ccc}
.8 & .2 & .3 \\
.1 & .7 & .4 \\
.1 & .1 & .3 \\
\end{array}\right]
$$

_Show that $M^{\mathbf{T}}(1, 1, 1) = (1, 1, 1)$:_

$$ M^{\mathbf{T}}\begin{bmatrix}{}1\\1\\1\end{bmatrix} =
\left[\begin{array}{ccc}
.8 & .1 & .1 \\
.2 & .7 & .1 \\
.3 & .4 & .3 \\
\end{array}\right]
\begin{bmatrix}{}1\\1\\1\end{bmatrix} \\
= \begin{bmatrix}{}.8 + .1 + .1\\.2 + .7 + .1\\.3 + .4 + .3\end{bmatrix} =
\begin{bmatrix}{}1\\1\\1\end{bmatrix}
$$

_Challenge:_

Omitted.

23. Find three $2$ by $2$ matrices that have $\lambda_1 = \lambda_2 = 0$. The
    trace is zero and the determinant is zero. $A$ might not be the zero matrix
    but check that $A^2 = 0$.

_Solution:_

For all three $A$'s, this must be true:

$$ |A - \lambda I| = \lambda^2 $$

To find the general formula, consider a generic $A$:

$$ A =
\left[\begin{array}{cc}
a & b \\
c & d \\
\end{array}\right]
$$

Then the generic $\lambda$ formula would be:

$$ |A - \lambda I| =
\begin{vmatrix}
a - \lambda & b \\
c & d - \lambda \\
\end{vmatrix} \\
= (a - \lambda)(d - \lambda) - (b)(c) = \\
= \lambda^2 - d\lambda - a\lambda + ad - bc \\
= \lambda^2 - (a + d)\lambda + (ad - bc) \\
$$

Since this must equal $\lambda^2$, it follows that:

$$ a + d = 0 $$

and

$$ ad - bc = 0 $$

$$ a = -d $$

and

$$ ad = bc $$

So:

$$ (-d)d = bc $$

$$ -d^2 = bc $$

or

$$ -a^2 = bc $$

From this we have a few ideas:

$$ A_1 =
\left[\begin{array}{rr}
-1 & \frac{1}{4} \\
-4 & 1 \\
\end{array}\right]
$$

$$ A_2 =
\left[\begin{array}{rr}
1 & -2 \\
\frac{1}{2} & -1 \\
\end{array}\right]
$$

$$ A_3 =
\left[\begin{array}{rr}
2 & \frac{1}{16} \\
-64 & -2 \\
\end{array}\right]
$$

Checks for each squared reveal they indeed = $0$.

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

_Solution:_

$$ |A - \lambda I| =
\begin{vmatrix}
2 - \lambda & 1 & 2 \\
4 & 2 - \lambda & 4 \\
2 & 1 & 2 - \lambda \\
\end{vmatrix} \\
= (2 - \lambda)[(2 - \lambda)(2 - \lambda) - (4)(1)] - (1)[(4)(2 - \lambda) - (4)(2)] + (2)[(4)(1) - (2 - \lambda)(2)] \\
= (2 - \lambda)[\lambda^2 - 4\lambda + 4 - 4] - [8 - 4\lambda - 8] + (2)[4 - (4 - 2\lambda)] \\
= (2 - \lambda)[\lambda^2 - 4\lambda] - [-4\lambda] + (2)[4 - 4 + 2\lambda] \\
= (2 - \lambda)[\lambda^2 - 4\lambda] - [-4\lambda] + (2)[2\lambda] \\
= (2 - \lambda)[\lambda^2 - 4\lambda] + 4\lambda + 4\lambda \\
= (2 - \lambda)[\lambda^2 - 4\lambda] + 8\lambda \\
= [\lambda^2(2 - \lambda) - (4\lambda)(2 - \lambda)] + 8\lambda \\
= [(2\lambda^2 - \lambda^3) - (4\lambda)(2 - \lambda)] + 8\lambda \\
= [(2\lambda^2 - \lambda^3) - (8\lambda - 4\lambda^2)] + 8\lambda \\
= [2\lambda^2 - \lambda^3 - 8\lambda + 4\lambda^2] + 8\lambda \\
= [-\lambda^3 + 6\lambda^2 - 8\lambda] + 8\lambda \\
= -\lambda^3 + 6\lambda^2 - 8\lambda + 8\lambda \\
= -\lambda^3 + 6\lambda^2 \\
= \lambda^3 - 6\lambda^2 \\
= \lambda^2(\lambda - 6) \\
$$

$$ \lambda_1 = 0, \lambda_2 = 0, \lambda_3 = 6 $$

$$ (A - \lambda_1 I)x_1 = \mathbf{0} \to \\
\left[\begin{array}{ccc}
2 & 1 & 2 \\
4 & 2 & 4 \\
2 & 1 & 2 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\\x_{13}\end{bmatrix} =
\begin{bmatrix}{}0\\0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}-1\\2\\0\end{bmatrix},
x_2 = \begin{bmatrix}{}-1\\0\\1\end{bmatrix}
$$

$$ (A - \lambda_3 I)x_3 = \mathbf{0} \to \\
\left[\begin{array}{rrr}
-4 & 1 & 2 \\
4 & -4 & 4 \\
2 & 1 & -4 \\
\end{array}\right]
\begin{bmatrix}{}x_{31}\\x_{32}\\x_{33}\end{bmatrix} =
\begin{bmatrix}{}0\\0\\0\end{bmatrix} \to
x_3 = \begin{bmatrix}{}\text{?}\\\text{?}\\\text{?}\end{bmatrix}
$$

We only have one free variable, do elimination to see:

$$
\left[\begin{array}{rrr}
-4 & 1 & 2 \\
4 & -4 & 4 \\
2 & 1 & -4 \\
\end{array}\right] \to
\left[\begin{array}{rrr}
-4 & 1 & 2 \\
0 & -3 & 6 \\
2 & 1 & -4 \\
\end{array}\right] \to
\left[\begin{array}{rrr}
-4 & 1 & 2 \\
0 & -3 & 6 \\
0 & \frac{3}{2} & -3 \\
\end{array}\right] \to
\left[\begin{array}{rrr}
-4 & 1 & 2 \\
0 & -3 & 6 \\
0 & 0 & 0 \\
\end{array}\right] = U
$$

Choose $x_{33} = 1$, then:

$$ -3x_{32} + 6x_{33} = 0 \to -3x_{32} + 6 = 0 \to -3x_{32} = -6 \to x_{32} = 2 $$

$$ -4x_{31} + 1x_{32} + 2x_{33} = 0 \to -4x_{31} + 1(2) + 2(1) = 0 \to -4x_{31} + 2 + 2 = 0 \to -4x_{31} + 4 = 0 \to x_{31} = 1 $$

So:

$$ x_3 = \begin{bmatrix}{}1\\2\\1\end{bmatrix} $$

25. Suppose $A$ and $B$ have the same eigenvalues $\lambda_1, \dots, \lambda_n$
    with the same independent eigenvectors $x_1, \dots, x_n$. Then $A = B$.
    _Reason_: Any vector $x$ is a combination $c_1x_1 + \cdots + c_nx_n$. What
    is $Ax$? What is $Bx$?

Omitted.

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

_Solution:_

This matrix is already upper triangular, so:

$$ |A - \lambda I| =
|B - \lambda I| \cdot |D - \lambda I|
$$

Since we know the eigenvalues, we can find these two terms values and substitute
like so:

$$ |A - \lambda I| =
(\lambda - 1)(\lambda - 2) \cdot (\lambda - 5)(\lambda - 7)
$$

So the eigenvalues of the 4 by 4 matrix $A$ are:

$$ \lambda_1 = 1, \lambda_2 = 2, \lambda_3 = 5, \lambda_4 = 7 $$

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

Omitted.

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

Omitted.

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

Omitted.

30. When $a + b = c + d$ show that $(1, 1)$ is an eigenvector and find both
    eigenvalues:

$$ A =
\left[\begin{array}{cc}
a & b \\
c & d \\
\end{array}\right]
$$

Omitted.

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

Omitted.

32. Suppose $A$ has eigenvalues $0, 3, 5$ with independent eigenvectors
    $u, v, w$.

a. Give a basis for the nullspace and a basis for the column space.

_Solution:_

A basis for the nullspace is $u$ (since $u$ is an eigenvector that corresponds
to eigenvalue $0$).

By similar logic, $v, w$ are a basis for the column space.

b. Find a particular solution to $Ax = v + w$. Find all solutions.

_Solution:_

$$ x_{\text{complete}} = x_{\text{particular}} + x_{\text{null}} $$

$$ A(v + w) = 3v + 5w $$

$$ x = \frac{1}{3}v + \frac{1}{5}w $$

c. $Ax = u$ has no solution. If it did then ____ would be in the column space.

_Solution:_

$u$

---

Page 325

## Problem Set 6.2

**Questions 1-7 are about the eigenvalue and eigenvector matrices $\Lambda$ and
$X$.

1.

a. Factor these two matrices into $A\Lambda X^{-1}$:

$$ A =
\left[\begin{array}{cc}
1 & 2 \\
0 & 3 \\
\end{array}\right]
$$

and

$$ A =
\left[\begin{array}{cc}
1 & 1 \\
3 & 3 \\
\end{array}\right]
$$

_Solution:_

First $A$:

$$ A =
\left[\begin{array}{cc}
1 & 2 \\
0 & 3 \\
\end{array}\right]
$$

$$ |A - \lambda I| =
\begin{vmatrix}
1 - \lambda & 2 \\
0 & 3 - \lambda \\
\end{vmatrix} \\
= (1 - \lambda)(3 - \lambda) - (2)(0) \\
= \lambda^2 - 4\lambda + 3 \\
= (\lambda - 3)(\lambda - 1) \\
\to \lambda_1 = 1, \lambda_2 = 3
$$

$$ (A - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{cc}
0 & 2 \\
0 & 2 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}1\\0\end{bmatrix}
$$

$$ (A - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{rr}
-2 & 2 \\
0 & 0 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}1\\1\end{bmatrix}
$$

Now, set up these $x$'s in the eigenvector matrix $X$:

$$ X =
\left[\begin{array}{cc}
1 & 1 \\
0 & 1 \\
\end{array}\right]
$$

Similarly, set up the $\lambda$'s in the eigenvalue matrix $\Lambda$ (respect
the ordering from $X$).

$$ \Lambda =
\left[\begin{array}{cc}
1 & 0 \\
0 & 3 \\
\end{array}\right]
$$

Now, find $X^{-1}$ via Gauss-Jordan:

$$
\left[\begin{array}{cc}
X & I \\
\end{array}\right] =
\left[\begin{array}{cc|cc}
1 & 1 & 1 & 0 \\
0 & 1 & 0 & 1 \\
\end{array}\right] \to
\left[\begin{array}{rr|rr}
1 & 0 & 1 & -1 \\
0 & 1 & 0 & 1 \\
\end{array}\right] \to
\left[\begin{array}{rr}
1 & -1 \\
0 & 1 \\
\end{array}\right] = X^{-1}
$$

Finally, check that $A = X\Lambda X^{-1}$:

$$ X\Lambda X^{-1} =
\left[\begin{array}{cc}
1 & 1 \\
0 & 1 \\
\end{array}\right]
\left[\begin{array}{cc}
1 & 0 \\
0 & 3 \\
\end{array}\right]
\left[\begin{array}{rr}
1 & -1 \\
0 & 1 \\
\end{array}\right] =
\left[\begin{array}{cc}
1 & 3 \\
0 & 3 \\
\end{array}\right]
\left[\begin{array}{rr}
1 & -1 \\
0 & 1 \\
\end{array}\right] =
\left[\begin{array}{cc}
1 & 2 \\
0 & 3 \\
\end{array}\right] = A
$$

Second $A$:

$$ A =
\left[\begin{array}{cc}
1 & 1 \\
3 & 3 \\
\end{array}\right]
$$

$$ |A - \lambda I| =
\begin{vmatrix}
1- \lambda & 1 \\
3 & 3 - \lambda \\
\end{vmatrix} \\
= (1 - \lambda)(3 - \lambda) - (1)(3) \\
= \lambda^2 - 4\lambda + 3 - 3 \\
= \lambda^2 - 4\lambda \\
= \lambda(\lambda - 4) \\
\to \lambda_1 = 0, \lambda_2 = 4
$$

$$ (A - \lambda_1)x_1 = \mathbf{0}  \to \\
\left[\begin{array}{cc}
1 & 1 \\
3 & 3 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}-1\\1\end{bmatrix}
$$

$$ (A - \lambda_2)x_2 = \mathbf{0}  \to \\
\left[\begin{array}{cc}
-3 & 1 \\
3 & -1 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}1\\3\end{bmatrix}
$$

Now, find $X$:

$$ X =
\left[\begin{array}{rr}
-1 & 1 \\
1 & 3 \\
\end{array}\right]
$$

Now find $\Lambda$:

$$ \Lambda =
\left[\begin{array}{cc}
0 & 0 \\
0 & 4 \\
\end{array}\right]
$$

Now find $X^{-1}$ (via Gauss-Jordan):

$$
\left[\begin{array}{cc}
X & I \\
\end{array}\right] =
\left[\begin{array}{rr|rr}
-1 & 1 & 1 & 0 \\
1 & 3 & 0 & 1 \\
\end{array}\right] \to
\left[\begin{array}{rr|rr}
1 & -1 & -1 & 0 \\
1 & 3 & 0 & 1 \\
\end{array}\right] \to $$

$$
\left[\begin{array}{rr|rr}
1 & -1 & -1 & 0 \\
0 & 4 & 1 & 1 \\
\end{array}\right] \to
\left[\begin{array}{rr|rr}
1 & -1 & -1 & 0 \\
0 & 1 & \frac{1}{4} & \frac{1}{4} \\
\end{array}\right] \to
\left[\begin{array}{rr|rr}
1 & 0 & -\frac{3}{4} & \frac{1}{4} \\
0 & 1 & \frac{1}{4} & \frac{1}{4} \\
\end{array}\right] \to
\left[\begin{array}{rr}
-\frac{3}{4} & \frac{1}{4} \\
\frac{1}{4} & \frac{1}{4} \\
\end{array}\right] = X^{-1}
$$

Check $A = X\Lambda X^{-1}$

$$ X\Lambda X^{-1} =
\left[\begin{array}{rr}
-1 & 1 \\
1 & 3 \\
\end{array}\right]
\left[\begin{array}{cc}
0 & 0 \\
0 & 4 \\
\end{array}\right]
\left[\begin{array}{rr}
-\frac{3}{4} & \frac{1}{4} \\
\frac{1}{4} & \frac{1}{4} \\
\end{array}\right] =
\left[\begin{array}{rr}
0 & 4 \\
0 & 12 \\
\end{array}\right]
\left[\begin{array}{rr}
-\frac{3}{4} & \frac{1}{4} \\
\frac{1}{4} & \frac{1}{4} \\
\end{array}\right] =
\left[\begin{array}{cc}
1 & 1 \\
3 & 3 \\
\end{array}\right] = A
$$

b. If $A = X\Lambda X^{-1}$ then $A^3 = (\ )(\ )(\ )$ and
$A^{-1} = (\ )(\ )(\ )$.

_Solution:_

$$
A^{3} = (X\Lambda X^{-1})(X\Lambda X^{-1})(X\Lambda X^{-1}) \\
= X\Lambda X^{-1}X\Lambda X^{-1}X\Lambda X^{-1} \\
= X\Lambda (X^{-1}X)\Lambda (X^{-1}X)\Lambda X^{-1} \\
= X\Lambda(I)\Lambda(I)\Lambda X^{-1} \\
= X\Lambda\Lambda\Lambda X^{-1} \\
= X\Lambda^3X^{-1} \\
$$

$$
A^{-1} = (X \Lambda X^{-1})^{-1} \\
= X\Lambda^{-1}X^{-1}
$$

2. If $A$ has $\lambda_1 = 2$ and eigenvector
   $x_1 = \begin{bmatrix}{}1\\0\end{bmatrix}$ and $\lambda_2 = 5$ with
   $x_2 = \begin{bmatrix}{}1\\1\end{bmatrix}$, use $X\Lambda X^{-1}$ to find
   $A$. No other matrix has the same $\lambda$'s and $x$'s.

_Solution:_

$$ X =
\left[\begin{array}{cc}
1 & 1 \\
0 & 1 \\
\end{array}\right]
$$

$$ \Lambda =
\left[\begin{array}{cc}
2 & 0 \\
0 & 5 \\
\end{array}\right]
$$

$$
\left[\begin{array}{cc}
X & I \\
\end{array}\right] =
\left[\begin{array}{cc|cc}
1 & 1 & 1 & 0 \\
0 & 1 & 0 & 1 \\
\end{array}\right] \to
\left[\begin{array}{rr|rr}
1 & 0 & 1 & -1 \\
0 & 1 & 0 & 1 \\
\end{array}\right] \to
\left[\begin{array}{rr}
1 & -1 \\
0 & 1 \\
\end{array}\right] = X^{-1}
$$

$$ X\Lambda X^{-1} =
\left[\begin{array}{cc}
1 & 1 \\
0 & 1 \\
\end{array}\right]
\left[\begin{array}{cc}
2 & 0 \\
0 & 5 \\
\end{array}\right]
\left[\begin{array}{rr}
1 & -1 \\
0 & 1 \\
\end{array}\right] \\
= \left[\begin{array}{cc}
2 & 5 \\
0 & 5 \\
\end{array}\right]
\left[\begin{array}{rr}
1 & -1 \\
0 & 1 \\
\end{array}\right] =
\left[\begin{array}{rr}
2 & 3 \\
0 & 5 \\
\end{array}\right] = A
$$

3. Suppose $A = X \Lambda X^{-1}$. What is the eigenvalue matrix for $A + 2I$?
   What is the eigenvector matrix? Check that $A + 2I = (\ )(\ )(\ )^{-1}$.

_Solution:_

_What is the eigenvalue matrix for $A + 2I$?:_

If $A = X \Lambda X^{-1}$, it follows that $\Lambda$ is the eigenvalue matrix
for $A$. Thus, the eigenvalue matrix for $A + 2I$ is $\Lambda + 2I$.

_What is the eigenvector matrix?:_

The eigenvector matrix for $A$ is $X$, and adding $2I$ to $A$ does not change
the eigenvector matrix for $A + 2I$, thus the eigenvector matrix for $A + 2I$ is
$X$.

_Check that $A + 2I = (\ )(\ )(\ )^{-1}$:_

$$
A + 2I \\
= (X)(\Lambda + 2I)(X)^{-1} \\
= X\Lambda X^{-1} + X2IX^{-1} \\
= X\Lambda X^{-1} + 2XIX^{-1} \\
= X\Lambda X^{-1} + 2XX^{-1} \\
= X\Lambda X^{-1} + 2I \\
= A + 2I \\
$$

4. True or false: If the columns of $X$ (eigenvectors of $A$) are linearly
   independent, then

a. $A$ is invertible

False, if the columns of $X$ are linearly independent, this tells us if any of
the eigenvalues $\lambda = 0$ (which would tell us if $A$ is invertible or not).

b. $A$ is diagonalizable

True, if $X$ is linearly independent, then $X^{-1}$ exists, and this means
$A = X\Lambda X^{-1}$ is possible, which confirms that $A$ is diagonalizable.

c. $X$ is invertible

Yes, by the definition for invertible, if the columns of $X$ are linearly
independent, then $X$ is invertible.

d. $X$ is diagonalizable

False, in order to determine this, we would need to find the eigenvectors of
$X$.

5. If the eigenvectors of $A$ are the columns of $I$, then $A$ is a ____ matrix.
   If the eigenvector matrix $X$ is triangular, then $X^{-1}$ is triangular.
   Prove that $A$ is also triangular.

_Solution:_

_If the eigenvectors of $A$ are the columns of $I$, then $A$ is a (?) matrix:_

diagonal

More succinctly, if $X = I$, then $A = X\Lambda X^{-1} = \Lambda$, and thus $A$
is diagonal.

_Prove that $A$ is also triangular:_

**Proof:**

Suppose $A$ is any matrix where the eigenvector matrix of $A$, $X$, is
triangular. It is known then that $X^{-1}$ is also triangular.

It is to be shown that $A$ is also triangular.

Consider the eigenvector/eigenvalue equation for $A$:

$$ A = X\Lambda X^{-1} $$

Where $\Lambda$ is the eigenvalue matrix. By the definition for $\Lambda$, a
generic form of $\Lambda$ is the identity matrix where each eigenvalue
$\lambda_{ij}$ occupies the diagonal, and $0$'s occupy all other components:

$$ \Lambda =
\left[\begin{array}{cccc}
\lambda_{11} & 0 & \dots & 0 \\
0 & \lambda_{22} & \dots & 0 \\
0 & 0 & \ddots & 0 \\
0 & 0 &\dots & \lambda_{nn}
\end{array}\right]
$$

This means that $\Lambda$ is always diagonal.

In the case where $X$ is upper triangular, it follows that $X^{-1}$ is also
upper triangular, then multiplying $X \Lambda X^{-1}$ will also remain upper
triangular, and therefore $A$ is upper triangular.

Similar reasoning applies when $X$ is lower triangular, leading to the
conclusion that $A$ is lower triangular.

In both cases, it can be concluded that $A$ is triangular.

This is what was to be shown.

Q.E.D.

6. Describe all matrices $X$ that diagonalize this matrix $A$ (find all
   eigenvectors):

$$ A =
\left[\begin{array}{cc}
4 & 0 \\
1 & 2 \\
\end{array}\right]
$$

Then describe all matrices that diagonalize $A^{-1}$.

_Solution:_

_Describe all matrices $X$ that diagonalize this matrix $A$ (find all
eigenvectors):_

$$ |A - \lambda I| =
\begin{vmatrix}
4 - \lambda & 0 \\
1 & 2 - \lambda \\
\end{vmatrix} \\
= (4 - \lambda)(2 - \lambda) - (0)(1) \\
= \lambda^2 - 6\lambda + 8 \\
= (\lambda - 2)(\lambda - 4) \\
\to \lambda_1 = 2, \lambda_2 = 4
$$

$$ (A - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{cc}
2 & 0 \\
1 & 0 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}0\\1\end{bmatrix}
$$

$$ (A - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{cc}
0 & 0 \\
1 & -2 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}2\\1\end{bmatrix}
$$

$$ X =
\left[\begin{array}{cc}
0 & 2 \\
1 & 1 \\
\end{array}\right]
$$

All matrices of any nonzero scalar multiples times the columns of $X$ will
diagonalize $A$.

_Then describe all matrices that diagonalize $A^{-1}$:_

$$
\left[\begin{array}{cc}
A & I \\
\end{array}\right] =
\left[\begin{array}{cc|cc}
4 & 0 & 1 & 0 \\
1 & 2 & 0 & 1 \\
\end{array}\right] \to
\left[\begin{array}{cc|cc}
1 & 0 & \frac{1}{4} & 0 \\
1 & 2 & 0 & 1 \\
\end{array}\right] \to
$$

$$
\left[\begin{array}{rr|rr}
1 & 0 & \frac{1}{4} & 0 \\
0 & 2 & -\frac{1}{4} & 1 \\
\end{array}\right] \to
\left[\begin{array}{rr|rr}
1 & 0 & \frac{1}{4} & 0 \\
0 & 1 & -\frac{1}{8} & \frac{1}{2} \\
\end{array}\right] \to
\left[\begin{array}{rr}
\frac{1}{4} & 0 \\
-\frac{1}{8} & \frac{1}{2} \\
\end{array}\right] = A^{-1}
$$

$$ |A^{-1} - \lambda I | =
\begin{vmatrix}
\frac{1}{4} - \lambda & 0 \\
-\frac{1}{8} & \frac{1}{2} - \lambda \\
\end{vmatrix} \\
= \left(\frac{1}{4} - \lambda\right)\left(\frac{1}{2} - \lambda\right) - (0)\left(-\frac{1}{8}\right) \\
= \lambda^2 -\frac{3}{4}\lambda + \frac{1}{8}
$$

$$ \lambda = \frac{-\left(-\dfrac{3}{4}\right) \pm \sqrt{\left(-\dfrac{3}{4}\right)^2 - 4(1)\left(\dfrac{1}{8}\right)}}{2(1)} $$

$$ \lambda = \frac{\dfrac{3}{4} \pm \sqrt{\dfrac{1}{16}}}{2} $$

$$ \lambda = \frac{\dfrac{3}{4} \pm \dfrac{1}{4}}{2} $$

$$ \lambda = \frac{3}{8} \pm \frac{1}{8} $$

$$ \lambda_1 = \frac{3}{8} + \frac{1}{8} = \frac{4}{8} = \frac{1}{2} $$

$$ \lambda_2 = \frac{3}{8} - \frac{1}{8} = \frac{2}{8} = \frac{1}{4} $$

You could have skipped this by looking at the fact that $A^{-1}$ is lower
triangular (the $\lambda$'s are the pivots of $A^{-1}$).

$$ (A^{-1} - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{rr}
-\frac{1}{4} & 0 \\
-\frac{1}{8} & 0 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}0\\1\end{bmatrix}
$$

$$ (A^{-1} - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{rr}
0 & 0 \\
-\frac{1}{8} & \frac{1}{4} \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}2\\1\end{bmatrix}
$$

Thus $X$ is:

$$ X =
\left[\begin{array}{cc}
0 & 2 \\
1 & 1 \\
\end{array}\right]
$$

Notice that this is the same matrix $X$ that diagonalizes $A$. Thus all forms of
$X$ where it's columns are scaled by any nonzero multiple accurately describes
all matrices that diagonalize $A^{-1}$.

7. Write down the most general matrix that has eigenvectors
   $\begin{bmatrix}{}1\\1\end{bmatrix}$ and
   $\begin{bmatrix}{}1\\-1\end{bmatrix}$.

_Solution:_

$$ A = X\Lambda X^{-1} $$

$$ X =
\left[\begin{array}{rr}
1 & 1 \\
1 & -1 \\
\end{array}\right]
$$

$$
\left[\begin{array}{cc}
X & I \\
\end{array}\right] =
\left[\begin{array}{rr|rr}
1 & 1 & 1 & 0 \\
1 & -1 & 0 & 1 \\
\end{array}\right] \to
\left[\begin{array}{rr|rr}
1 & 1 & 1 & 0 \\
0 & -2 & -1 & 1 \\
\end{array}\right] \to
$$

$$
\left[\begin{array}{rr|rr}
1 & 1 & 1 & 0 \\
0 & 1 & \frac{1}{2} & -\frac{1}{2} \\
\end{array}\right] \to
\left[\begin{array}{rr|rr}
1 & 0 & \frac{1}{2} & \frac{1}{2} \\
0 & 1 & \frac{1}{2} & -\frac{1}{2} \\
\end{array}\right] \to
\left[\begin{array}{rr}
\frac{1}{2} & \frac{1}{2} \\
\frac{1}{2} & -\frac{1}{2} \\
\end{array}\right] = X^{-1}
$$

$$ X\Lambda X^{-1} =
\left[\begin{array}{rr}
1 & 1 \\
1 & -1 \\
\end{array}\right]
\left[\begin{array}{cc}
\lambda_1 & 0 \\
0 & \lambda_2 \\
\end{array}\right]
\left[\begin{array}{rr}
\frac{1}{2} & \frac{1}{2} \\
\frac{1}{2} & -\frac{1}{2} \\
\end{array}\right] =
$$

$$
\left[\begin{array}{rr}
\lambda_1 & \lambda_2 \\
\lambda_1 & -\lambda_2 \\
\end{array}\right]
\left[\begin{array}{rr}
\frac{1}{2} & \frac{1}{2} \\
\frac{1}{2} & -\frac{1}{2} \\
\end{array}\right] =
\frac{1}{2}
\left[\begin{array}{rr}
\lambda_1 + \lambda_2 & \lambda_1 - \lambda_2 \\
\lambda_1 - \lambda_2 & \lambda_1 + \lambda_2 \\
\end{array}\right] = A
$$

**Questions 8-10 are about Fibonacci and Gibonacci numbers.**

8. Diagonalize the Fibonacci matrix by completing $X^{-1}$:

$$
\left[\begin{array}{cc}
1 & 1 \\
1 & 0 \\
\end{array}\right] =
\left[\begin{array}{cc}
\lambda_1 & \lambda_2 \\
1 & 1 \\
\end{array}\right]
\left[\begin{array}{cc}
\lambda_1 & 0 \\
0 & \lambda_2 \\
\end{array}\right]
\left[\begin{array}{cc}
\text{\ } & \text{\ } \\
\text{\ } & \text{\ } \\
\end{array}\right]
$$

Do the multiplication $X\Lambda^kX^{-1}\begin{bmatrix}{}1\\0\end{bmatrix}$ to
find its second component. This is the $k$th Fibonacci number
$F_k = (\lambda_1^k - \lambda_2^k)/(\lambda_1 - \lambda_2)$.

_Solution:_

_Diagonalize the Fibonacci matrix by completing $X^{-1}$:_

Gauss Jordan gets mess here, use the default formula for $A^{-1}$ and apply it
to $X^{-1}$:

$$ A^{-1} =
\frac{1}{ad - bc}
\left[\begin{array}{cc}
d & -b \\
-c & a \\
\end{array}\right]
$$

So:

$$ X^{-1} =
\frac{1}{\lambda_1 - \lambda_2}
\left[\begin{array}{cc}
1 & -\lambda_2 \\
-1 & \lambda_1 \\
\end{array}\right]
$$

_Do the multiplication $X\Lambda^kX^{-1}\begin{bmatrix}{}1\\0\end{bmatrix}$ to
find its second component:_

$$ X\Lambda^kX^{-1}\begin{bmatrix}{}1\\0\end{bmatrix} =
\frac{1}{\lambda_1 - \lambda_2}
\left[\begin{array}{cc}
\lambda_1 & \lambda_2 \\
1 & 1 \\
\end{array}\right]
\left[\begin{array}{cc}
\lambda_1^k & 0 \\
0 & \lambda_2^k \\
\end{array}\right]
\left[\begin{array}{cc}
1 & -\lambda_2 \\
-1 & \lambda_1 \\
\end{array}\right]
\begin{bmatrix}{}1\\0\end{bmatrix}
$$

Going right to left is easier here since we always end up with a vector.

$$ =
\frac{1}{\lambda_1 - \lambda_2}
\left[\begin{array}{cc}
\lambda_1 & \lambda_2 \\
1 & 1 \\
\end{array}\right]
\left[\begin{array}{cc}
\lambda_1^k & 0 \\
0 & \lambda_2^k \\
\end{array}\right]
\begin{bmatrix}{}1\\-1\end{bmatrix}
$$

$$ =
\frac{1}{\lambda_1 - \lambda_2}
\left[\begin{array}{cc}
\lambda_1 & \lambda_2 \\
1 & 1 \\
\end{array}\right]
\begin{bmatrix}{}\lambda_1^k\\-\lambda_2^k\end{bmatrix}
$$

$$ =
\frac{1}{\lambda_1 - \lambda_2}
\begin{bmatrix}{}\lambda_1^{k + 1} - \lambda_2^{k + 1}\\\lambda_1^k - \lambda_2^k\end{bmatrix}
$$

Thus the second component is
$\dfrac{\lambda_1^k - \lambda_2^k}{\lambda_1 - \lambda_2}$, which is what the
problem statement had given.

9. Suppose $G_{k + 2}$ is the _average_ of the two previous numbers $G_{k + 1}$
   and $G_k$:

$$
G_{k + 2} = \frac{1}{2}G_{k + 1} + \frac{1}{2}G_k \\
G_{k + 1} = G_{k + 1}
$$

is

$$
\begin{bmatrix}{}G_{k + 2}\\G_{k + 1}\end{bmatrix} =
[A]
\begin{bmatrix}{}G_{k + 1}\\G_k\end{bmatrix}
$$

a. Find the eigenvalues and eigenvectors of $A$.

_Solution:_

Since:

$$
G_{k + 2} = \frac{1}{2}G_{k + 1} + \frac{1}{2}G_k \\
G_{k + 1} = G_{k + 1}
$$

We know then that $A$ is:

$$ A =
\left[\begin{array}{cc}
.5 & .5 \\
1 & 0 \\
\end{array}\right]
$$

So now to find the eigenvectors/eigenvalues as per usual:

$$ |A - \lambda I| =
\begin{vmatrix}
.5 - \lambda & .5 \\
1 & 0 - \lambda \\
\end{vmatrix} \\
= (.5 - \lambda)(-\lambda) - (.5)(1) \\
= \lambda^2 - .5\lambda - .5 \\
= \lambda^2 - \frac{1}{2}\lambda - \frac{1}{2} \\
= 2\lambda^2 - \lambda - 1
$$

$$ \lambda = \frac{-(-1) \pm \sqrt{(-1)^2 - 4(2)(-1)}}{2(2)} $$

$$ \lambda = \frac{1 \pm 3}{4} $$

$$ \lambda_1 = \frac{1}{4} + \frac{3}{4} = 1 $$

$$ \lambda_2 = \frac{1}{4} - \frac{3}{4} = -\frac{1}{2}  $$

Now find the eigenvectors:

$$ (A - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{rr}
-.5 & .5 \\
1 & -1 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}1\\1\end{bmatrix}
$$

$$ (A - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{cc}
1 & .5 \\
1 & .5 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}-1\\2\end{bmatrix}
$$

b. Find the limit as $n \to \infty$ of the matrices $A^n = X\Lambda^nX^{}-1$.

_Solution:_

$$ \Lambda^n =
\left[\begin{array}{cc}
1^n & 0 \\
0 & \left(-\frac{1}{2}\right)^n \\
\end{array}\right]
$$

Thus as $n \to \infty$:

$$ \Lambda^{\infty} =
\left[\begin{array}{cc}
1 & 0 \\
0 & 0 \\
\end{array}\right]
$$

It follows then that as $n \to \infty$, that $A^{\infty}$ becomes:

First find $X^{-1}$:

$$ X =
\left[\begin{array}{rr}
1 & -1 \\
1 & 2 \\
\end{array}\right]
$$

$$
\left[\begin{array}{cc}
X & I \\
\end{array}\right] =
\left[\begin{array}{rr|rr}
1 & -1 & 1 & 0 \\
1 & 2 & 0 & 1 \\
\end{array}\right] \to
\left[\begin{array}{rr|rr}
1 & -1 & 1 & 0 \\
0 & 3 & -1 & 1 \\
\end{array}\right] \to
$$

$$
\left[\begin{array}{rr|rr}
1 & -1 & 1 & 0 \\
0 & 1 & -\frac{1}{3} & \frac{1}{3} \\
\end{array}\right] \to
\left[\begin{array}{rr|rr}
1 & 0 & \frac{2}{3} & \frac{1}{3} \\
0 & 1 & -\frac{1}{3} & \frac{1}{3} \\
\end{array}\right] \to
\left[\begin{array}{rr}
\frac{2}{3} & \frac{1}{3} \\
-\frac{1}{3} & \frac{1}{3} \\
\end{array}\right] = X^{-1}
$$

$$ A^{\infty} = X\Lambda^{\infty}X^{-1} =
\left[\begin{array}{rr}
1 & -1 \\
1 & 2 \\
\end{array}\right]
\left[\begin{array}{rr}
1 & 0 \\
0 & 0 \\
\end{array}\right]
\left[\begin{array}{rr}
\frac{2}{3} & \frac{1}{3} \\
-\frac{1}{3} & \frac{1}{3} \\
\end{array}\right] =
$$

$$
\left[\begin{array}{rr}
1 & 0 \\
1 & 0 \\
\end{array}\right]
\left[\begin{array}{rr}
\frac{2}{3} & \frac{1}{3} \\
-\frac{1}{3} & \frac{1}{3} \\
\end{array}\right] =
\left[\begin{array}{rr}
\frac{2}{3} & \frac{1}{3} \\
\frac{2}{3} & \frac{1}{3} \\
\end{array}\right] =
\frac{1}{3}
\left[\begin{array}{cc}
2 & 1 \\
2 & 1 \\
\end{array}\right]
$$

c. If $G_0 = 0$ and $G_1 = 1$ show that the Gibonacci numbers approach
$\dfrac{2}{3}$.

_Solution:_

We can apply $A^{\infty}$ to $\begin{bmatrix}{}1\\0\end{bmatrix}$:

$$ A^{\infty}\begin{bmatrix}{}1\\0\end{bmatrix} =
\frac{1}{3}
\left[\begin{array}{cc}
2 & 1 \\
2 & 1 \\
\end{array}\right]
\begin{bmatrix}{}1\\0\end{bmatrix} =
\begin{bmatrix}{}\frac{2}{3}\\\frac{2}{3}\end{bmatrix}
$$

10. Prove that every third Fibonacci number in $0, 1, 1, 2, 3, \dots$ is even.

_Solution:_

**Proof (by induction):**

Suppose $n$ is any non-negative integer and $n$ is a multiple of $3$.

Let $F_n$ denote a value derived from the Fibonacci sequence.

Suppose $P(n)$ is the statement:

$F_n$ is even.

_Basis Step:_

Prove $P(0)$:

$F_0 = 0$, and $0 = 2(0)$. Since $0$ is an integer, and since $0$ is a multiple
of $2$, it follows that $F_0$ is even, and thus $P(0)$ is true.

_Inductive Step:_

Let $k$ be any non-negative integer that is a multiple of $3$.

Suppose $P(k)$, that is:

$F_k$ is even.

Prove $P(k + 3)$, that is:

$F_{k + 3}$ is even.

By the definition for the Fibonacci sequence, we know that:

$$ F_{k + 3} = F_{k + 2} + F_{k + 1} $$

We can expand the first term recursively by the definition of the Fibonacci
sequence:

$$ = (F_{k + 1} + F_k) + F_{k + 1} $$

$$ = 2F_{k + 1} + F_k $$

Now, by the supposition, $F_k$ is even, so let $F_k = 2p$ for some integer $p$.
Then, by substitution:

$$ = 2F_{k + 1} + 2p $$

Then, by algebra:

$$ = 2(F_{k + 1} + p) $$

Now, $F_{k + 1} + p$ is an integer, by the sum of integers, and thus by the
definition of even $F_{k + 3}$ is even and $P(k + 3)$ is true.

Q.E.D.

**Questions 11-14 are about diagonalizablility.**

11. True or false: If the eigenvalues of $A$ are $2, 2, 5$ then the matrix is
    certainly

a. invertible

True, since no $\lambda = 0$.

b. diagonalizable

Not necessarily, since there are two equal eigenvalues, it is possible that the
eigenvector matrix $X$ is not invertible, and thus $A$ is not diagonalizable.

c. not diagonalize

Not necessarily, having two equal eigenvalues does not guarantee that $X^{-1}$
does not exist.

12. True or false: If the only eigenvectors of $A$ are multiples of $(1, 4)$
    then $A$ has

a. no inverse

False, we can only know if $A$ has no inverse if we know if any $\lambda = 0$.

b. a repeated eigenvalue

True, at least one eigenvector is missing (since we know that $A$ is
$2 \times 2$ by the problem statement), which can only happen with repeated
eigenvalues.

c. no diagonalization $X\Lambda X^{-1}$

True, there is only one line of eigenvectors. $X^{-1}$ cannot exist since $X$ is
singular.

13. Complete these matrices so that $\det A = 25$. Then check that $\lambda = 5$
    is repeated - the trace is $10$ so the determinant of $A - \lambda I$ is
    $(\lambda - 5)^2$. Find an eigenvector with $Ax = 5x$. These matrices will
    not be diagonalizable because there is no second line of eigenvectors.

$$ A =
\left[\begin{array}{cc}
8 & \text{\ } \\
\text{\ } & 2 \\
\end{array}\right]
$$

and

$$ A =
\left[\begin{array}{cc}
9 & 4 \\
\text{\ } & 1 \\
\end{array}\right]
$$

and

$$ A =
\left[\begin{array}{cc}
10 & 5 \\
-5 & \text{\ } \\
\end{array}\right]
$$

_Solution:_

First $A$:

$$ A =
\left[\begin{array}{cc}
8 & \text{\ } \\
\text{\ } & 2 \\
\end{array}\right]
$$

Denote this as:

$$ A =
\left[\begin{array}{cc}
8 & b \\
c & 2 \\
\end{array}\right]
$$

$$ |A| = (8)(2) - (b)(c) = 25 $$

$$ = 16 - bc = 25 $$

$$ = -bc = 9 $$

$$ = bc = -9 $$

So, let $c = 3, b = -3$:

$$ A =
\left[\begin{array}{cc}
8 & -3 \\
3 & 2 \\
\end{array}\right]
$$

Now to check that $\lambda = 5$ is repeated:

$$ |A - \lambda I| =
\begin{vmatrix}
8 - \lambda & -3 \\
3 & 2 - \lambda \\
\end{vmatrix} \\
= (8 - \lambda)(2 - \lambda) - (-3)(3) \\
= \lambda^2 - 10\lambda + 16 + 9 \\
= \lambda^2 - 10\lambda + 25 \\
= (\lambda - 5)(\lambda - 5) \\
\to \lambda_1 = 5, \lambda_2 = 5
$$

So yes, all $\lambda$'s equal $5$.

Now to find an eigenvector with $Ax = 5x$.

$$ (A - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{cc}
3 & -3 \\
3 & -3 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}1\\1\end{bmatrix}
$$

Second $A$:

$$ A =
\left[\begin{array}{cc}
9 & 4 \\
\text{\ } & 1 \\
\end{array}\right]
$$

Denote this as:

$$ A =
\left[\begin{array}{cc}
9 & 4 \\
c & 1 \\
\end{array}\right]
$$

$$ |A| = (9)(1) - (4)(c) = 25 $$

$$ = 9 - 4c = 25 $$

$$ = -4c = 16 $$

$$ = c = -4 $$

Thus:

$$ A =
\left[\begin{array}{rr}
9 & 4 \\
-4 & 1 \\
\end{array}\right]
$$

Check to see $\lambda = 5$:

$$ |A - \lambda I | =
\begin{vmatrix}
9 - \lambda & 4 \\
-4 & 1 - \lambda \\
\end{vmatrix} \\
= (9 - \lambda)(1 - \lambda) - (4)(-4) \\
= \lambda^2 - 10\lambda + 9 + 16 \\
= \lambda^2 - 10\lambda + 25 \\
= (\lambda - 5)(\lambda - 5) \\
\to \lambda_1 = 5, \lambda_2 = 5
$$

Now find an eigenvector with $Ax = 5x$:

$$ (A - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{rr}
4 & 4 \\
-4 & -4 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}-1\\1\end{bmatrix}
$$

Third $A$:

$$ A =
\left[\begin{array}{cc}
10 & 5 \\
-5 & \text{\ } \\
\end{array}\right]
$$

Denote this:

$$ A =
\left[\begin{array}{cc}
10 & 5 \\
-5 & d \\
\end{array}\right]
$$

$$ |A| = (10)(d) - (5)(-5) = 25 $$

$$ = 10d + 25 = 25 $$

$$ = 10d = 0 $$

$$ = d = 0 $$

Thus:

$$ A =
\left[\begin{array}{cc}
10 & 5 \\
-5 & 0 \\
\end{array}\right]
$$

Now to check that $\lambda = 5$:

$$ |A - \lambda I| =
\begin{vmatrix}
10 - \lambda & 5 \\
-5 & 0 - \lambda \\
\end{vmatrix} \\
= (10 - \lambda)(-\lambda) - (5)(-5) \\
= \lambda^2 - 10\lambda + 25 \\
= (\lambda - 5)(\lambda - 5) \\
\to \lambda_1 = 5, \lambda_2 = 5
$$

Find an eigenvector with $Ax = 5x$:

$$ (A - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{cc}
5 & 5 \\
-5 & -5 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}-1\\1\end{bmatrix}
$$

14. The matrix $A = \left[\begin{array}{cc}3 & 1 \\0 & 3 \\\end{array}\right]$
    is not diagonalizable because the rank of $A - 3I$ is ____. Change one entry
    to make $A$ diagonalizable. Which entries could you change?

_Solution:_

_The matrix $A = \left[\begin{array}{cc}3 & 1 \\0 & 3 \\\end{array}\right]$ is
not diagonalizable because the rank of $A - 3I$ is (?):_

$1$

_Change one entry to make $A$ diagonalizable:_

$$ A =
\left[\begin{array}{cc} 3 & 1 \\
0 & 2 \\
\end{array}\right]
$$

_Which entries could you change?:_

You can change any entries except for $a_{12}$, (you could change $a_{12} =  0$,
which gives an identity, but that's it)to make $A$ diagonalizable.

**Questions 15-19 are about powers of matrices.**

15. $A^k = X\Lambda^kX^{-1}$ approaches the zero matrix as $k \to \infty$ if and
    only if every $\lambda$ has absolute value less than ____. Which of these
    matrices has $A^k \to 0$?

$$ A_1 =
\left[\begin{array}{cc}
.6 & .9 \\
.4 & .1 \\
\end{array}\right]
$$

and

$$ A_2 =
\left[\begin{array}{cc}
.6 & .9 \\
.1 & .6 \\
\end{array}\right]
$$

_Solution:_

_$A^k = X\Lambda^kX^{-1}$ approaches the zero matrix as $k \to \infty$ if and
only if every $\lambda$ has absolute value less than (?):_

$1$

_Which of these matrices has $A^k \to 0$?:_

Evaluating $A_1$:

$$ |A_1 - \lambda I| =
\begin{vmatrix}
.6 - \lambda & .9 \\
.4 & .1 - \lambda \\
\end{vmatrix} \\
= (.6 - \lambda)(.1 - \lambda) - (.9)(.4) \\
= \lambda^2 - .7\lambda + .06 - .36 \\
= \lambda^2 - .7\lambda - .3 \\
$$

$$ \lambda = \frac{-(-.7) \pm \sqrt{(-.7)^2 - 4(1)(-.3)}}{2(1)} $$

$$ \lambda = \frac{.7 \pm 1.3}{2} $$

$$ \lambda_1 = \frac{.7 + 1.3}{2} = 1 $$

$$ \lambda_2 = \frac{.7 - 1.3}{2} = -0.3 $$

Since $\lambda_1 = 1$, this matrix $A_1$ does _not_ have $A^k \to 0$.

Now evaluating $A_2$:

$$ |A_2 - \lambda I| =
\begin{vmatrix}
.6 - \lambda & .9 \\
.1 & .6 - \lambda \\
\end{vmatrix} \\
= (.6 - \lambda)(.6 - \lambda) - (.9)(.1) \\
= \lambda^2 - 1.2\lambda + .36 - .09 \\
= \lambda^2 - 1.2\lambda + .27 \\
$$

$$ \lambda = \frac{-(-1.2) \pm \sqrt{(-1.2)^2 - 4(1)(.27)}}{2(1)} $$

$$ \lambda = .6 \pm .3 $$

$$ \lambda_1 = .6 + .3 = .9 $$

$$ \lambda_2 = .6 -.3 = .3 $$

Since $|\lambda_1| < 1, |\lambda_2| < 1$, it follows that $A_2$ has $A^k \to 0$.

16. (Recommended) Find $\Lambda$ and $X$ to diagonalize $A_1$ in Problem 15.
    What is the limit of $\Lambda^k$ as $k \to \infty$? What is the limit of
    $X\Lambda^kX^{-1}$? In the columns of this limiting matrix you see the ____.

_Solution:_

_Find $\Lambda$ and $X$ to diagonalize $A_1$ in Problem 15:_

From problem 15, we found:

$$ \lambda_1 = \frac{.7 + 1.3}{2} = 1 $$

$$ \lambda_2 = \frac{.7 - 1.3}{2} = -0.3 $$

Now to find $x_1, x_2$:

$$ (A_1 - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{cc}
-.4 & .9 \\
.4 & -.9 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}9\\4\end{bmatrix}
$$

$$ (A_1 - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{cc}
.9  & .9 \\
.4 & .4 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}-1\\1\end{bmatrix}
$$

So then $X$ is:

$$ X =
\left[\begin{array}{rr}
9 & -1 \\
4 & 1 \\
\end{array}\right]
$$

And $\Lambda$ is:

$$ \Lambda =
\left[\begin{array}{rr}
1 & 0 \\
0 & -.3 \\
\end{array}\right]
$$

_What is the limit of $\Lambda^k$ as $k \to \infty$?:_

$$ \Lambda^{\infty} =
\left[\begin{array}{rr}
1 & 0 \\
0 & 0 \\
\end{array}\right]
$$

_What is the limit of $X\Lambda^kX^{-1}$?:_

Find $X^{-1}$:

$$
\left[\begin{array}{cc}
X & I \\
\end{array}\right] =
\left[\begin{array}{rr|rr}
9 & -1 & 1 & 0 \\
4 & 1 & 0 & 1 \\
\end{array}\right] \to
\left[\begin{array}{rr|rr}
1 & -\frac{1}{9} & \frac{1}{9} & 0 \\
4 & 1 & 0 & 1 \\
\end{array}\right] \to
$$

$$
\left[\begin{array}{rr|rr}
1 & -\frac{1}{9} & \frac{1}{9} & 0 \\
1 & \frac{1}{4} & 0 & \frac{1}{4} \\
\end{array}\right] \to
\left[\begin{array}{rr|rr}
1 & -\frac{1}{9} & \frac{1}{9} & 0 \\
0 & \frac{13}{36} & -\frac{1}{9} & \frac{1}{4} \\
\end{array}\right] \to
\left[\begin{array}{rr|rr}
1 & -\frac{1}{9} & \frac{1}{9} & 0 \\
0 & 1 & -\frac{4}{13} & \frac{9}{13} \\
\end{array}\right] \to
$$

$$
\left[\begin{array}{rr|rr}
1 & 0 & \frac{1}{13} & \frac{1}{13} \\
0 & 1 & -\frac{4}{13} & \frac{9}{13} \\
\end{array}\right] \to
\left[\begin{array}{rr}
\frac{1}{13} & \frac{1}{13} \\
-\frac{4}{13} & \frac{9}{13} \\
\end{array}\right] =
\frac{1}{13}
\left[\begin{array}{rr}
1 & 1 \\
-4 & 9 \\
\end{array}\right] = X^{-1}
$$

Now find $X\Lambda^{\infty}X^{-1}$:

$$ X\Lambda^{\infty}X^{-1} =
\frac{1}{13}
\left[\begin{array}{rr}
9 & -1 \\
4 & 1 \\
\end{array}\right]
\left[\begin{array}{rr}
1 & 0 \\
0 & 0 \\
\end{array}\right]
\left[\begin{array}{rr}
1 & 1 \\
-4 & 9 \\
\end{array}\right]
$$

$$ =
\frac{1}{13}
\left[\begin{array}{rr}
9 & 0 \\
4 & 0 \\
\end{array}\right]
\left[\begin{array}{rr}
1 & 1 \\
-4 & 9 \\
\end{array}\right] \\
= \frac{1}{13}
\left[\begin{array}{rr}
9 & 9 \\
4 & 4 \\
\end{array}\right]
$$

_In the columns of this limiting matrix you see the (?):_

steady state, it does not approach $0$ since $|\lambda_1| \cancel{<} 1$.

17. Find $\Lambda$ and $X$ to diagonalize $A_2$ in Problem 15. What is
    $(A_2)^{10}u_0$ for these $u_0$?

$$ u_0 = \begin{bmatrix}{}3\\1\end{bmatrix} $$

and

$$ u_0 = \begin{bmatrix}{}3\\-1\end{bmatrix} $$

and

$$ u_0 = \begin{bmatrix}{}6\\0\end{bmatrix} $$

_Solution:_

_Find $\Lambda$ and $X$ to diagonalize $A_2$ in Problem 15:_

From problem 15, we have:

$$ \lambda_1 = .9 $$

$$ \lambda_2 = .3 $$

Here we can find $x_1, x_2$:

$$ A_2 =
\left[\begin{array}{cc}
.6 & .9 \\
.1 & .6 \\
\end{array}\right]
$$

$$ (A_2 - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{rr}
-.3 & .9 \\
.1 & -.3 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}3\\1\end{bmatrix}
$$

$$ (A_2 - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{cc}
.3 & .9 \\
.1 & .3 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}-3\\1\end{bmatrix}
$$

Thus $X$ is:

$$ X =
\left[\begin{array}{rr}
3 & -3 \\
1 & 1 \\
\end{array}\right]
$$

And $\Lambda$ is:

$$ \Lambda =
\left[\begin{array}{cc}
.9 & 0 \\
0 & .3 \\
\end{array}\right]
$$

_What is $(A_2)^{10}u_0$ for these $u_0$?:_

Notice that each $u_0$ is a combination of the eigenvectors. Recall that since
$Ax = \lambda x$, we can also say that $A^{10}x = \lambda^{10}x$, so:

$$ (A_2)^{10}u_0 = \lambda^{10}u_0 =
.9^{10}\begin{bmatrix}{}3\\1\end{bmatrix} =
\begin{bmatrix}{}3(.9^{10})\\.9^{10}\end{bmatrix}
$$

Similarly for the second $u_0$:

$$ (A_2)^{10}u_0 = \lambda^{10}u_0 =
.3^{10}\begin{bmatrix}{}3\\-1\end{bmatrix} =
\begin{bmatrix}{}3(.3^{10})\\-.3^{10}\end{bmatrix}
$$

Now, for the third $u_0$, notice that it is a sum of the first to $u_0$'s, thus:

$$ (A_2)^{10}u_0 = \lambda^{10}u_0 =
\begin{bmatrix}{}3(.9^{10})\\.9^{10}\end{bmatrix} +
\begin{bmatrix}{}3(.3^{10})\\-.3^{10}\end{bmatrix} =
\begin{bmatrix}{}3(.9^{10}) + 3(.3^{10})\\.9^{10} - .3^{10}\end{bmatrix}
$$

18. Diagonalize $A$ and compute $X\Lambda^kX^{-1}$ to prove this formula for
    $A^k$:

$$ A =
\left[\begin{array}{rr}
2 & -1 \\
-1 & 2 \\
\end{array}\right]
$$

has

$$ A^k =
\frac{1}{2}
\left[\begin{array}{cc}
1 + 3^k & 1 - 3^k \\
1 - 3^k & 1 + 3^k \\
\end{array}\right]
$$

_Solution:_

_Diagonalize $A$:_

$$ |A - \lambda I| =
\begin{vmatrix}
2 - \lambda & -1 \\
-1 & 2 - \lambda \\
\end{vmatrix} \\
= (2 - \lambda)(2 - \lambda) - (-1)(-1) \\
= \lambda^2 - 4\lambda + 4 - 1 \\
= \lambda^2 - 4\lambda + 3 \\
= (\lambda - 3)(\lambda - 1) \\
\to \lambda_1 = 1, \lambda_2 = 3
$$

$$ (A - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{rr}
1 & -1 \\
-1 & 1 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}1\\1\end{bmatrix}
$$

$$ (A - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{rr}
-1 & -1 \\
-1 & -1 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}-1\\1\end{bmatrix}
$$

$$ X =
\left[\begin{array}{rr}
1 & -1 \\
1 & 1 \\
\end{array}\right]
$$

$$
\left[\begin{array}{cc}
X & I \\
\end{array}\right] =
\left[\begin{array}{rr|rr}
1 & -1 & 1 & 0 \\
1 & 1 & 0 & 1 \\
\end{array}\right] \to
\left[\begin{array}{rr|rr}
1 & -1 & 1 & 0 \\
0 & 2 & -1 & 1 \\
\end{array}\right] \to
$$

$$
\left[\begin{array}{rr|rr}
1 & -1 & 1 & 0 \\
0 & 1 & -\frac{1}{2} & \frac{1}{2} \\
\end{array}\right] \to
\left[\begin{array}{rr|rr}
1 & 0 & \frac{1}{2} & \frac{1}{2} \\
0 & 1 & -\frac{1}{2} & \frac{1}{2} \\
\end{array}\right] \to
\frac{1}{2}
\left[\begin{array}{rr}
1 & 1 \\
-1 & 1 \\
\end{array}\right] = X^{-1}
$$

$$ \Lambda =
\left[\begin{array}{cc}
1 & 0 \\
0 & 3 \\
\end{array}\right]
$$

_Compute $X\Lambda^kX^{-1}$:

$$ X\Lambda^kX^{-1} =
\frac{1}{2}
\left[\begin{array}{rr}
1 & -1 \\
1 & 1 \\
\end{array}\right]
\left[\begin{array}{cc}
1^k & 0 \\
0 & 3^k \\
\end{array}\right]
\left[\begin{array}{rr}
1 & 1 \\
-1 & 1 \\
\end{array}\right]
$$

$$ =
\frac{1}{2}
\left[\begin{array}{rr}
1^k & -3^k \\
1^k & 3^k \\
\end{array}\right]
\left[\begin{array}{rr}
1 & 1 \\
-1 & 1 \\
\end{array}\right]
$$

$$ =
\frac{1}{2}
\left[\begin{array}{rr}
1 + 3^k & 1 - 3^k \\
1 - 3^k & 1 + 3^k \\
\end{array}\right] = A^k
$$

19. Diagonalize $B$ and compute $X\Lambda^kX^{-1}$ to prove this formula for
    $B^k$:

$$ B =
\left[\begin{array}{cc}
5 & 1 \\
0 & 4 \\
\end{array}\right]
$$

has

$$ B^k =
\left[\begin{array}{cc}
5^k & 5^k - 4^k \\
0 & 4^k \\
\end{array}\right]
$$

_Solution:_

$$ |B - \lambda I| =
\begin{vmatrix}
5 - \lambda & 1 \\
0 & 4 - \lambda \\
\end{vmatrix} \\
= (5 - \lambda)(4 - \lambda) - (1)(0) \\
= \lambda^2 - 9\lambda + 20 \\
= (\lambda - 4)(\lambda - 5) \\
\to \lambda_1 = 4, \lambda_2 = 5
$$

$$ (B - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{cc}
1 & 1 \\
0 & 0 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}-1\\1\end{bmatrix}
$$

$$ (B - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{rr}
0 & 1 \\
0 & -1 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}1\\0\end{bmatrix}
$$

$$ X =
\left[\begin{array}{rr}
-1 & 1 \\
1 & 0 \\
\end{array}\right]
$$

$$ \Lambda =
\left[\begin{array}{cc}
4 & 0 \\
0 & 5 \\
\end{array}\right]
$$

$$
\left[\begin{array}{cc}
X & I \\
\end{array}\right] =
\left[\begin{array}{rr|rr}
-1 & 1 & 1 & 0 \\
1 & 0 & 0 & 1 \\
\end{array}\right] \to
\left[\begin{array}{rr|rr}
-1 & 1 & 1 & 0 \\
0 & 1 & 1 & 1 \\
\end{array}\right] \to
$$

$$
\left[\begin{array}{rr|rr}
1 & -1 & -1 & 0 \\
0 & 1 & 1 & 1 \\
\end{array}\right] \to
\left[\begin{array}{rr|rr}
1 & 0 & 0 & 1 \\
0 & 1 & 1 & 1 \\
\end{array}\right] \to
\left[\begin{array}{rr}
0 & 1 \\
1 & 1 \\
\end{array}\right] = X^{-1}
$$

Now compute $X\Lambda^kX^{-1}$:

$$ X\Lambda^kX^{-1} =
\left[\begin{array}{rr}
-1 & 1 \\
1 & 0 \\
\end{array}\right]
\left[\begin{array}{cc}
4^k & 0 \\
0 & 5^k \\
\end{array}\right]
\left[\begin{array}{rr}
0 & 1 \\
1 & 1 \\
\end{array}\right]
$$

$$ =
\left[\begin{array}{rr}
-4^k & 5^k \\
4^k & 0 \\
\end{array}\right]
\left[\begin{array}{rr}
0 & 1 \\
1 & 1 \\
\end{array}\right]
$$

$$ =
\left[\begin{array}{rr}
5^k & 5^k - 4^k \\
0 & 4^k \\
\end{array}\right] = B^k
$$

20. Suppose $A = X\Lambda X^{-1}$. Take determinants to prove
    $\det A = \det \Lambda = \lambda_1\lambda_2\cdots\lambda_n$. This quick
    proof only works when $A$ can be ____.

_Take determinants to prove
$\det A = \det \Lambda = \lambda_1\lambda_2\cdots\lambda_n$:_

$$ |A| = |X\Lambda X^{-1}| =
|X||\Lambda||X^{-1}| = |\Lambda| = \lambda_1\lambda_2\cdots\lambda_n
$$

_This quick proof only works when $A$ can be (?):_

diagonalized

21. Show that trace $XY =$ trace $YX$, by adding the diagonal entries of $XY$
    and $YX$:

$$ X =
\left[\begin{array}{cc}
a & b \\
c & d \\
\end{array}\right]
$$

and

$$ Y =
\left[\begin{array}{cc}
q & r \\
s & t \\
\end{array}\right]
$$

Now choose $Y$ to be $\Lambda X^{-1}$. Then $X\Lambda X^{-1}$ has the same trace
as $\Lambda X^{-1}X = \Lambda$. This proves that _the trace of $A$ equals the
trace of $\Lambda =$ sum of the eigenvalues_.

_Solution:_

_Show that trace $XY =$ trace $YX$, by adding the diagonal entries of $XY$ and
$YX$:_

$$ XY =
\left[\begin{array}{cc}
aq + bs & ar + bt \\
cq + ds & cr + dt \\
\end{array}\right]
$$

Trace $XY$ is: $(aq + bs) + (cr + dt) = aq + bs + cr + dt$.

$$ YX =
\left[\begin{array}{cc}
qa + rc & qb + rd \\
sa + ct & sb + td \\
\end{array}\right]
$$

Trace $YX$ is: $(qa + rc) + (sb + td) = aq + bs + cr + dt =$ trace of $XY$.

_Now choose $Y$ to be $\Lambda X^{-1}$:_

Then $XY = X\Lambda X^{-1}$, and $YX = \Lambda X^{-1}X = \Lambda$, and
$\text{Trace of } X\Lambda X^{-1} = \text{Trace of } \Lambda$.

22. $AB - BA = I$ is impossible since the left side has trace = ____. But find
    an elimination matrix so that $A = E$ and $B = E^{\mathbf{T}}$ give

$$ AB - BA =
\left[\begin{array}{rr}
-1 & 0 \\
0 & 1 \\
\end{array}\right]
$$

which has trace zero.

_Solution:_

_$AB - BA = I$ is impossible since the left side has trace = (?):_

$0 \neq \text{trace of } I = n$

_Find an elimination matrix which gives the given $AB - BA$:_

Omitted, see answer guide.

23. If $A = X\Lambda X^{-1}$, diagonalize the block matrix
    $B = \left[\begin{array}{cc}A & 0 \\0 & 2A \\\end{array}\right]$. Find its
    eigenvalue and eigenvector (block) matrices.

_Solution:_

$$ 2A = 2X\Lambda X^{-1} = X(2\Lambda)X^{-1} $$

$$ B =
\left[\begin{array}{cc}
X\Lambda X^{-1} & \mathbf{0} \\
\mathbf{0} & X(2\Lambda)X^{-1} \\
\end{array}\right] \\
= \left[\begin{array}{cc}
X & \mathbf{0} \\
\mathbf{0} & X \\
\end{array}\right]
\left[\begin{array}{cc}
\Lambda & \mathbf{0} \\
\mathbf{0} & 2\Lambda \\
\end{array}\right]
\left[\begin{array}{cc}
X^{-1} & \mathbf{0} \\
\mathbf{0} & X^{-1} \\
\end{array}\right]
$$

Thus the eigenvector matrix $X_B$ is:

$$ X_B =
\left[\begin{array}{cc}
X & \mathbf{0} \\
\mathbf{0} & \mathbf{0} \\
\end{array}\right]
$$

And the eigenvalue matrix $\Lambda_B$ is:

$$ \Lambda_B =
\left[\begin{array}{cc}
\Lambda & \mathbf{0} \\
\mathbf{0} & 2\Lambda \\
\end{array}\right]
$$

24. Consider all $4$ by $4$ matrices $A$ that are diagonalized by the same fixed
    eigenvector matrix $X$. Show that the $A$'s form a subspace ($cA$ and
    $A_1 + A_2$ have this same $X$). What is this subspace when $X = I$? What is
    its dimension?

_Solution:_

**Proof:**

Suppose $S$ is the set of all $4 \times 4$ matrices that are diagonalized by the
fixed eigenvector matrix $X$.

It is to be demonstrated that $\forall A \in S$, these $A$'s form a subspace. To
demonstrate this, it is sufficient to show that $S$ is closed under scalar
multiplication and addition.

First, let us demonstrate that $S$ is closed under scalar multiplication:

Since $A$ can be diagonalized by $X$, it follows that $A$ can be expressed by:

$$ A = X\Lambda X^{-1} $$

where $\Lambda$ represents the eigenvalue matrix for $A$.

Consider applying a scalar multiple $c$ to $A$:

$$ cA = cX\Lambda X^{-1} $$

By the commutative property of numbers, we can re-arrange this $c$ to:

$$ = X(c\Lambda)X^{-1} $$

This shows that $cA \in S$, since $X$ is still the fixed eigenvector matrix that
diagonalizes $cA$, and thus it can be concluded that $S$ is closed under scalar
multiplication.

Now, let us demonstrate that $S$ is closed under addition.

Let $A_1, A_2 \in S$, then, if we add $A_1 + A_2$, we get:

$$ A_1 + A_2 = X\Lambda_1X^{-1} + X\Lambda_2X^{-1} $$

We can then factor out the $X$'s, as along as we maintain the proper ordering,
thus:

$$ = X(\Lambda_1 + \Lambda_2)X^{-1} $$

This demonstrates that $(A_1 + A_2) \in S$ since $X$ is still the eigenvector
matrix that diagonalizes $A_1 + A_2$. It can be concluded that $S$ is closed
under addition.

Since it has been demonstrated that $S$ is closed under scalar multiplication
and addition, it can be concluded that $S$ is a subspace. This is what was to be
demonstrated.

Q.E.D.

_What is this subspace when $X = I$?:_

When $X = I$, $A$ becomes:

$$ A = X\Lambda X^{-1} = \Lambda $$

And thus this subspace becomes the subspace of all possible $\Lambda$, which is
just a diagonal matrix. SO this subspace spans the space of all diagonal
matrices (that are $4 \times 4$ per the problem statement).

_What is its dimension?:_

The dimension is $4$.

25. Suppose $A^2 = A$. On the left side $A$ multiplies each column of $A$. Which
    of our four subspaces contains eigenvectors with $\lambda = 1$? Which
    subspace contains eigenvectors with $\lambda = 0$? From the dimensions of
    those subspaces, $A$ has full set of independent eigenvectors. So a matrix
    with $A^2 = A$ can be diagonalized.

_Solution:_

Which of our four subspaces contains eigenvectors with $\lambda = 1$?

The column space.

Which subspace contains eigenvectors with $\lambda = 0$?

The nullspace.

26. (Recommended) Suppose $Ax = \lambda x$. If $\lambda = 0$ then $x$ is in the
    nullspace. If $\lambda \neq 0$ then $x$ is in the column space. Those spaces
    have dimensions $(n - r) + r = n$. So why doesn't every square matrix have
    $n$ linearly independent eigenvectors?

_Solution:_

Suppose $x \in C(A)$. This does not guarantee that $x$ is an eigenvector of $A$.

Now suppose $x \in N(A)$, where $x \neq \mathbf{0}$. This does guarantee that
$x$ is an eigenvector.

In fact, it is possible that $x \in C(A)$ and $x \in N(A)$, and that means that
$A$ doesn't have $n$ linearly independent eigenvectors.

27. The eigenvalues of $A$ are $1$ and $9$, and the eigenvalues of $B$ are $-1$
    and $9$:

$$ A =
\left[\begin{array}{cc}
5 & 4 \\
4 & 5 \\
\end{array}\right]
$$

and

$$ B =
\left[\begin{array}{cc}
4 & 5 \\
5 & 4 \\
\end{array}\right]
$$

Find a matrix square root of $A$ from $R = X\sqrt{\Lambda}X^{-1}$. Why is there
no real matrix square root of $B$?

_Solution:_

_Find a matrix square root of $A$ from $R = X\sqrt{\Lambda}X^{-1}$:_

First let's find $x$'s and $X$ from $A$ using the given eigenvalues for $A$:

$$ (A - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{cc}
4 & 4 \\
4 & 4 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}-1\\1\end{bmatrix}
$$

$$ (A - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{cc}
-4 & 4 \\
4 & -4 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}1\\1\end{bmatrix}
$$

$$ X =
\left[\begin{array}{rr}
-1 & 1 \\
1 & 1 \\
\end{array}\right]
$$

$$
\left[\begin{array}{cc}
X & I \\
\end{array}\right] =
\left[\begin{array}{rr|rr}
-1 & 1 & 1 & 0 \\
1 & 1 & 0 & 1 \\
\end{array}\right] \to
\left[\begin{array}{rr|rr}
-1 & 1 & 1 & 0 \\
0 & 2 & 1 & 1 \\
\end{array}\right] \to
$$

$$
\left[\begin{array}{rr|rr}
1 & -1 & -1 & 0 \\
0 & 2 & 1 & 1 \\
\end{array}\right] \to
\left[\begin{array}{rr|rr}
1 & -1 & -1 & 0 \\
0 & 1 & \frac{1}{2} & \frac{1}{2} \\
\end{array}\right] \to
$$

$$
\left[\begin{array}{rr|rr}
1 & 0 & -\frac{1}{2} & \frac{1}{2} \\
0 & 1 & \frac{1}{2} & \frac{1}{2} \\
\end{array}\right] \to
\frac{1}{2}
\left[\begin{array}{rr}
-1 & 1 \\
1 & 1 \\
\end{array}\right] = X^{-1}
$$

$$ \Lambda =
\left[\begin{array}{cc}
1 & 0 \\
0 & 9 \\
\end{array}\right]
$$

$$ R = X\sqrt{\Lambda}X^{-1} =
\frac{1}{2}
\left[\begin{array}{rr}
-1 & 1 \\
1 & 1 \\
\end{array}\right]
\left[\begin{array}{cc}
1 & 0 \\
0 & 3 \\
\end{array}\right]
\left[\begin{array}{rr}
-1 & 1 \\
1 & 1 \\
\end{array}\right]
$$

$$ =
\frac{1}{2}
\left[\begin{array}{rr}
-1 & 3 \\
1 & 3 \\
\end{array}\right]
\left[\begin{array}{rr}
-1 & 1 \\
1 & 1 \\
\end{array}\right]
$$

$$ =
\frac{1}{2}
\left[\begin{array}{rr}
4 & 2 \\
2 & 4 \\
\end{array}\right]
$$

$$ =
\left[\begin{array}{rr}
2 & 1 \\
1 & 2 \\
\end{array}\right]
$$

_Why is there no real matrix square root of $B$?:_

Because if we try to find $\sqrt{\Lambda}$ for $B$ we get:

$$ \sqrt{\Lambda} =
\left[\begin{array}{cc}
i & 0 \\
0 & 3 \\
\end{array}\right]
$$

28. If $A$ and $B$ have the same $\lambda$'s with the same independent
    eigenvectors, their factorizations into ____ are the same. So $A = B$.

_Solution:_

$$ X\Lambda X^{-1} $$

29. Suppose the same $X$ diagonalizes both $A$ and $B$. They have the _same
    eigenvectors_ in $A = X\Lambda_1X^{-1}$ and $B = X\Lambda_2X^{-1}$. Prove
    that $AB = BA$.

_Solution:_

**Proof:**

Suppose $A$ and $B$ are any matrices where an eigenvector matrix $X$
diagonalizes both $A$ and $B$.

It follows that both $A$ and $B$ have the same eigenvectors, and thus they can
be expressed as:

$$ A = X\Lambda_1X^{-1}, B = X\Lambda_2X^{-1} $$

It is to be demonstrated that $AB = BA$.

By substitution:

$$ AB = (X\Lambda_1X^{-1})(X\Lambda_2X^{-1}) $$

By the law of associativity:

$$ AB = X\Lambda_1(X^{-1}X)\Lambda_2X^{-1} $$

By the identity law for inverses:

$$ AB = X\Lambda_1(I)\Lambda_2X^{-1} $$

$$ AB = X\Lambda_1\Lambda_2X^{-1} $$

Similarly, by substitution for $BA$:

$$ BA = (X\Lambda_2X^{-1})(X\Lambda_1X^{-1}) $$

$$ BA = X\Lambda_2(X^{-1}X)\Lambda_1X^{-1} $$

$$ BA = X\Lambda_2(I)\Lambda_1X^{-1} $$

$$ BA = X\Lambda_2\Lambda_1X^{-1} $$

Since diagonal matrices commute, $\Lambda_1\Lambda_2 = \Lambda_2\Lambda_1$, and
it can thus be concluded that $AB = BA$.

This is what was to be demonstrated.

Q.E.D.

30.

a. If $A = \left[\begin{array}{cc}a & b \\0 & d \\\end{array}\right]$ then the
determinant of $A - \lambda I$ is $(\lambda - a)(\lambda - d)$. Check the
"Cayley-Hamilton Theorem" that $(A - aI)(A - dI) =$ _zero matrix_.

_Solution:_

$$ A - aI =
\left[\begin{array}{cc}
a & b \\
0 & d \\
\end{array}\right] -
\left[\begin{array}{cc}
a & 0 \\
0 & a \\
\end{array}\right] =
\left[\begin{array}{cc}
0 & b \\
0 & d - a \\
\end{array}\right]
$$

$$ A - dI =
\left[\begin{array}{cc}
a & b \\
0 & d \\
\end{array}\right] -
\left[\begin{array}{cc}
d & 0 \\
0 & d \\
\end{array}\right] =
\left[\begin{array}{cc}
a - d & b \\
0 & 0 \\
\end{array}\right]
$$

$$ (A - aI)(A - dI) =
\left[\begin{array}{cc}
0 & b \\
0 & d - a \\
\end{array}\right]
\left[\begin{array}{cc}
a - d & b \\
0 & 0 \\
\end{array}\right] =
\left[\begin{array}{cc}
0 & 0 \\
0 & 0 \\
\end{array}\right]
$$

b. Test the Cayley-Hamilton Theorem on Fibonacci's
$A = \left[\begin{array}{cc}1 & 1 \\1 & 0 \\\end{array}\right]$. The theorem
predicts that $A^2 - A - I = 0$, since the polynomial $\det(A - \lambda I)$ is
$\lambda^2 - \lambda - 1$.

_Solution:_

$$ A^2 =
\left[\begin{array}{cc}
1 & 1 \\
1 & 0 \\
\end{array}\right]
\left[\begin{array}{cc}
1 & 1 \\
1 & 0 \\
\end{array}\right] =
\left[\begin{array}{cc}
2 & 1 \\
1 & 1 \\
\end{array}\right]
$$

$$ A^2 - A - I =
\left[\begin{array}{cc}
2 & 1 \\
1 & 1 \\
\end{array}\right] -
\left[\begin{array}{cc}
1 & 1 \\
1 & 0 \\
\end{array}\right] -
\left[\begin{array}{cc}
1 & 0 \\
0 & 1 \\
\end{array}\right] =
\left[\begin{array}{cc}
0 & 0 \\
0 & 0 \\
\end{array}\right]
$$

31. Substitute $A = X\Lambda X^{-1}$ into the product
    $(A - \lambda_1I)(A - \lambda_2I)\cdots(A - \lambda_nI)$ and explain why
    this produces the zero matrix. We are substituting the matrix $A$ for the
    number $\lambda$ in the polynomial $p(\lambda) = \det(A - \lambda I)$. The
    _Cayley-Hamilton Theorem_ says that this product is always $p(A) =$ _zero
    matrix_, even if $A$ is not diagonalizable.

Omitted.

32. If $A = \left[\begin{array}{cc}1 & 0 \\0 & 2 \\\end{array}\right]$ and
    $AB = BA$, show that
    $B = \left[\begin{array}{cc}a & b \\c & d \\\end{array}\right]$ is also a
    diagonal matrix. $B$ has the same eigen ____ as $A$ but different eigen
    ____. These diagonal matrices $B$ form a two-dimensional subspace of matrix
    space. $AB - BA = 0$ gives four equations for the unknowns $a, b, c, d$ -
    find the rank of the $4$ by $4$ matrix.

_Solution:_

**Proof:**

Suppose $A$ is the following $2 \times 2$ matrix:

$$ A =
\left[\begin{array}{cc}
1 & 0 \\
0 & 2 \\
\end{array}\right]
$$

Furthermore, suppose $B$ is a generic $2 \times 2$ matrix:

$$ B =
\left[\begin{array}{cc}
a & b \\
c & d \\
\end{array}\right]
$$

Lastly, suppose $AB =BA$.

It is to be demonstrated that $B$ is a diagonal matrix.

Consider $AB$:

$$ AB =
\left[\begin{array}{cc}
1 & 0 \\
0 & 2 \\
\end{array}\right]
\left[\begin{array}{cc}
a & b \\
c & d \\
\end{array}\right] =
\left[\begin{array}{cc}
a & b \\
2c & 2d \\
\end{array}\right]
$$

Then, consider $BA$:

$$ BA =
\left[\begin{array}{cc}
a & b \\
c & d \\
\end{array}\right]
\left[\begin{array}{cc}
1 & 0 \\
0 & 2 \\
\end{array}\right] =
\left[\begin{array}{cc}
a & 2b \\
c & 2d \\
\end{array}\right]
$$

By the supposition, $AB = BA$, so, by substitution:

$$ AB =
\left[\begin{array}{cc}
a & b \\
2c & 2d \\
\end{array}\right] =
\left[\begin{array}{cc}
a & 2b \\
c & 2d \\
\end{array}\right] = BA
$$

Thus we have the following equalities:

$$
a = a \\
b = 2b \\
2c = c \\
2d = 2d \\
$$

This evaluates to:

$$
a = a \\
b = 0 \\
c = 0 \\
d = d \\
$$

The reason for this is because when $2x = x$ for some $x \in \R$, the only
possible value for $x$ is $x = 0$.

When we rewrite $b$ with these re-evaluated entries we get:

$$ B =
\left[\begin{array}{cc}
a & 0 \\
0 & d \\
\end{array}\right]
$$

This is a diagonal matrix by the definition of diagonal. This is what was to be
demonstrated.

Q.E.D.

_$B$ has the same eigen (?) as $A$ but different eigen (?):_

vectors; values

33. The powers $A^k$ approach zero if all $|\lambda_i| < 1$ and they blow up if
    any $|\lambda_i > 1$. Peter Lax gives these striking examples in his book
    _Linear Algebra_:

$$ A =
\left[\begin{array}{cc}
3 & 2 \\
2 & 4 \\
\end{array}\right]
$$

$$ \|A^{1024}\| > 10^{700} $$

$$ B =
\left[\begin{array}{rr}
3 & 2 \\
-5 & -3 \\
\end{array}\right]
$$

$$ B^{1024} = I $$

$$ C =
\left[\begin{array}{rr}
5 & 7 \\
-3 & -4 \\
\end{array}\right]
$$

$$ C^{1024} = -C $$

$$ D =
\left[\begin{array}{rr}
5 & 6.9 \\
-3 & -4 \\
\end{array}\right]
$$

$$ \|D^{1024}\| < 10^{-78} $$

Find the eigenvalues $\lambda = e^{i\theta}$ of $B$ and $C$ to show $B^4 = I$
and $C^3 = -I$.

Omitted.

---

Page 343

## Problem Set 6.3

1. Find two $\lambda$'s and $x$'s so that $u = e^{\lambda t}x$ solves

$$ \frac{du}{dt} =
\left[\begin{array}{cc}
4 & 3 \\
0 & 1 \\
\end{array}\right]u
$$

What combination $u = c_1e^{\lambda_1t}x_1 + c_2e^{\lambda_2t}x_2$ starts from
$u(0) =(5, -2)$?

2. Solve Problem 1 for $u = (y, z)$ by back substitution, $z$ before $y$:

Solve $\dfrac{dz}{\sout{dt}} = z$ from $z(0) = -2$.

Then solve $\dfrac{dy}{\sout{dt}} = 4y + 3z$ from $y(0) = 5$.

The solution for $y$ will be a combination of $e^{4t}$ and $e^t$. The
$\lambda$'s are $4$ and $1$.

3.

a. If every column of $A$ adds to zero, why is $\lambda = 0$ an eigenvalue?

b. With negative diagonal and positive off-diagonal adding to zero, $u' = Au$
will be a "continuous" Markov equation. Find the eigenvalues and eigenvectors,
and the _steady state_ as $t \to \infty$.

Solve

$$ \frac{du}{dt} =
\left[\begin{array}{rr}
-2 & 3 \\
2 & -3 \\
\end{array}\right]u
$$

with

$$ u(0) = \begin{bmatrix}{}4\\1\end{bmatrix} $$

What is $u(\infty)$?

4. A door is opened between rooms that hold $v(0) = 30$ people and $w(0) = 10$
   people. The movement between rooms is proportional to the difference $v - w$:

$$ \frac{dv}{dt} = w - v $$

and

$$\frac{dw}{dt} = v - w $$

Show that the total $v + w$ is constant ($40$ people). Find the matrix in
$\dfrac{du}{dt} = Au$ and its eigenvalues and eigenvectors. What are $v$ and $w$
at $t = 1$ and $t = \infty$?

5. Reverse the diffusion of people in Problem 4 to $\dfrac{du}{dt} = -Au$:

$$ \frac{dv}{dt} = v - w $$

and

$$ \frac{dw}{dt} = w - v $$

The total $v + w$ still remains constant. How are the $\lambda$'s changed now
that $A$ is changed to $-A$? But show that $v(t)$ grows to infinity from
$v(0) = 30$.

6. $A$ has real eigenvalues but $B$ has complex eigenvalues:

$$ A =
\left[\begin{array}{cc}
a & 1 \\
1 & a \\
\end{array}\right]
$$

$$ B =
\left[\begin{array}{rr}
b & -1 \\
1 & b \\
\end{array}\right]
$$

($a$ and $b$ are real)

Find the conditions on $a$ and $b$ so that all solutions of
$\dfrac{du}{dt} = Au$ and $\dfrac{dv}{dt} = Bv$ approach zero as
$t \to \infty : \R e\lambda < 0$ for all eigenvalues.

7. Suppose $P$ is the projection matrix onto the $45\degree$ line $y = x$ in
   $\R^2$. What are its eigenvalues? If $\dfrac{du}{dt} = -Pu$ (notice minus
   sign) can 6ou find the limit of $u(t)$ at $t = \infty$ starting from
   $u(0) = (3, 1)$?

8. The rabbit population shows fast growth (from $6r$) but loss to wolves (from
   $-2w$) . The wolf population always grows in this model ($-w^2$ would control
   wolves):

$$ \frac{dr}{dt} = 6r - 2w $$

and

$$ \frac{dw}{dt} = 2r + w $$

Find the eigenvalues and eigenvectors. If $r(0) = w(0) = 30$ what are the
populations at time $t$? After a long time, what is the ratio of rabbits to
wolves?

9.

a. Write $(4, 0)$ as a combination $c_1x_1 + c_2x_2$ of these two eigenvectors
of $A$:

$$
\left[\begin{array}{rr}
0 & 1 \\
-1 & 0 \\
\end{array}\right]
\begin{bmatrix}{}1\\i\end{bmatrix} =
i\begin{bmatrix}{}1\\i\end{bmatrix}
$$

$$
\left[\begin{array}{rr}
0 & 1 \\
-1 & 0 \\
\end{array}\right]
\begin{bmatrix}{}1\\-i\end{bmatrix} =
-i\begin{bmatrix}{}1\\-i\end{bmatrix}
$$

b. The solution to $\dfrac{du}{dt} = Au$ starting from $(4, 0)$ is
$c_1e^{it}x_1 + c_2e^{-it}x_2$. Substitute $e^{it} = \cos t + i\sin t$ and
$e^{-it} = \cos t - i\sin t$ to find $u(t)$.

**Questions 10-13 reduce second-order equations to first-order systems for
$(y, y')$.**

10. Find $A$ to change the scalar equation $y'' = 5y' + 4y$ into a vector
    equation for $u = (y, y')$:

$$ \frac{du}{dt} = \begin{bmatrix}{}y'\\y''\end{bmatrix} = []\begin{bmatrix}{}y\\y'\end{bmatrix} = Au $$

What are the eigenvalues of $A$? Find them also by substituting
$y = e^{\lambda t}$ into $y'' = 5y' + 4y$.

11. The solution to $y'' = 0$ is a straight line $y = C + Dt$. Convert to a
    matrix equation:

$$ \frac{d}{\sout{dt}}\begin{bmatrix}{}y\\y'\end{bmatrix} =
\left[\begin{array}{cc}
0 & 1 \\
0 & 0 \\
\end{array}\right]
\begin{bmatrix}{}y\\y'\end{bmatrix}
$$

has the solution

$$ \begin{bmatrix}{}y\\y'\end{bmatrix} =
e^{At}\begin{bmatrix}{}y(0)\\y'(0)\end{bmatrix}
$$

This matrix $A$ has $\lambda = 0, 0$ and it cannot be diagonalized. Find $A^2$
and compute $e^{At} = I + At + \dfrac{1}{2}A^2t^2 + \cdots$. Multiply your
$e^{At}$ times $(y(0), y'(0))$ to check the straight line
$y(t) = y(0) + y'(0)t$.

12. Substitute $y = e^{\lambda t}$ into $y'' = 6y' - 9y$ to show that
    $\lambda = 3$ is a repeated root. This is trouble; we need a second solution
    after $e^{3t}$. The matrix equation is

$$ \frac{d}{dt}\begin{bmatrix}{}y\\y'\end{bmatrix} =
\left[\begin{array}{rr}
0 & 1 \\
-9 & 6 \\
\end{array}\right]
\begin{bmatrix}{}y\\y'\end{bmatrix}
$$

Show that this matrix has $\lambda = 3, 3$ and only one line of eigenvectors.
_Trouble here too_. Show that the second solution to $y'' = 6y' - 9y$ is
$y = te^{3t}$.

13.

a. Write down two familiar functions that solve the equation
$\dfrac{d^2y}{dt^2} = -9y$. Which one starts with $y(0) = 3$ and $y'(0) = 0$?

b. This second-order equation $y'' = -9y$ produces a vector equation $u' = Au$:

$$ u = \begin{bmatrix}{}y\\y'\end{bmatrix} $$

$$ \frac{du}{dt} = \begin{bmatrix}{}y'\\y''\end{bmatrix} =
\left[\begin{array}{rr}
0 & 1 \\
-9 & 0 \\
\end{array}\right]
\begin{bmatrix}{}y\\y'\end{bmatrix} = Au
$$

Find $u(t)$ by using the eigenvalues and eigenvectors of $A: u(0) = (3, 0)$.

14. The matrix in this equation is skew-symmetric ($A^{\mathbf{T}} = -A$):

$$ \frac{du}{dt} =
\left[\begin{array}{rrr}
0 & c & -b \\
-c & 0 & a \\
b & -a & 0 \\
\end{array}\right]u
$$

or

$$
\begin{array}{l}
u_1' = cu_2 - bu_3 \\
u_2' = au_3 - cu_1 \\
u_3' = bu_1 - au_2
\end{array}
$$

a. The derivative of $\|u(t)\|^2 = u_1^2 + u_2^2 + u_3^2$ is
$2u_1u_1' + 2u_2u_2' + 2u_3u_3'$. Substitute $u_1', u_2', u_3'$ to get _zero_.
Then $\|u(t)\|^2$ stays equal to $\|u(0)\|^2$.

b. _When $A$ is skew-symmetric_, $Q = e^{At}$ is _orthogonal_. Prove
$Q^{\mathbf{T}} = e^{-At}$ from the series for $Q = e^{At}$. Then
$Q^{\mathbf{T}}Q = I$.

15. A particular solution to $\dfrac{du}{dt} = Au - b$ is $u_p = A^{-1}b$, if
    $A$ is invertible. The usual solutions to $\dfrac{du}{dt} = Au$ give $u_n$.
    Find the complete solution $u = u_p + u_n$:

a. $\dfrac{du}{dt} = u - 4$

b.
$\dfrac{du}{dt} = \left[\begin{array}{cc}1 & 0 \\1 & 1 \\\end{array}\right]u - \begin{bmatrix}{}4\\6\end{bmatrix}$.

16. If $c$ is not an eigenvalue of $A$, substitute $u = e^{ct}v$ and find a
    particular solution to $\dfrac{du}{dt} = au - e^{ct}b$. How does it break
    down when $c$ is an eigenvalue of $A$? The "nullspace" of
    $\dfrac{du}{dt} = Au$ contains the usual solutions $e^{\lambda_it}x_i$.

17. Find a matrix $A$ to illustrate each of the unstable regions in Figure 6.5:

a. $\lambda_1 < 0$ and $\lambda_2 > 0$

b. $\lambda_1 > 0$ and $\lambda_2 > 0$

c. $\lambda = a \pm ib$ with $a > 0$.

**Questions 18-27 are about the matrix exponential $e^{At}$.

18. Write five terms of the infinite series for $e^{At}$. Take the $t$
    derivative of each term. Show that you have four terms of $Ae^{At}$.
    Conclusion: $e^{At}u_0$ solves $u' = Au$.

19. The matrix $B = \left[\begin{array}{rr}0 & -4 \\0 & 0 \\\end{array}\right]$
    has $B^2 = 0$. Find $e^{Bt}$ from a (short) infinite series. Check that the
    derivative of $e^{Bt}$ is $Be^{Bt}$.

20. Starting from $u(0)$ the solution at time $T$ is $e^{AT}u(0)$. Go an
    additional time $t$ to reach $e^{At}e^{AT}u(0)$. This solution at time
    $t + T$ can also be written as ____. Conclusion: $e^{At}$ times $e^{AT}$
    equals ____.

21. Write $A = \left[\begin{array}{cc}1 & 4 \\0 & 0 \\\end{array}\right]$ in the
    form $X\Lambda X^{-1}$. Find $e^{At}$ from $Xe^{\Lambda t}X^{-1}$.

22. If $A^2 = A$ show that the infinite series produces
    $e^{At} = I + (e^t - 1)A$. For
    $A = \left[\begin{array}{cc}1 & 4 \\0 & 0 \\\end{array}\right]$ in Problem
    21 this gives $e^{At} =$ ____.

23. Generally $e^Ae^B$ is different from $e^Be^A$. They are both different from
    $e^{A + B}$. Check this using Problems 21-22 and 19. (If $AB = BA$, all
    three are the same.)

$$ A =
\left[\begin{array}{cc}
1 & 4 \\
0 & 0 \\
\end{array}\right]
$$

$$ B =
\left[\begin{array}{rr}
0 & -4\\
0 & 0 \\
\end{array}\right]
$$

$$ A + B =
\left[\begin{array}{cc}
1 & 0 \\
0 & 0 \\
\end{array}\right]
$$

24. Write $A = \left[\begin{array}{cc}1 & 1 \\0 & 3 \\\end{array}\right]$ as
    $X\Lambda X^{-1}$. Multiply $Xe^{\Lambda t}X^{-1}$ to find the matrix
    exponential $e^{At}$. Check $e^{At}$ and the derivative of $e^{At}$ when
    $t = 0$.

25. Put $A = \left[\begin{array}{cc}1 & 3 \\0 & 0 \\\end{array}\right]$ into the
    infinite series to find $e^{At}$. First compute $A^2$ and $A^n$:

$$ e^{At} =
\left[\begin{array}{cc}
1 & 0 \\
0 & 1 \\
\end{array}\right] +
\left[\begin{array}{cc}
t & 3t \\
0 & 0 \\
\end{array}\right] +
\frac{1}{2}
\left[\begin{array}{cc}
\text{\ } & \text{\ } \\
\text{\ } & \text{\ } \\
\end{array}\right] + \cdots =
\left[\begin{array}{cc}
e^t & \text{\ } \\
0 & \text{\ } \\
\end{array}\right]
$$

26. (Recommended) Give two reasons why the matrix exponential $e^{At}$ is never
    singular:

a. Write down its inverse.

b. Why are these eigenvalues nonzero? If $Ax = \lambda x$ then $e^{At}x =$
____$x$.

27. Find a solution $x(t), y(t)$ that gets large as $t \to \infty$. To avoid
    this instability a scientist exchanged the two equations:

$$
\begin{array}{l}
\frac{dx}{dt} = 0x - 4y \\
\frac{dy}{dt} = -2x + 2y
\begin{end}
$$

becomes

$$
\begin{array}{l}
\frac{dy}{dt} = -2x + 2y
\frac{dx}{dt} = 0x - 4y \\
\begin{end}
$$

Now the matrix $\left[\begin{array}{rr}-2 & 2 \\0 & -4 \\\end{array}\right]$ is
stable. It has negative eigenvalues. How can this be?
