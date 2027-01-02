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

_Solution:_

Since this matrix is triangular, we can see that $\lambda_1 = 4$ and
$\lambda_2 = 1$. Now to find our eigenvectors:

$$ (A - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{cc}
0 & 3 \\
0 & -3 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}1\\0\end{bmatrix}
$$

$$ (A - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{cc}
3 & 3 \\
0 & 0 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}-1\\1\end{bmatrix}
$$

Here is where we get into some new material, so from here we take our two
eigenvectors and we solve for our constants $c$'s by setting them equal to the
given $u(0)$:

$$ c_1\begin{bmatrix}{}1\\0\end{bmatrix} + c_2\begin{bmatrix}{}-1\\1\end{bmatrix} = \begin{bmatrix}{}5\\-2\end{bmatrix} $$

This yields:

$$
\begin{array}{l}
c_1 - c_2 = 5 \\
c_2 = -2 \\
\end{array} \Rightarrow
\begin{array}{l}
c_1 = 3 \\
c_2 = -2 \\
\end{array}
$$

Now it's a simple matter of plugging it into the linear combination for $u$,
that is:

$$ u(t) = c_1e^{\lambda_1 t}x_1 + c_2e^{\lambda_2 t}x_2 $$

$$ u(t) = 3e^{4t}\begin{bmatrix}{}1\\0\end{bmatrix} - 2e^{t}\begin{bmatrix}{}-1\\1\end{bmatrix} $$

2. Solve Problem 1 for $u = (y, z)$ by back substitution, $z$ before $y$:

Solve $\dfrac{dz}{dt} = z$ from $z(0) = -2$.

Then solve $\dfrac{dy}{dt} = 4y + 3z$ from $y(0) = 5$.

The solution for $y$ will be a combination of $e^{4t}$ and $e^t$. The
$\lambda$'s are $4$ and $1$.

_Solution:_

Now, keep in mind that $u = \begin{bmatrix}{}y\\z\end{bmatrix}$, so we can take
our found solution from Problem 1:

$$ u(t) = c_1e^{\lambda_1 t}x_1 + c_2e^{\lambda_2 t}x_2 $$

And plug in all except for the given $u(0)$:

$$ c_1e^{4t}\begin{bmatrix}{}1\\0\end{bmatrix} + c_2e^t\begin{bmatrix}{}-1\\1\end{bmatrix} = \begin{bmatrix}{}y\\z\end{bmatrix} $$

Again, this yields:

$$
\begin{array}{l}
c_1e^{4t} - c_2e^t = y \\
c_2e^t = z \\
\end{array}
$$

Now, here is where we solve one of our first differential equations ever, we
have from Strang to:

Solve $\dfrac{dz}{dt} = z$ from $z(0) = -2$.

From our yield above we know that:

$$ c_2e^t = z $$

This can be read as:

$$ z(t) = c_2e^t $$

Find $c_2$ from $z(0) = -2$ like so:

$$ z(0) = c_2e^{(0)} = -2 $$

$$ c_2(1) = -2 $$

$$ c_2 = -2 $$

Now, since we know that $c_2 = -2$, we plug that in for our solution to $y$ from
before:

$$ c_1e^{4t} - c_2e^t = y \to c_1e^{4t} + 2e^t = y $$

Here, we solve from the given $y(0) = 5$:

$$ y(t) = c_1e^{4t} + 2e^t $$

$$ y(0) = c_1e^{4(0)} + 2e^{(0)} = 5 $$

$$ c_1(1) + 2(1) = 5 $$

$$ c_1 + 2 = 5 $$

$$ c_1 = 3 $$

Notice that since $z(0) = -2$, and $y(0) = 5$, these correspond to the given
$u(0) = (5, -2)$ from Problem 1, and we come up with the same linear combination
when plugging in these found $c_1, c_2$.

3.

a. If every column of $A$ adds to zero, why is $\lambda = 0$ an eigenvalue?

If every column of $A$ adds to zero, then $A$ is singular since the rows are
dependent, and thus $|A - \lambda I|$ will yield at least one $\lambda = 0$.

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

_Solution:_

Firstly, let's establish that this:

$$ \frac{du}{dt} =
\left[\begin{array}{rr}
-2 & 3 \\
2 & -3 \\
\end{array}\right]u
$$

is $u' = Au$ (just clarifying for future self notes).

So, let's find our $\lambda$'s and $x$'s as per usual:

$$ |A - \lambda I| =
\begin{vmatrix}
-2 - \lambda & 3 \\
2 & -3 - \lambda \\
\end{vmatrix} \\
= (-2 - \lambda)(-3 - \lambda) - (3)(2) \\
= \lambda^2 + 5\lambda + 6 -  6 \\
= \lambda^2 + 5\lambda \\
= \lambda(\lambda + 5) \\
\to \lambda_1 = 0, \lambda_2 = -5
$$

$$ (A - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{rr}
-2 & 3 \\
2 & -3 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}3\\2\end{bmatrix}
$$

$$ (A - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{rr}
3 & 3 \\
2 & 2 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}-1\\1\end{bmatrix}
$$

Now, find $u(0)$ and then solve for the $c$'s:

$$ u(0) = c_1\begin{bmatrix}{}3\\2\end{bmatrix} + c_2\begin{bmatrix}{}-1\\1\end{bmatrix} = \begin{bmatrix}{}4\\1\end{bmatrix} $$

$$
\begin{array}{l}
3c_1 - c_2 = 4 \\
2c_1 + c_2 = 1 \\
\end{array} \Rightarrow \\
\begin{array}{l}
5c_1 = 5 \to c_1 = 1
\end{array} \Rightarrow \\
2(1) + c_2 = 1 \to c_2 = -1
$$

Now, we plug in $c_1, c_2$ for our more general $t$ with the growth factors
$e$'s:

$$ u(t) = (1)e^{0t}\begin{bmatrix}{}3\\2\end{bmatrix} + (-1)e^{-5t}\begin{bmatrix}{}-1\\1\end{bmatrix} $$

$$ u(t) = \begin{bmatrix}{}3\\2\end{bmatrix} - e^{-5t}\begin{bmatrix}{}-1\\1\end{bmatrix} $$

_What is $u(\infty)$?:_

As $t \to \infty$, the second term
$-e^{-5}t\begin{bmatrix}{}-1\\1\end{bmatrix} \to 0$, and thus $u(\infty) is:$

$$ u(\infty) = \begin{bmatrix}{}3\\2\end{bmatrix} $$

And this is the _steady state_ Strang asked for.

4. A door is opened between rooms that hold $v(0) = 30$ people and $w(0) = 10$
   people. The movement between rooms is proportional to the difference $v - w$:

$$ \frac{dv}{dt} = w - v $$

and

$$\frac{dw}{dt} = v - w $$

Show that the total $v + w$ is constant ($40$ people). Find the matrix in
$\dfrac{du}{dt} = Au$ and its eigenvalues and eigenvectors. What are $v$ and $w$
at $t = 1$ and $t = \infty$?

_Solution:_

First, define $A$, to do this notice that:

$$
\begin{array}{l}
\dfrac{dv}{dt} = w - v
\dfrac{dw}{dt} = v - w
\end{array}
$$

Can be organized into a matrix as along as the $v$'s and $w$'s are in the same
"columns:"

$$
\begin{array}{l}
\dfrac{dv}{dt} = -v + w
\dfrac{dw}{dt} = v - w
\end{array}
$$

Now we translate this into $A$:

$$ A =
\left[\begin{array}{cc}
-1 & 1 \\
1 & -1 \\
\end{array}\right]
$$

So now we derive the eigenvalues/eigenvectors:

$$ |A - \lambda I| =
\begin{vmatrix}
-1 - \lambda & 1 \\
1 & -1 - \lambda \\
\end{vmatrix} \\
= (-1 - \lambda)(-1 - \lambda) - (1)(1) \\
= \lambda^2 + 2\lambda + 1 - 1 \\
= \lambda^2 + 2\lambda \\
= \lambda(\lambda + 2) \\
\to \lambda_1 = 0, \lambda_2 = -2
$$

$$ (A - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{cc}
-1 & 1 \\
1 & -1 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}1\\1\end{bmatrix}
$$

$$ (A - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{cc}
1 & 1 \\
1 & 1 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}-1\\1\end{bmatrix}
$$

Now find $c$'s from $v(0), w(0), x_1, x_2$:

$$ u(0) = c_1\begin{bmatrix}{}1\\1\end{bmatrix} + c_2\begin{bmatrix}{}-1\\1\end{bmatrix} = \begin{bmatrix}{}30\\10\end{bmatrix} $$

$$
\begin{array}{l}
c_1 - c_2 = 30 \\
c_1 + c_2 = 10 \\
\end{array} \Rightarrow \\
2c_1 = 40 \to c_1 = 20 \Rightarrow \\
(20) - c_2 = 30 \to c_2 = -10
$$

Then, our generic $u(t)$ is:

$$ u(t) = 20e^{0t}\begin{bmatrix}{}1\\1\end{bmatrix} + (-10)e^{-2t}\begin{bmatrix}{}-1\\1\end{bmatrix} $$

$$ u(t) = 20\begin{bmatrix}{}1\\1\end{bmatrix} - 10e^{-2t}\begin{bmatrix}{}-1\\1\end{bmatrix} $$

$$ u(t) = \begin{bmatrix}{}20\\20\end{bmatrix} - 10e^{-2t}\begin{bmatrix}{}-1\\1\end{bmatrix} $$

$$ u(t) = \begin{bmatrix}{}20\\20\end{bmatrix} + e^{-2t}\begin{bmatrix}{}10\\-10\end{bmatrix} $$

Now find $v$ and $w$ at $t = 1$:

$$ u(1) = \begin{bmatrix}{}20\\20\end{bmatrix} + e^{-2(1)}\begin{bmatrix}{}10\\-10\end{bmatrix} $$

$$ = \begin{bmatrix}{}20\\20\end{bmatrix} + e^{-2}\begin{bmatrix}{}10\\-10\end{bmatrix} $$

$$ = \begin{bmatrix}{}20\\20\end{bmatrix} + \begin{bmatrix}{}10e^{-2}\\-10e^{-2}\end{bmatrix} $$

$$ = \begin{bmatrix}{}20 + 10e^{-2}\\20 - 10e^{-2}\end{bmatrix} = \begin{bmatrix}{}v(1)\\w(1)\end{bmatrix} $$

Now find $v$ and $w$ at $t = \infty$:

$$ u(\infty) = \begin{bmatrix}{}20\\20\end{bmatrix} + e^{-2(\infty)}\begin{bmatrix}{}10\\-10\end{bmatrix} $$

As $t \to \infty$, $e^{-2t} \to 0$, and thus:

$$ u(\infty) = \begin{bmatrix}{}20\\20\end{bmatrix} $$

5. Reverse the diffusion of people in Problem 4 to $\dfrac{du}{dt} = -Au$:

$$ \frac{dv}{dt} = v - w $$

and

$$ \frac{dw}{dt} = w - v $$

The total $v + w$ still remains constant. How are the $\lambda$'s changed now
that $A$ is changed to $-A$? But show that $v(t)$ grows to infinity from
$v(0) = 30$.

_Solution:_

Here the sign changes do make a difference, since we have $-A$:

$$ -A =
\left[\begin{array}{rr}
1 & -1 \\
-1 & 1 \\
\end{array}\right]
$$

Now find the $\lambda$'s, $x$'s:

$$ |A - \lambda I| =
\begin{vmatrix}
1 - \lambda & -1 \\
-1 & 1 - \lambda \\
\end{vmatrix} \\
= (1 - \lambda)(1 - \lambda) - (-1)(-1) \\
= \lambda^2 - 2\lambda + 1 - 1 \\
= \lambda^2 - 2\lambda \\
= \lambda(\lambda - 2) \\
\to \lambda_1 = 0, \lambda_2 = 2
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

These are the same eigenvectors as from problem 4 (as was established in 6.2,
$-A$ has the same eigen**vectors** as $A$, but not the same eigenvalues).

This changes our final generic $u(t)$ found in problem $4$ slightly (recall that
we have a second growth factor of $e^{\lambda_2 t}$), so:

$$ u(t) = \begin{bmatrix}{}20\\20\end{bmatrix} + e^{2t}\begin{bmatrix}{}10\\-10\end{bmatrix} $$

So, as we can see, since we derived this $u$ from $v(0) = 30$, we can see that
as $t \to \infty$, then $e^{2t} \to \infty$, specifically:

$$ v(t) = 20 + 10e^{2t} \to \infty \text{ as } t \to \infty $$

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

_Solution:_

Recall the generic formula for $u(t)$:

$$ u(t) = c_1e^{\lambda_1 t}x_1 + c_2e^{\lambda_2 t}x_2 + \cdots + c_ne^{\lambda_n t}x_n $$

It becomes apparent that as $t \to \infty$, whether or not $u(t) \to 0$ or
$u(t) \to \infty$ depends on whether any $e^{\lambda_n t} \to 0$ or
$e^{\lambda_n t} \to \infty$. Specifically, it depends on if the real value part
of the $\lambda$'s (_i.e._ $\lambda = r + i$, where $r \in \R$) are $> 0$ or
$< 0$.

Thus consider what happens when we find the $\lambda$'s for $A$:

$$ |A - \lambda I| =
\begin{vmatrix}
a - \lambda & 1 \\
1 & a - \lambda \\
\end{vmatrix} \\
= (a - \lambda)(a - \lambda) - (1)(1) \\
= \lambda^2 - 2a\lambda + a^2 - 1 \\
\to \lambda^2 - 2a\lambda + a^2 - 1 = 0 \\
\to \lambda^2 - 2a\lambda + a^2 = 1 \\
\to (\lambda - a)^2 = 1 \\
\to \sqrt{(\lambda - a)} = \pm 1 \\
\to \lambda - a = \pm 1 \\
\to \lambda_1 = a + 1, \lambda_2 = a - 1
$$

It follows that the condition on $a$ so that all solutions of
$\dfrac{du}{dt} = Au$ to approach $0$ as $t \to \infty$, it will require that
$a + 1 < 0 \to a < -1$ and $a - 1 < 0 \to a < 1$, or equivalently $a < -1$.

Similarly, we can find the determinant of $B$ for a similar conclusion for $b$:

$$ |B - \lambda I| =
\begin{vmatrix}
b - \lambda & -1 \\
1 & b - \lambda \\
\end{vmatrix} \\
= (b - \lambda)(b - \lambda) - (-1)(1) \\
= (b - \lambda)^2 + 1 \\
\to (b - \lambda)^2 + 1 = 0 \\
\to (b - \lambda)^2 = -1 \\
\to \sqrt{b - \lambda} = \pm i \\
\to b - \lambda = \pm i \\
\to b - \lambda_1 = i, b - \lambda_2 = -i \\
\to \lambda_1 = b - i , \lambda_2 = b + i \\
$$

And so, for $u(t) \to 0$ as $t \to \infty$, it follows that $b - i < 0$ and
$b + i < 0$, but recall that the real part of $\lambda$ is the part that causes
the greatest impact on the change in the growth factor $e^{\lambda_n t}$, so:
the condition becomes $b < 0$.

7. Suppose $P$ is the projection matrix onto the $45\degree$ line $y = x$ in
   $\R^2$. What are its eigenvalues? If $\dfrac{du}{dt} = -Pu$ (notice minus
   sign) can you find the limit of $u(t)$ at $t = \infty$ starting from
   $u(0) = (3, 1)$?

_Solution:_

_Suppose $P$ is the projection matrix onto the $45\degree$ line $y = x$ in
$\R^2$. What are its eigenvalues?:_

If $y = x$, then any vector of $\begin{bmatrix}{}x\\x\end{bmatrix}$ works.
Recall the generic projection matrix formula:

$$ P = \frac{aa^{\mathbf{T}}}{a^{\mathbf{T}}a} $$

So, for $y = x$, let $a = \begin{bmatrix}{}1\\1\end{bmatrix}$, then:

$$ aa^{\mathbf{T}} =
\begin{bmatrix}{}1\\1\end{bmatrix}
\left[\begin{array}{cc}
1 & 1 \\
\end{array}\right] =
\left[\begin{array}{cc}
1 & 1 \\
1 & 1 \\
\end{array}\right]
$$

$$ a^{\mathbf{T}}a =
\left[\begin{array}{cc}
1 & 1 \\
\end{array}\right]
\begin{bmatrix}{}1\\1\end{bmatrix} = 2
$$

$$ P =
\frac{1}{2}
\left[\begin{array}{cc}
1 & 1 \\
1 & 1 \\
\end{array}\right]
$$

Then its eigenvalues are:

$$ |P - \lambda I| =
\begin{vmatrix}
\frac{1}{2} - \lambda & \frac{1}{2} \\
\frac{1}{2} & \frac{1}{2} - \lambda \\
\end{vmatrix} \\
= \left(\frac{1}{2} - \lambda\right)\left(\frac{1}{2} - \lambda\right) - \left(\frac{1}{2}\right)\left(\frac{1}{2}\right) \\
= \lambda^2 - \lambda + \frac{1}{4} - \frac{1}{4} \\
= \lambda(\lambda - 1) \\
\to \lambda_1 = 0, \lambda_2 = 1
$$

_If $\dfrac{du}{dt} = -Pu$ (notice minus sign) can you find the limit of $u(t)$
at $t = \infty$ starting from $u(0) = (3, 1)$?:_

$$ -P =
-\frac{1}{2}
\left[\begin{array}{cc}
1 & 1 \\
1 & 1 \\
\end{array}\right]
$$

$$ |-P - \lambda I| =
\begin{vmatrix}
-\frac{1}{2} - \lambda & -\frac{1}{2} \\
-\frac{1}{2} & -\frac{1}{2} - \lambda \\
\end{vmatrix} \\
= \left(-\frac{1}{2} - \lambda\right)\left(-\frac{1}{2} - \lambda\right) - \left(-\frac{1}{2}\right)\left(-\frac{1}{2}\right) \\
= \lambda^2 + \lambda + \frac{1}{4} - \frac{1}{4} \\
= \lambda(\lambda + 1) \\
\to \lambda_1 = 0, \lambda_2 = -1 \\
$$

$$ (-P - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{cc}
-\frac{1}{2} & -\frac{1}{2} \\
-\frac{1}{2} & -\frac{1}{2} \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}-1\\1\end{bmatrix}
$$

$$ (-P - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{cc}
\frac{1}{2} & -\frac{1}{2} \\
-\frac{1}{2} & \frac{1}{2} \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}1\\1\end{bmatrix}
$$

Recall from the problem statement that $u(0) = (3, 1)$:

$$ u(0) = c_1\begin{bmatrix}{}-1\\1\end{bmatrix} + c_2\begin{bmatrix}{}1\\1\end{bmatrix} = \begin{bmatrix}{}3\\1\end{bmatrix} $$

$$
\begin{array}{l}
c_2 - c_1 = 3 \\
c_1 + c_2 = 1 \\
\end{array} \Rightarrow \\
2c_2 = 4 \to c_2 = 2 \Rightarrow \\
2 - c_1 = 3 \to c_1 = -1
$$

Now, generic $u(t)$ becomes:

$$ u(t) = (-1)e^{0t}\begin{bmatrix}{}-1\\1\end{bmatrix} + (2)e^{-1t}\begin{bmatrix}{}1\\1\end{bmatrix} $$

$$ u(t) = (-1)\begin{bmatrix}{}-1\\1\end{bmatrix} + e^{-t}\begin{bmatrix}{}2\\2\end{bmatrix} $$

$$ u(t) = \begin{bmatrix}{}1\\-1\end{bmatrix} + e^{-t}\begin{bmatrix}{}2\\2\end{bmatrix} $$

Now consider as $t \to \infty$ with $u(\infty)$:

$$ u(\infty) = \begin{bmatrix}{}1\\-1\end{bmatrix} + e^{-\infty}\begin{bmatrix}{}2\\2\end{bmatrix} $$

Thus as $t \to \infty$, $e^{-\infty} \to 0$, and thus:

$$ u(\infty) = \begin{bmatrix}{}1\\-1\end{bmatrix} $$

a _steady state_.

8. The rabbit population shows fast growth (from $6r$) but loss to wolves (from
   $-2w$) . The wolf population always grows in this model ($-w^2$ would control
   wolves):

$$ \frac{dr}{dt} = 6r - 2w $$

and

$$ \frac{dw}{dt} = 2r + w $$

Find the eigenvalues and eigenvectors. If $r(0) = w(0) = 30$ what are the
populations at time $t$? After a long time, what is the ratio of rabbits to
wolves?

_Solution:_

Put $r'$ and $w'$ in a matrix, $A$:

$$ A =
\left[\begin{array}{rr}
6 & -2 \\
2 & 1 \\
\end{array}\right]
$$

Find eigenvalues/eigenvectors:

$$ |A - \lambda I| =
\begin{vmatrix}
6 - \lambda & -2 \\
2 & 1 - \lambda \\
\end{vmatrix} \\
= (6 - \lambda)(1 - \lambda) - (-2)(2) \\
= \lambda^2 - 7\lambda + 6 + 4 \\
= \lambda^2 - 7\lambda + 10 \\
= (\lambda - 5)(\lambda - 2) \\
\to \lambda_1 = 2, \lambda_2 = 5
$$

$$ (A - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{rr}
4 & -2 \\
2 & -1 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}1\\2\end{bmatrix}
$$

$$ (A - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{rr}
1 & -2 \\
2 & -4 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}2\\1\end{bmatrix}
$$

Now find all $c$'s:

$$ u(0) = c_1\begin{bmatrix}{}1\\2\end{bmatrix} + c_2\begin{bmatrix}{}2\\1\end{bmatrix} = \begin{bmatrix}{}30\\30\end{bmatrix} $$

$$
\begin{array}{l}
c_1 + 2c_2 = 30 \\
2c_1 + c_2 = 30 \\
\end{array} \Rightarrow \\
3c_1 + 3c_2 = 60 \Rightarrow \\
c_1 + c_2 = 20 \Rightarrow \\
(c_1 + 2c_2 = 30) - (c_1 + c_2 = 20) \to c_2 = 10 \Rightarrow \\
c_1 + 2(10) = 30 \to c_1 = 10 \\
$$

Now, generic $u(t)$ is:

$$ u(t) = 10e^{2t}\begin{bmatrix}{}1\\2\end{bmatrix} + 10e^{5t}\begin{bmatrix}{}2\\1\end{bmatrix} $$

$$ u(t) = \begin{bmatrix}{}10e^{2t} + 20e^{5t}\\20e^{2t} +10e^{5t}\end{bmatrix} = \begin{bmatrix}{}r(t)\\w(t)\end{bmatrix}$$

Given enough time (_i.e._ as $t \to \infty$) the terms with the larger exponent
power $e^{5t}$ dominate, and thus over time, there will roughly always be twice
as many rabbits are there are wolves.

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

_Solution:_

$$ c_1\begin{bmatrix}{}1\\i\end{bmatrix} + c_2\begin{bmatrix}{}1\\-i\end{bmatrix} = \begin{bmatrix}{}4\\0\end{bmatrix} $$

$$
c_1 + c_2 = 4 \\
ic_1 - ic_2 = 0 \Rightarrow \\
i(c_1 - c_2) = 0 \to c_1 - c_2 = 0 \Rightarrow \\
2c_1 = 4 \to c_1 = 2
2 + c_2 = 4 \to c_2 = 2
$$

$$ 2\begin{bmatrix}{}1\\i\end{bmatrix} + 2\begin{bmatrix}{}1\\-i\end{bmatrix} = \begin{bmatrix}{}4\\0\end{bmatrix} $$

b. The solution to $\dfrac{du}{dt} = Au$ starting from $(4, 0)$ is
$c_1e^{it}x_1 + c_2e^{-it}x_2$. Substitute $e^{it} = \cos t + i\sin t$ and
$e^{-it} = \cos t - i\sin t$ to find $u(t)$.

_Solution:_

$$ u(t) = 2(\cos t + i\sin t)\begin{bmatrix}{}1\\i\end{bmatrix} + 2(\cos t - i\sin t)\begin{bmatrix}{}1\\-i\end{bmatrix} $$

$$ u(t) = \begin{bmatrix}{}2\cos t + 2i\sin t\\2i\cos t - 2\sin t\end{bmatrix} + \begin{bmatrix}{}2\cos t - 2i\sin t\\-2i\cos t - 2\sin t\end{bmatrix} $$

$$ u(t) = \begin{bmatrix}{}4\cos t\\-4\sin t\end{bmatrix} $$

**Questions 10-13 reduce second-order equations to first-order systems for
$(y, y')$.**

10. Find $A$ to change the scalar equation $y'' = 5y' + 4y$ into a vector
    equation for $u = (y, y')$:

$$ \frac{du}{dt} = \begin{bmatrix}{}y'\\y''\end{bmatrix} = []\begin{bmatrix}{}y\\y'\end{bmatrix} = Au $$

What are the eigenvalues of $A$? Find them also by substituting
$y = e^{\lambda t}$ into $y'' = 5y' + 4y$.

_Solution:_

Since we are given $y'' = 5y' + 4y$, we can derive
$\begin{bmatrix}{}y'\\y''\end{bmatrix}$ like so:

$$
y' = 0y + 1y' \\
y'' = 4y + 5y' \\
$$

Thus $A$ is:

$$ A =
\left[\begin{array}{cc}
0 & 1 \\
4 & 5 \\
\end{array}\right]
$$

Thus we have:

$$ \frac{du}{dt} = \begin{bmatrix}{}y'\\y''\end{bmatrix} = \left[\begin{array}{cc}0 & 1 \\4 & 5 \\\end{array}\right]\begin{bmatrix}{}y\\y'\end{bmatrix} = Au $$

_What are the eigenvalues of $A$?:_

$$ |A - \lambda I| =
\begin{vmatrix}
0 - \lambda & 1 \\
4 & 5 - \lambda \\
\end{vmatrix} \\
= (-\lambda)(5 - \lambda) - (1)(4) \\
= \lambda^2 - 5\lambda - 4 \\
$$

$$ \lambda = \frac{-(-5) \pm \sqrt{(-5)^2 - 4(1)(-4)}}{2(1)} $$

$$ \lambda = \frac{5 \pm \sqrt{41}}{2} $$

$$ \lambda_1 = \frac{5 + \sqrt{41}}{2} $$

$$ \lambda_2 = \frac{5 - \sqrt{41}}{2} $$

_Find them also by substituting $y = e^{\lambda t}$ into $y'' = 5y' + 4y$:_

$$ y'' = 5y' + 4y $$

$$ (e^{\lambda t})'' = 5(e^{\lambda t})' + 4(e^{\lambda t})  $$

$$ (\lambda e^{\lambda t})' = 5(\lambda e^{\lambda t}) + 4e^{\lambda t}  $$

$$ \lambda^2 e^{\lambda t} = 5\lambda e^{\lambda t} + 4e^{\lambda t}  $$

$$ \lambda^2 e^{\lambda t} - 5\lambda e^{\lambda t} - 4e^{\lambda t} = 0 $$

$$ \lambda = \frac{-(-5) \pm \sqrt{(-5)^2 - 4(1)(-4)}}{2(1)} $$

$$ \lambda = \frac{5 \pm \sqrt{41}}{2} $$

$$ \lambda_1 = \frac{5 + \sqrt{41}}{2} $$

$$ \lambda_2 = \frac{5 - \sqrt{41}}{2} $$

11. The solution to $y'' = 0$ is a straight line $y = C + Dt$. Convert to a
    matrix equation:

$$ \frac{d}{dt}\begin{bmatrix}{}y\\y'\end{bmatrix} =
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

_Solution:_

$$ A^2 =
\left[\begin{array}{cc}
0 & 1 \\
0 & 0 \\
\end{array}\right]
\left[\begin{array}{cc}
0 & 1 \\
0 & 0 \\
\end{array}\right] =
\left[\begin{array}{cc}
0 & 0 \\
0 & 0 \\
\end{array}\right]
$$

Since $A^2 = \mathbf{0}$, it follows that $e^{At}$ is:

$$ e^{At} = I + At + \mathbf{0} + \cdots + \mathbf{0} + \cdots $$

since all other powers of $A$ will also be $\mathbf{0}$.

$$ e^{At} =
I +
\left[\begin{array}{cc}
0 & 1 \\
0 & 0 \\
\end{array}\right]t
$$

$$ e^{At} =
\left[\begin{array}{cc}
1 & 0 \\
0 & 1 \\
\end{array}\right] +
\left[\begin{array}{cc}
0 & t \\
0 & 0 \\
\end{array}\right]
$$

$$ e^{At} =
\left[\begin{array}{cc}
1 & t \\
0 & 1 \\
\end{array}\right]
$$

_Multiply your $e^{At}$ times $(y(0), y'(0))$ to check the straight line
$y(t) = y(0) + y'(0)t$:_

$$ e^{At}\begin{bmatrix}{}y(0)\\y'(0)\end{bmatrix} =
\left[\begin{array}{cc}
1 & t \\
0 & 1 \\
\end{array}\right]
\begin{bmatrix}{}y(0)\\y'(0)\end{bmatrix} =
\begin{bmatrix}{}y(0) + y'(0)t\\y'(0)\end{bmatrix}
$$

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

_Solution:_

_Substitute $y = e^{\lambda t}$ into $y'' = 6y' - 9y$ to show that $\lambda = 3$
is a repeated root:_

$$ (e^{\lambda t})'' = 6(e^{\lambda t})' - 9(e^{\lambda t}) $$

$$ (\lambda e^{\lambda t})' = 6(\lambda e^{\lambda t}) - 9e^{\lambda t} $$

$$ \lambda^2 e^{\lambda t} = 6\lambda e^{\lambda t} - 9e^{\lambda t} $$

$$ \lambda^2 e^{\lambda t} - 6\lambda e^{\lambda t} + 9e^{\lambda t} = 0 $$

$$ e^{\lambda t}(\lambda^2 - 6\lambda + 9) = 0 $$

$$ \lambda^2 - 6\lambda + 9 = 0 $$

$$ (\lambda - 3)^2 = 0 $$

$$ \lambda_1 = 3, \lambda_2 = 3 $$

_Show that this matrix has $\lambda = 3, 3$ and only one line of eigenvectors:_

$$ A =
\left[\begin{array}{rr}
0 & 1 \\
-9 & 6 \\
\end{array}\right]
$$

$$ |A - \lambda| =
\begin{vmatrix}
0 - \lambda & 1 \\
-9 & 6 - \lambda \\
\end{vmatrix} \\
= (-\lambda)(6 - \lambda) - (1)(-9) \\
= \lambda^2 - 6\lambda + 9 \\
= (\lambda - 3)^2 \\
\to \lambda_1 = 3, \lambda_2 = 3
$$

_Show that the second solution to $y'' = 6y' - 9y$ is $y = te^{3t}$:_

Substitute $y = te^{3t}$ to $y'' = 6y' - 9y$ to solve:

$$ (te^{3t})'' = 6(te^{3t})' - 9(te^{3t}) $$

Evaluate left-hand side first:

$$ (te^{3t})'' $$

First derivative first:

$$ (te^{3t})' = (t)'(e^{3t}) + (t)(e^{3t})' $$

$$ = 1(e^{3t}) + (t)(3e^{3t}) $$

$$ = e^{3t} + 3te^{3t} $$

now take second derivative:

$$ = (e^{3t} + 3te^{3t})' $$

$$ = (e^{3t})' + (3te^{3t})' $$

$$ = 3e^{3t} + [(3t)'(e^{3t}) + (3t)(e^{3t})'] $$

$$ = 3e^{3t} + [3e^{3t} + (3t)(3e^{3t})] $$

$$ = 3e^{3t} + 3e^{3t} + 9te^{3t} $$

$$ = 6e^{3t} + 9te^{3t} $$

Now the right-hand side:

$$ 6(te^{3t})' - 9(te^{3t}) $$

$$ 6[(t)'(e^{3t}) + (t)(e^{3t})'] - 9te^{3t} $$

$$ 6[1(e^{3t}) + (t)(3e^{3t})] - 9te^{3t} $$

$$ 6[e^{3t} + 3te^{3t})] - 9te^{3t} $$

$$ 6e^{3t} + 18te^{3t}) - 9te^{3t} $$

$$ 6e^{3t} + 9te^{3t} $$

The right-hand and left-hand sides are equal, and so $y = te^{3t}$ is a solution
to $y'' = 6y' - 9y$.

13.

a. Write down two familiar functions that solve the equation
$\dfrac{d^2y}{dt^2} = -9y$. Which one starts with $y(0) = 3$ and $y'(0) = 0$?

_Solution:_

The two familiar functions are:

$$ \sin(3t)' = 3\cos(3t) $$

$$ \sin(3t)'' = -9\sin(3t) $$

and:

$$ \cos(3t)' = -3\sin(3t) $$

$$ \cos(3t)'' = -9\cos(3t) $$

$y(0) = 3$ is:

$$ y(0) = 3 $$

$$ y(0) = C\cos(3 \cdot 0) = 3 $$

$$ y(0) = C\cos(0) = 3 $$

$$ y(0) = C(1) = 3 $$

$$ y(0) = 3(1) = 3 $$

$$ C = 3 $$

$$ y(t) = 3\cos(3t) $$

$$ y'(t) = (3\cos(3t))' $$

$$ y'(t) = -9\sin(3t) $$

$$ y'(0) = -9\sin(3(0)) $$

$$ y'(0) = -9\sin(0) $$

$$ y'(0) = -9(0) $$

$$ y'(0) = 0 $$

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

_Solution:_

$$ A =
\left[\begin{array}{rr}
0 & 1 \\
-9 & 0 \\
\end{array}\right]
$$

$$ |A - \lambda I |  =
\begin{vmatrix}
0 - \lambda & 1 \\
-9 & 0 - \lambda  \\
\end{vmatrix} \\
= (-\lambda)(-\lambda) - (1)(-9) \\
= \lambda^2 + 9 \\
\to \lambda^2 = -9 \\
\to \lambda = \pm 3i \\
\to \lambda_1 = 3i, \lambda_2 = -3i
$$

$$ (A - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{rr}
-3i & 1 \\
-9 & -3i \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}1\\3i\end{bmatrix}
$$

$$ (A - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{rr}
3i & 1 \\
-9 & 3i \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}-1\\3i\end{bmatrix}
$$

$$ u(0) = c_1\begin{bmatrix}{}1\\3i\end{bmatrix} + c_2\begin{bmatrix}{}-1\\3i\end{bmatrix} = \begin{bmatrix}{}3\\0\end{bmatrix} $$

$$
c_1 - c_2 = 3 \\
3ic_1 + 3ic_2 = 0 \to 3i(c_1 + c_2) = 0 \to c_1 + c_2 = 0 \\
(c_1 - c_2 = 3) - (c_1 + c_2 = 0) \to -2c_2 = 3 \to c_2 = -\frac{3}{2} \\
c_1 - \left(-\frac{3}{2}\right) = 3 \to c_1 = \frac{3}{2}
$$

$$ u(t) = \frac{3}{2}e^{3it}\begin{bmatrix}{}1\\3i\end{bmatrix} - \frac{3}{2}e^{-3it}\begin{bmatrix}{}-1\\3i\end{bmatrix} $$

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

_Solution:_

$$ 2u_1u_1' + 2u_2u_2' + 2u_3u_3' $$

$$ = 2u_1(cu_2 - bu_3) + 2u_2(au_3 - cu_1) + 2u_3(bu_1 - au_2) $$

$$ = 2u_1cu_2 - 2u_1bu_3 + 2u_2au_3 - 2u_2cu_1 + 2u_3bu_1 - 2u_3au_2 $$

$$ = \cancel{2u_1cu_2} - 2u_1bu_3 + 2u_2au_3 \cancel{- 2u_2cu_1} + 2u_3bu_1 - 2u_3au_2 $$

$$ = \cancel{-2u_1bu_3} + 2u_2au_3 \cancel{+ 2u_3bu_1} - 2u_3au_2 $$

$$ = \cancel{2u_2au_3} \cancel{- 2u_3au_2} $$

$$ = 0 $$

b. _When $A$ is skew-symmetric_, $Q = e^{At}$ is _orthogonal_. Prove
$Q^{\mathbf{T}} = e^{-At}$ from the series for $Q = e^{At}$. Then
$Q^{\mathbf{T}}Q = I$.

_Solution:_

**Proof:**

Suppose $A$ is any skew-symmetric matrix, where $A^{\mathbf{T}} = -A$.

Then, an orthogonal matrix $Q$ can be derived from $A$ via a growth factor:

$$ Q = e^{At} $$

It is to be demonstrated that $Q^{\mathbf{T}} = e^{-At}$.

Consider $Q$ in its expanded form:

$$ Q = e^{At} = I + At + \frac{1}{2!}(At)^2 + \frac{1}{3!}(At)^3 + \cdots $$

Now, transpose $Q$ to express $Q^{\mathbf{T}}$:

$$ Q^{\mathbf{T}} = e^{A^{\mathbf{T}}t} = I^{\mathbf{T}} + A^{\mathbf{T}}t + \frac{1}{2!}(A^{\mathbf{T}}t)^2 + \frac{1}{3!}(A^{\mathbf{T}}t)^3 + \cdots $$

Now, $I^{\mathbf{T}} = I$:

$$ Q^{\mathbf{T}} = e^{A^{\mathbf{T}}t} = I + A^{\mathbf{T}}t + \frac{1}{2!}(A^{\mathbf{T}}t)^2 + \frac{1}{3!}(A^{\mathbf{T}}t)^3 + \cdots $$

By the supposition, $A$ is a skew-symmetric matrix, and thus
$A^{\mathbf{T}} = -A$. Thus, by substitution:

$$ Q^{\mathbf{T}} = e^{-At} = I + (-At) + \frac{1}{2!}(-At)^2 + \frac{1}{3!}(-At)^3 + \cdots $$

This is what was to be demonstrated.

To confirm that $Q^{\mathbf{T}} = e^{-At}$, it is sufficient to show that
$Q^{\mathbf{T}}Q = I$:

$$ Q^{\mathbf{T}}Q = e^{-At}e^{At} = I $$

This follows from the exponential identity.

Q.E.D.

15. A particular solution to $\dfrac{du}{dt} = Au - b$ is $u_p = A^{-1}b$, if
    $A$ is invertible. The usual solutions to $\dfrac{du}{dt} = Au$ give $u_n$.
    Find the complete solution $u = u_p + u_n$:

a. $\dfrac{du}{dt} = u - 4$

From $u - 4$ we can derive $b = 4$ since:

$$ \frac{du}{dt} = Au - b $$

Then $A = [1]$.

Now, find $u_p$:

$$ u_p = A^{-1}b $$

$$ = [1](4) = 4 $$

The general solutions, $u_n$ are:

$$ \frac{du}{dt} = Au_n $$

$$ \frac{du}{dt} = [1]u_n $$

$$ \frac{du}{dt} = u_n $$

this means that $u_n' = u_n$, the only function that returns itself as the
derivative is $e^n$ (multiplied by a constant $c$), so:

$$ \frac{du}{dt} = u_n = ce^t $$

And thus the complete solution is:

$$ u = u_p + u_n = 4 + ce^t $$

b.
$\dfrac{du}{dt} = \left[\begin{array}{cc}1 & 0 \\1 & 1 \\\end{array}\right]u - \begin{bmatrix}{}4\\6\end{bmatrix}$.

Here we see $\dfrac{du}{dt} = Au - b$, so:

$$ b = \begin{bmatrix}{}4\\6\end{bmatrix} $$

$$ A =
\left[\begin{array}{cc}
1 & 0 \\
1 & 1 \\
\end{array}\right]
$$

$$ u_p = A^{-1}b $$

$$
\left[\begin{array}{cc}
A & I \\
\end{array}\right] =
\left[\begin{array}{cc|cc}
1 & 0 & 1 & 0 \\
1 & 1 & 0 & 1 \\
\end{array}\right] \to
\left[\begin{array}{rr|rr}
1 & 0 & 1 & 0 \\
0 & 1 & -1 & 1 \\
\end{array}\right] \to
\left[\begin{array}{rr}
1 & 0 \\
-1 & 1 \\
\end{array}\right] = A^{-1}
$$

$$ u_p =
\left[\begin{array}{rr}
1 & 0 \\
-1 & 1 \\
\end{array}\right]
\begin{bmatrix}{}4\\6\end{bmatrix} =
\begin{bmatrix}{}4\\2\end{bmatrix}
$$

$$ \frac{du}{dt} = Au_n $$

$$ =
\left[\begin{array}{cc}
1 & 0 \\
1 & 1 \\
\end{array}\right]
u_n  =
\begin{bmatrix}{}u_{n1}\\u_{n1} + u_{n2}\end{bmatrix}
$$

$$ u_{n_1}' = u_{n1} \to u_{n1} = ce^t $$

$$ u_{n2}' = u_{n1} + u_{n2} \to $$

$$ u_{n2}' = ce^t + u_{n2} \to $$

From here this requires we took a class on differential equations, so let's just
look at the answer and not learn from here on out:

$$ u_{n2}' - u_{n2} = ce^t $$

$$ e^{-t}(u_{n2}' - u_{n2}) = ce^te^{-t} $$

$$ e^{-t}u_{n2}' - e^{-t}u_{n2} = c $$

This is what is derived from the product rule for $e^{-t}u_{n2}$:

$$ \frac{du}{dt}e^{-t}u_{n2} = c $$

Taking the integral of both sides:

$$ \int{\frac{du}{dt}e^{-t}u_n2\, dt} = \int{c\, dt} $$

$$ e^{-t}u_{n2} = c + dt $$

Now multiply both sides by $e^t$ to find $u_{n2}$:

$$ e^te^{-t}u_{n2} = (c + dt)e^t $$

$$ u_{n2} = (c + dt)e^t $$

$$ u_n = \begin{bmatrix}{}c_1e^t\\(c_2 + dt)e^t\end{bmatrix} $$

The complete solution is:

$$ u = u_p + u_n $$

$$ = \begin{bmatrix}{}4\\2\end{bmatrix} + \begin{bmatrix}{}c_1e^t\\(c_2 + dt)e^t\end{bmatrix} $$

16. If $c$ is not an eigenvalue of $A$, substitute $u = e^{ct}v$ and find a
    particular solution to $\dfrac{du}{dt} = Au - e^{ct}b$. How does it break
    down when $c$ is an eigenvalue of $A$? The "nullspace" of
    $\dfrac{du}{dt} = Au$ contains the usual solutions $e^{\lambda_it}x_i$.

_Solution:_

Omitted.

17. Find a matrix $A$ to illustrate each of the unstable regions in Figure 6.5:

a. $\lambda_1 < 0$ and $\lambda_2 > 0$

$$ \lambda_1 = -1, \lambda_2 = 1 $$

Then:

$$ (\lambda + 1)(\lambda - 1) = 0 $$

$$ \lambda^2 - 1 = 0 $$

Thus:

$$ A =
\left[\begin{array}{cc}
-1 & 0 \\
0 & 1 \\
\end{array}\right]
$$

b. $\lambda_1 > 0$ and $\lambda_2 > 0$

$$ \lambda_1 = 1, \lambda_2 = 1 $$

Then:

$$ (\lambda - 1)(\lambda - 1) = 0 $$

$$ \lambda^2 - 2\lambda + 1 = 0 $$

$$ \to (1 - \lambda)(1 - \lambda) - (0)(0) $$

Thus:

$$ A =
\left[\begin{array}{rr}
1 & 0 \\
0 & 1 \\
\end{array}\right]
$$

c. $\lambda = a \pm ib$ with $a > 0$.

First quadratic (ignore $a$ and $b$ as they are not related to this original
$\lambda$):

$$ x = \frac{-(b) \pm \sqrt{(b)^2 - 4(a)(c)}}{2(a)} $$

$$ a = 1, b = -1  $$

$$ (-1)^2 - 4(1)c = -1 $$

$$ 1 - 4c = -1 $$

$$ 4c = 2 $$

$$ c = \frac{1}{2} $$

$$ \lambda = \frac{-(-1) \pm \sqrt{(-1)^2 - 4(1)\left(\dfrac{1}{2}\right)}}{2(1)} $$

$$ \lambda = \frac{1 \pm i}{2} $$

$$ \lambda = \frac{1}{2} \pm \frac{1}{2}i $$

Now we return to our given formula, to find that:

Thus $a = \dfrac{1}{2}, b = \dfrac{1}{2}$

$$ \lambda_1 = \frac{1}{2} + \frac{1}{2}i $$

$$ \lambda_2 = \frac{1}{2} - \frac{1}{2}i $$

$$ 2\lambda_1 - 1 = i $$

$$ 2\lambda_2 - 1 = -i $$

$$ (2\lambda_1 - 1)^2 = i^2 $$

$$ (2\lambda_2 - 1)^2 = (-i)^2 $$

$$ (2\lambda - 1)^2 = -1 $$

$$ (2\lambda - 1)(2\lambda - 1) = -1 $$

$$ 4\lambda^2 - 4\lambda + 1 = -1 $$

$$ 4\lambda^2 - 4\lambda + 2 = 0 $$

$$ \lambda^2 - \lambda + \frac{1}{2} = 0 $$

$$ \left(\frac{1}{2} - \lambda\right)\left(\frac{1}{2} - \lambda\right) - (1)\left(-\frac{1}{4}\right) = 0 $$

So, our $A$ is:

$$ A =
\left[\begin{array}{rr}
\frac{1}{2} & 1 \\
-\frac{1}{4} & \frac{1}{2} \\
\end{array}\right]
$$

**Questions 18-27 are about the matrix exponential $e^{At}$.

18. Write five terms of the infinite series for $e^{At}$. Take the $t$
    derivative of each term. Show that you have four terms of $Ae^{At}$.
    Conclusion: $e^{At}u_0$ solves $u' = Au$.

_Solution:_

$$ e^{At} = I + At + \frac{1}{2!}(At)^2 + \frac{1}{3!}(At)^3 + \frac{1}{4!}(At)^4 $$

$$ I' = \mathbf{0}  $$

$$ (At)' = A $$

$$ \left(\frac{1}{2!}(At)^2\right)' = \frac{1}{2}(2)AAt = A^2t $$

$$ \left(\frac{1}{3!}(At)^3\right)' = \frac{1}{6}(3)A(At)^2 = \frac{1}{2}A^3t^2 $$

$$ \left(\frac{1}{4!}(At)^4\right)' = \frac{1}{24}(4)A(At)^3 = \frac{1}{6}A^4t^3 $$

$$ (e^{At})' = A + A^2t + \frac{1}{2}A^3t^2 + \frac{1}{6}A^4t^3 $$

$$ (e^{At})' = A(I + At + \frac{1}{2}A^2t^2 + \frac{1}{6}A^3t^3) $$

$$ (e^{At})' = A(I + At + \frac{1}{2}(At)^2 + \frac{1}{6}(At)^3) $$

$$ (e^{At})' = Ae^{At} $$

19. The matrix $B = \left[\begin{array}{rr}0 & -4 \\0 & 0 \\\end{array}\right]$
    has $B^2 = 0$. Find $e^{Bt}$ from a (short) infinite series. Check that the
    derivative of $e^{Bt}$ is $Be^{Bt}$.

Omitted.

20. Starting from $u(0)$ the solution at time $T$ is $e^{AT}u(0)$. Go an
    additional time $t$ to reach $e^{At}e^{AT}u(0)$. This solution at time
    $t + T$ can also be written as ____. Conclusion: $e^{At}$ times $e^{AT}$
    equals ____:

_Solution:_

_This solution at time $t + T$ can also be written as (?):_

$$ t + T = e^{A(t + T)}u(0) $$

_Conclusion: $e^{At}$ times $e^{AT}$ equals (?):_

$$ e^{A(t + T)} $$

21. Write $A = \left[\begin{array}{cc}1 & 4 \\0 & 0 \\\end{array}\right]$ in the
    form $X\Lambda X^{-1}$. Find $e^{At}$ from $Xe^{\Lambda t}X^{-1}$.

_Solution:_

$$ A =
\left[\begin{array}{cc}
1 & 4 \\
0 & 0 \\
\end{array}\right]
$$

$$ |A - \lambda| =
\begin{vmatrix}
1 - \lambda & 4 \\
0 & -\lambda \\
\end{vmatrix} \\
= (1 - \lambda)(-\lambda) - (4)(0) \\
= \lambda^2 - \lambda \\
= \lambda(\lambda - 1) \\
\to \lambda_1 = 0, \lambda_2 = 1
$$

$$ (A - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{cc}
1 & 4 \\
0 & 0 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}-4\\1\end{bmatrix}
$$

$$ (A - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{rr}
0 & 4 \\
0 & -1 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}1\\0\end{bmatrix}
$$

$$ X =
\left[\begin{array}{rr}
-4 & 1 \\
1 & 0 \\
\end{array}\right]
$$

$$
\left[\begin{array}{cc}
X & I \\
\end{array}\right] =
\left[\begin{array}{rr|rr}
-4 & 1 & 1 & 0 \\
1 & 0 & 0 & 1 \\
\end{array}\right] \to
\left[\begin{array}{rr|rr}
1 & -\frac{1}{4} & -\frac{1}{4} & 0 \\
1 & 0 & 0 & 1 \\
\end{array}\right] \to
$$

$$
\left[\begin{array}{rr|rr}
1 & -\frac{1}{4} & -\frac{1}{4} & 0 \\
0 & \frac{1}{4} & \frac{1}{4} & 1 \\
\end{array}\right] \to
\left[\begin{array}{rr|rr}
1 & 0 & 0 & 1 \\
0 & \frac{1}{4} & \frac{1}{4} & 1 \\
\end{array}\right] \to
\left[\begin{array}{rr|rr}
1 & 0 & 0 & 1 \\
0 & 1 & 1 & 4 \\
\end{array}\right] \to
\left[\begin{array}{rr}
0 & 1 \\
1 & 4 \\
\end{array}\right] = X^{-1}
$$

$$ \Lambda =
\left[\begin{array}{cc}
0 & 0 \\
0 & 1 \\
\end{array}\right]
$$

$$ X\Lambda X^{-1} =
\left[\begin{array}{rr}
-4 & 1 \\
1 & 0 \\
\end{array}\right]
\left[\begin{array}{cc}
0 & 0 \\
0 & 1 \\
\end{array}\right]
\left[\begin{array}{rr}
0 & 1 \\
1 & 4 \\
\end{array}\right] =
$$

$$
\left[\begin{array}{cc}
0 & 1 \\
0 & 0 \\
\end{array}\right]
\left[\begin{array}{rr}
0 & 1 \\
1 & 4 \\
\end{array}\right] =
$$

$$
\left[\begin{array}{cc}
1 & 4 \\
0 & 0 \\
\end{array}\right] = A
$$

Find $e^{At}$ from $Xe^{\Lambda t}X^{-1}$:

$$ Xe^{\Lambda t}X^{-1} =
\left[\begin{array}{rr}
-4 & 1 \\
1 & 0 \\
\end{array}\right]
\left[\begin{array}{cc}
1 & 0 \\
0 & e^t \\
\end{array}\right]
\left[\begin{array}{rr}
0 & 1 \\
1 & 4 \\
\end{array}\right] =
$$

$$
\left[\begin{array}{cc}
-4 & e^t \\
1 & 0 \\
\end{array}\right]
\left[\begin{array}{rr}
0 & 1 \\
1 & 4 \\
\end{array}\right] =
$$

$$
\left[\begin{array}{cc}
e^{t} & 4e^{t} - 4 \\
0 & 1 \\
\end{array}\right]
$$

22. If $A^2 = A$ show that the infinite series produces
    $e^{At} = I + (e^t - 1)A$. For
    $A = \left[\begin{array}{cc}1 & 4 \\0 & 0 \\\end{array}\right]$ in Problem
    21 this gives $e^{At} =$ ____.

Omitted.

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

Omitted.

24. Write $A = \left[\begin{array}{cc}1 & 1 \\0 & 3 \\\end{array}\right]$ as
    $X\Lambda X^{-1}$. Multiply $Xe^{\Lambda t}X^{-1}$ to find the matrix
    exponential $e^{At}$. Check $e^{At}$ and the derivative of $e^{At}$ when
    $t = 0$.

Omitted.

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

Omitted.

26. (Recommended) Give two reasons why the matrix exponential $e^{At}$ is never
    singular:

a. Write down its inverse.

Omitted.

b. Why are these eigenvalues nonzero? If $Ax = \lambda x$ then $e^{At}x =$
____$x$.

Omitted.

27. Find a solution $x(t), y(t)$ that gets large as $t \to \infty$. To avoid
    this instability a scientist exchanged the two equations:

$$
\begin{array}{l}
\frac{dx}{dt} = 0x - 4y \\
\frac{dy}{dt} = -2x + 2y
\end{array}
$$

becomes

$$
\begin{array}{l}
\frac{dy}{dt} = -2x + 2y
\frac{dx}{dt} = 0x - 4y \\
\end{array}
$$

Now the matrix $\left[\begin{array}{rr}-2 & 2 \\0 & -4 \\\end{array}\right]$ is
stable. It has negative eigenvalues. How can this be?

Omitted.

---

Page 356

## Problem Set 6.4

1. Which of these matrices $ASB$ will be symmetric with eigenvalues $1$ and
   $-1$?

$$
\left[\begin{array}{cc}
1 & 0 \\
1 & 1 \\
\end{array}\right]
\left[\begin{array}{rr}
1 & \text{\ } \\
\text{\ } & -1 \\
\end{array}\right]
\left[\begin{array}{cc}
1 & 1 \\
0 & 1 \\
\end{array}\right]
$$

$$
\left[\begin{array}{cc}
1 & 0 \\
1 & 1 \\
\end{array}\right]
\left[\begin{array}{rr}
1 & \text{\ } \\
\text{\ } & -1 \\
\end{array}\right]
\left[\begin{array}{rr}
1 & 0 \\
-1 & 1 \\
\end{array}\right]
$$

$$
\left[\begin{array}{rr}
0 & -1 \\
1 & 0 \\
\end{array}\right]
\left[\begin{array}{rr}
1 & \text{\ } \\
\text{\ } & -1 \\
\end{array}\right]
\left[\begin{array}{rr}
0 & 1 \\
-1 & 0 \\
\end{array}\right]
$$

$B = A^{\mathbf{T}}$ doesn't do it. $B = A^{-1}$ doesn't do it. $B =$ ____ $=$
____ will succeed. So $B$ must be an ____ matrix.

_Solution:_

_Which of these matrices $ASB$ will be symmetric with eigenvalues $1$ and
$-1$?:_

The third $ASB$ will be symmetric with eigenvalues $1$ and $-1$.

The first $ASB$ is symmetric ($= ASA^{\mathbf{T}}$), but the eigenvalues are
different from $1$ and $-1$ for $S$.

The second $ASB$ is not symmetric, ($= ASA^{-1}$).

The third is $ASA^{\mathbf{T}} = ASA^{-1}$, which means that this is symmetric
with the same eigenvalues as $S$.

_$B = A^{\mathbf{T}}$ doesn't do it. $B = A^{-1}$ doesn't do it. $B =$ (?) $=$
(?) will succeed. So $B$ must be an (?) matrix:_

$B = A^{\mathbf{T}} = A^{-1}$; orthogonal

2. Suppose $S = S^{\mathbf{T}}$. When is $ASB$ also symmetric with the same
   eigenvalues as $S$?

a. Transpose $ASB$ to see that it stays symmetric when $B =$ ____.

_Solution:_

$$ (ASB)^{\mathbf{T}} = B^{\mathbf{T}}S^{\mathbf{T}}A^{\mathbf{T}} = B^{\mathbf{T}}SA^{\mathbf{T}} $$

For any matrix, $M$ to be symmetric it must be that $M = M^{\mathbf{T}}$, thus
it must be that:

$$ ASB = (ASB)^{\mathbf{T}} $$

$$ ASB = B^{\mathbf{T}}SA^{\mathbf{T}} $$

It can thus be seen that $A = B^{\mathbf{T}}$ for $ASB$ to be symmetric.

b. $ASB$ is similar to $S$ (same eigenvalues) when $B =$ ____.

_Solution:_

$B = A^{-1}$

Put (a) and (b) together. The symmetric matrices similar to $S$ look like
$(\text{\_\_\_})S(\text{\_\_\_}))$.

_Solution:_

It must be that $B = A^{\mathbf{T}} = A^{-1}$.

3. Write $A$ as $S + N$, symmetric matrix $S$ plus skew-symmetric matrix $N$:

$$ A =
\left[\begin{array}{ccc}
1 & 2 & 4 \\
4 & 3 & 0 \\
8 & 6 & 5 \\
\end{array}\right] = S + N
$$

$$ (S^{\mathbf{T}} = S \text{ and } N^{\mathbf{T}} = N) $$

For any square matrix, $S = \dfrac{1}{2}(A + A^{\mathbf{T}})$ and $N =$ ____ add
up to $A$.

_Solution:_

Strang gives us the key formula, so find:

$$ S = \frac{1}{2}(A + A^{\mathbf{T}}) =
\frac{1}{2}
\left(
\left[\begin{array}{ccc}
1 & 2 & 4 \\
4 & 3 & 0 \\
8 & 6 & 5 \\
\end{array}\right] +
\left[\begin{array}{ccc}
1 & 4 & 8 \\
2 & 3 & 6 \\
4 & 0 & 5 \\
\end{array}\right]\right) =
\left[\begin{array}{ccc}
1 & 3 & 6 \\
3 & 3 & 3 \\
6 & 3 & 5 \\
\end{array}\right]
$$

Then to find $N$:

$$ N = A - S =
\left[\begin{array}{ccc}
1 & 2 & 4 \\
4 & 3 & 0 \\
8 & 6 & 5 \\
\end{array}\right] -
\left[\begin{array}{ccc}
1 & 3 & 6 \\
3 & 3 & 3 \\
6 & 3 & 5 \\
\end{array}\right] =
\left[\begin{array}{rrr}
0 & -1 & -2 \\
1 & 0 & -3 \\
2 & 3 & 0 \\
\end{array}\right]
$$

4. If $C$ is symmetric prove that $A^{\mathbf{T}}CA$ is also symmetric.
   (Transpose it.) When $A$ is $6$ by $3$, what are the shapes of $C$ and
   $A^{\mathbf{T}}CA$?

_Solution:_

_If $C$ is symmetric prove that $A^{\mathbf{T}}CA$ is also symmetric:_

**Proof:**

Suppose $A$ is any matrix and $C$ is any symmetric matrix (where by the
definition of a symmetric matrix $C = C^{\mathbf{T}}$).

It is to be demonstrated that $A^{\mathbf{T}}CA$ is also symmetric.

It suffices to show that $A^{\mathbf{T}}CA = (A^{\mathbf{T}}CA)^{\mathbf{T}}$

Taking the right-hand side of this equality, we have:

$$ (A^{\mathbf{T}}CA)^{\mathbf{T}} = A^{\mathbf{T}}C^{\mathbf{T}}A $$

And, by the supposition, $C = C^{\mathbf{T}}$, and thus by substitution:

$$ = A^{\mathbf{T}}CA $$

This is what was to be demonstrated.

Q.E.D.

_When $A$ is $6$ by $3$, what are the shapes of $C$ and $A^{\mathbf{T}}CA$?:_

When $A$ is $6 \times 3$, $A^{\mathbf{T}}$ is $3 \times 6$, this means that for
this multiplication to be possible, $C$ must be $6 \times 6$, and thus
$A^{\mathbf{T}}CA$ is $(3 \times 6)(6 \times 6)(6 \times 3) \to 3 \times 3$.

5. Find the eigenvalues and the unit eigenvectors of

$$ S =
\left[\begin{array}{ccc}
2 & 2 & 2 \\
2 & 0 & 0 \\
2 & 0 & 0 \\
\end{array}\right]
$$

_Solution:_

$$ |S - \lambda I| =
\begin{vmatrix}
2 - \lambda & 2 & 2 \\
2 & -\lambda & 0 \\
2 & 0 & -\lambda \\
\end{vmatrix}
$$

$$ |S - \lambda I| = \\
(2 - \lambda) \cdot (-1)^{1 + 1} \cdot [(-\lambda)(-\lambda) - (0)(0)] + \\
(2) \cdot (-1)^{1 + 2} \cdot [(2)(-\lambda) - (0)(2)] + \\
(2) \cdot (-1)^{1 + 3} \cdot [(2)(0) - (-\lambda)(2)]
$$

$$ |S - \lambda I| = \\
(2 - \lambda) \cdot [(-\lambda)(-\lambda) - (0)(0)] + \\
(2) \cdot (-1)[(2)(-\lambda) - (0)(2)] + \\
(2) \cdot [(2)(0) - (-\lambda)(2)]
$$

$$ |S - \lambda I| = \\
(2 - \lambda) \cdot [\lambda^2] + \\
(2) \cdot (-1)[-2\lambda] + \\
(2) \cdot [2\lambda]
$$

$$ |S - \lambda I| = \\
2\lambda^2 - \lambda^3 +
4\lambda + \\
4\lambda
$$

$$ |S - \lambda I| = \\
2\lambda^2 - \lambda^3 + 8\lambda
$$

Now set equal to $0$ and solve:

$$ 2\lambda^2 - \lambda^3 + 8\lambda = 0 $$

$$ \lambda^3 - 2\lambda^2 - 8\lambda = 0 $$

$$ \lambda(\lambda^2 - 2\lambda - 8) = 0 $$

$$ \lambda(\lambda - 4)(\lambda + 2) = 0 $$

Thus we have:

$$ \lambda_1 = 0, \lambda_2 = -2, \lambda_3 = 4 $$

Now we'll have to find the eigenvectors $x_1, x_2, x_3$ before finding the unit
eigenvectors:

$$ (S - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{ccc}
2 & 2 & 2 \\
2 & 0 & 0 \\
2 & 0 & 0 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\\x_{13}\end{bmatrix} =
\begin{bmatrix}{}0\\0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}0\\-1\\1\end{bmatrix}
$$

$$ (S - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{ccc}
4 & 2 & 2 \\
2 & 2 & 0 \\
2 & 0 & 2 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\\x_{23}\end{bmatrix} =
\begin{bmatrix}{}0\\0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}?\\?\\?\end{bmatrix}
$$

Elimination will help see which to choose for $x_{23}$ and so on:

$$
\left[\begin{array}{ccc}
4 & 2 & 2 \\
2 & 2 & 0 \\
2 & 0 & 2 \\
\end{array}\right] \to
\left[\begin{array}{rrr}
4 & 2 & 2 \\
0 & 1 & -1 \\
2 & 0 & 2 \\
\end{array}\right] \to
\left[\begin{array}{rrr}
4 & 2 & 2 \\
0 & 1 & -1 \\
0 & -1 & 1 \\
\end{array}\right] \to
\left[\begin{array}{rrr}
4 & 2 & 2 \\
0 & 1 & -1 \\
0 & 0 & 0 \\
\end{array}\right]
$$

Thus (choose $x_{23} = 1$):

$$ (S - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{ccc}
4 & 2 & 2 \\
2 & 2 & 0 \\
2 & 0 & 2 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\\x_{23}\end{bmatrix} =
\begin{bmatrix}{}0\\0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}-1\\1\\1\end{bmatrix}
$$

$$ (S - \lambda_3)x_3 = \mathbf{0} \to \\
\left[\begin{array}{rrr}
-2 & 2 & 2 \\
2 & -4 & 0 \\
2 & 0 & -4 \\
\end{array}\right]
\begin{bmatrix}{}x_{31}\\x_{32}\\x_{33}\end{bmatrix} =
\begin{bmatrix}{}0\\0\\0\end{bmatrix} \to
x_3 = \begin{bmatrix}{}?\\?\\?\end{bmatrix}
$$

Again, elimination helps to choose $x_{33}$:

$$
\left[\begin{array}{rrr}
-2 & 2 & 2 \\
2 & -4 & 0 \\
2 & 0 & -4 \\
\end{array}\right] \to
\left[\begin{array}{rrr}
-2 & 2 & 2 \\
0 & -2 & 2 \\
2 & 0 & -4 \\
\end{array}\right] \to
\left[\begin{array}{rrr}
-2 & 2 & 2 \\
0 & -2 & 2 \\
0 & 2 & -2 \\
\end{array}\right] \to
\left[\begin{array}{rrr}
-2 & 2 & 2 \\
0 & -2 & 2 \\
0 & 0 & 0 \\
\end{array}\right]
$$

Thus (choose $x_{33} = 1$):

$$ (S - \lambda_3)x_3 = \mathbf{0} \to \\
\left[\begin{array}{rrr}
-2 & 2 & 2 \\
2 & -4 & 0 \\
2 & 0 & -4 \\
\end{array}\right]
\begin{bmatrix}{}x_{31}\\x_{32}\\x_{33}\end{bmatrix} =
\begin{bmatrix}{}0\\0\\0\end{bmatrix} \to
x_3 = \begin{bmatrix}{}2\\1\\1\end{bmatrix}
$$

Thus our three eigenvectors are:

$$ x_1 = \begin{bmatrix}{}0\\-1\\1\end{bmatrix}, x_2 = \begin{bmatrix}{}-1\\1\\1\end{bmatrix}, x_3 = \begin{bmatrix}{}2\\1\\1\end{bmatrix} $$

Normalizing is relatively straight forward, simply find their euclidean norm
length and then divide each entry by said distance:

$$ \|x_1\| = \sqrt{(0)^2 + (-1)^2 + (1)^2} = \sqrt{2} $$

$$ \|x_2\| = \sqrt{(-1)^2 + (1)^2 + (1)^2} = \sqrt{3} $$

$$ \|x_3\| = \sqrt{(2)^2 + (1)^2 + (1)^2} = \sqrt{6} $$

Thus the three unit eigenvectors, $denoted as $u$'s are:

$$ u_1 = \frac{1}{\sqrt{2}}\begin{bmatrix}{}0\\-1\\1\end{bmatrix}, u_2 = \frac{1}{\sqrt{3}}\begin{bmatrix}{}-1\\1\\1\end{bmatrix}, u_3 = \frac{1}{\sqrt{6}}\begin{bmatrix}{}2\\1\\1\end{bmatrix} $$

6. Find an orthogonal matrix $Q$ that diagonalizes
   $S = \left[\begin{array}{rr}-2 & 6 \\6 & 7 \\\end{array}\right]$. What is
   $\Lambda$?

_Solution:_

$$ |S - \lambda I| =
\begin{vmatrix}
-2 - \lambda & 6 \\
6 & 7 - \lambda \\
\end{vmatrix}  \\
= (-2 - \lambda)(7 - \lambda) - (6)(6) \\
= \lambda^2 - 5\lambda - 14 - 36 \\
= \lambda^2 - 5\lambda - 50 \\
= (\lambda - 10)(\lambda + 5) \\
\to \lambda_1 = -5, \lambda_2 = 10
$$

Thus:

$$ \Lambda =
\left[\begin{array}{rr}
-5 & 0 \\
0 & 10 \\
\end{array}\right]
$$

Now we find the eigenvectors:

$$ (S - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{rr}
3 & 6 \\
6 & 12 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}-2\\1\end{bmatrix}
$$

$$ (S - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{rr}
-12 & 6 \\
6 & -3 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}1\\2\end{bmatrix}
$$

Now, to find $Q$, first find the euclidean norm length of each eigenvector,
divide each eigenvector by that norm to get a unit vector, and those will be the
vectors of $Q$:

$$ \|x_1\| = \sqrt{(-2)^2 + (1)^2} = \sqrt{5} $$

$$ \|x_2\| = \sqrt{(1)^2 + (2)^2} = \sqrt{5} $$

Thankfully the norm distance is all the same $\sqrt{5}$, and thus our $Q$ can be
expressed as:

$$ Q =
\frac{1}{\sqrt{5}}
\left[\begin{array}{rr}
-2 & 1 \\
1 & 2 \\
\end{array}\right]
$$

7. Find an orthogonal matrix $Q$ that diagonalizes this symmetric matrix:

$$ S =
\left[\begin{array}{rrr}
1 & 0 & 2 \\
0 & -1 & -2 \\
2 & -2 & 0 \\
\end{array}\right]
$$

_Solution:_

$$ |S - \lambda I| =
\begin{vmatrix}
1 - \lambda & 0 & 2 \\
0 & -1 - \lambda & -2 \\
2 & -2 & -\lambda \\
\end{vmatrix} = \\
(1 - \lambda) \cdot (-1)^{1 + 1} \cdot [(-1 - \lambda)(-\lambda) - (-2)(-2)] + \\
0 \cdot (-1)^{1 + 2} \cdot [(0)(-\lambda) - (-2)(2)] + \\
2 \cdot (-1)^{1 + 3} \cdot [(0)(-2) - (-1 - \lambda)(2)] = \\
(1 - \lambda) \cdot (1) \cdot [\lambda^2 + \lambda - 4] + \\
2 \cdot (1) \cdot [2\lambda + 2] = \\
(1 - \lambda)(\lambda^2 + \lambda - 4) + \\
4\lambda + 4 = \\
\lambda^2(1 - \lambda) + \lambda(1 - \lambda) - 4(1 - \lambda) + \\
4\lambda + 4 = \\
\lambda^2 - \lambda^3 + \lambda - \lambda^2 - 4 + 4\lambda + \\
4\lambda + 4 = \\
-\lambda^3 + 9\lambda = \\
(-1)\lambda(\lambda^2 - 9) = \\
-\lambda(\lambda + 3)(\lambda - 3) \to \\
\lambda_1 = 0, \lambda_2 = -3, \lambda_3 = 3 \\
$$

Now to find eigenvectors:

$$ (S - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{rrr}
1 & 0 & 2 \\
0 & -1 & -2 \\
2 & -2 & 0 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\\x_{13}\end{bmatrix} =
\begin{bmatrix}{}0\\0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}?\\?\\?\end{bmatrix}
$$

Elimination helps:

$$
\left[\begin{array}{rrr}
1 & 0 & 2 \\
0 & -1 & -2 \\
2 & -2 & 0 \\
\end{array}\right] \to
\left[\begin{array}{rrr}
1 & 0 & 2 \\
0 & -1 & -2 \\
0 & -2 & -4 \\
\end{array}\right] \to
\left[\begin{array}{rrr}
1 & 0 & 2 \\
0 & -1 & -2 \\
0 & 0 & 0 \\
\end{array}\right]
$$

Thus choose $x_{13} = 1$:

$$ (S - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{rrr}
1 & 0 & 2 \\
0 & -1 & -2 \\
2 & -2 & 0 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\\x_{13}\end{bmatrix} =
\begin{bmatrix}{}0\\0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}-2\\-2\\1\end{bmatrix}
$$

$$ (S - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{rrr}
4 & 0 & 2 \\
0 & 2 & -2 \\
2 & -2 & 3 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\\x_{23}\end{bmatrix} =
\begin{bmatrix}{}0\\0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}?\\?\\?\end{bmatrix}
$$

Again, elimination helps:

$$
\left[\begin{array}{rrr}
4 & 0 & 2 \\
0 & 2 & -2 \\
2 & -2 & 3 \\
\end{array}\right] \to
\left[\begin{array}{rrr}
4 & 0 & 2 \\
0 & 2 & -2 \\
0 & -2 & 2 \\
\end{array}\right] \to
\left[\begin{array}{rrr}
4 & 0 & 2 \\
0 & 2 & -2 \\
0 & 0 & 0 \\
\end{array}\right]
$$

Thus choose $x_{23} = 2$:

$$ (S - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{rrr}
4 & 0 & 2 \\
0 & 2 & -2 \\
2 & -2 & 3 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\\x_{23}\end{bmatrix} =
\begin{bmatrix}{}0\\0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}-1\\2\\2\end{bmatrix}
$$

$$ (S - \lambda_3)x_3 = \mathbf{0} \to \\
\left[\begin{array}{rrr}
-2 & 0 & 2 \\
0 & -4 & -2 \\
2 & -2 & -3 \\
\end{array}\right]
\begin{bmatrix}{}x_{31}\\x_{32}\\x_{33}\end{bmatrix} =
\begin{bmatrix}{}0\\0\\0\end{bmatrix} \to
x_3 = \begin{bmatrix}{}?\\?\\?\end{bmatrix}
$$

Again, elimination:

$$
\left[\begin{array}{rrr}
-2 & 0 & 2 \\
0 & -4 & -2 \\
2 & -2 & -3 \\
\end{array}\right] \to
\left[\begin{array}{rrr}
-2 & 0 & 2 \\
0 & -4 & -2 \\
0 & -2 & -1 \\
\end{array}\right] \to
\left[\begin{array}{rrr}
-2 & 0 & 2 \\
0 & -4 & -2 \\
0 & 0 & 0 \\
\end{array}\right]
$$

Thus choose $x_{33} = 2$:

$$ (S - \lambda_3)x_3 = \mathbf{0} \to \\
\left[\begin{array}{rrr}
-2 & 0 & 2 \\
0 & -4 & -2 \\
2 & -2 & -3 \\
\end{array}\right]
\begin{bmatrix}{}x_{31}\\x_{32}\\x_{33}\end{bmatrix} =
\begin{bmatrix}{}0\\0\\0\end{bmatrix} \to
x_3 = \begin{bmatrix}{}2\\-1\\2\end{bmatrix}
$$

$$ x_1 = \begin{bmatrix}{}-2\\-2\\1\end{bmatrix}, x_2 = \begin{bmatrix}{}-1\\2\\2\end{bmatrix}, x_3 = \begin{bmatrix}{}2\\-1\\2\end{bmatrix} $$

To find $Q$, find the $\|x\|$ for each $x$ and then divide to find the $q$
vectors:

$$ \|x_1\| = \sqrt{(-2)^2 + (-2)^2 + (1)^2} = 3 $$

$$ \|x_2\| = \sqrt{(-1)^2 + (2)^2 + (2)^2} = 3 $$

$$ \|x_3\| = \sqrt{(2)^2 + (-1)^2 + (2)^2} = 3 $$

Thus $Q$ is:

$$ Q =
\frac{1}{3}
\left[\begin{array}{rrr}
-2 & -1 & 2 \\
-2 & 2 & -1 \\
1 & 2 & 2 \\
\end{array}\right]
$$

8. Find _all_ orthogonal matrices that diagonalize
   $S = \left[\begin{array}{cc}9 & 12 \\12 & 16 \\\end{array}\right]$.

_Solution:_

$$ |S - \lambda I | =
\begin{vmatrix}
9 - \lambda & 12 \\
12 & 16 - \lambda \\
\end{vmatrix} = \\
(9 - \lambda)(16 - \lambda) - (12)(12) = \\
\lambda^2 - 25\lambda + 144 - 144 = \\
\lambda^2 - 25\lambda = \\
\lambda(\lambda - 25) \to \\
\lambda_1 = 0, \lambda_2 = 25
$$

$$ (S - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{cc}
9 & 12 \\
12 & 16 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}?\\?\end{bmatrix}
$$

Choose $x_{12} = 3$:

$$ x_1 = \begin{bmatrix}{}-4\\3\end{bmatrix} $$

$$ (S - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{cc}
-16 & 12 \\
12 & -9 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}?\\?\end{bmatrix}
$$

Choose $x_{22} = 4$:

$$ x_2 = \begin{bmatrix}{}3\\4\end{bmatrix} $$

$$ \|x_1\| = \sqrt{(-4)^2 + (3)^2} = 5 $$

$$ \|x_2\| = \sqrt{(3)^2 + (4)^2} = 5 $$

$$ Q =
\frac{1}{5}
\left[\begin{array}{rr}
-4 & 3 \\
3 & 4 \\
\end{array}\right]
$$

For all $Q$, we can reverse the columns or reverse the signs of any column.

9.

a. Find a symmetric matrix
$\left[\begin{array}{cc}1 & b \\b & 1 \\\end{array}\right]$ that has a negative
eigenvalue.

_Solution:_

$$ |S - \lambda I| =
\begin{vmatrix}
1 - \lambda & b \\
b & 1 - \lambda
\end{vmatrix} \\
= (1 - \lambda)(1 - \lambda) - (b)(b) \\
= \lambda^2 - 2\lambda + 1 - b^2 \\
$$

Now, consider if $b = 0$, then $\lambda_1, \lambda_2 = 1$. If we choose $b = 1$,
then $\lambda_1 = 0, \lambda_2 = 2$. If we choose $b = 2$, then
$\lambda_1 = 3, \lambda_2 = -1$. Thus a symmetric matrix that has a negative
eigenvalue would be:

$$ S =
\left[\begin{array}{cc}
1 & 2 \\
2 & 1 \\
\end{array}\right]
$$

b. How do you know it must have a negative pivot?

_Solution:_

Consider elimination on the given generic matrix:

$$ S =
\left[\begin{array}{cc}
1 & b \\
b & 1\\
\end{array}\right] \to
\left[\begin{array}{cc}
1 & b \\
0 & 1 - b^2 \\
\end{array}\right]
$$

The pivots $1, 1 - b^2$ must have the same signs as the $\lambda$'s.

c. How do you know it can't have two negative eigenvalues?

_Solution:_

Because the trace is the sum of the diagonals of the square matrix $S$, and
since that is always $1 + 1 = 2$, then $\lambda_1 + \lambda_2 = 2$. This is only
possible if at least one of the two eigenvalues is positive.

10. If $A^3 = 0$ then the eigenvalues of $A$ must be ____. Give an example that
    has $A \neq 0$. But if $A$ is symmetric, diagonalize it to prove that $A$
    must be a zero matrix.

_Solution:_

_If $A^3 = 0$ then the eigenvalues of $A$ must be (?):_

$$ \lambda^3 = 0, \lambda_n = 0 $$

_Give an example that has $A \neq 0$:_

$$ A =
\left[\begin{array}{cc}
0 & 1 \\
0 & 0 \\
\end{array}\right]
$$

Then:

$$ A^2 =
\left[\begin{array}{cc}
0 & 1 \\
0 & 0 \\
\end{array}\right]
\left[\begin{array}{cc}
0 & 1 \\
0 & 0 \\
\end{array}\right] =
\left[\begin{array}{cc}
0 & 0 \\
0 & 0 \\
\end{array}\right]
$$

And then, it follows that $A^3 = \mathbf{0}$.

_But if $A$ is symmetric, diagonalize it to prove that $A$ must be a zero
matrix:_

Diagonalizing a symmetric matrix $A$ is generalized by the following formula:

$$ A = Q\Lambda Q^{\mathbf{T}} $$

As covered in the previous section, whenever we take the power of a symmetric
matrix $A$ to some number $k$, this formula then becomes:

$$ A^k = Q\Lambda^k Q^{\mathbf{T}} $$

Since $A^3 = \mathbf{0}$, it follows then that:

$$ A^3 = Q\Lambda^3 Q^{\mathbf{T}} = \mathbf{0} $$

This is only possible if $\Lambda = \mathbf{0}$.

11. If $\lambda = a + ib$ is an eigenvalue of a real matrix $A$, then its
    conjugate $\overline{\lambda} = a - ib$ is also an eigenvalue. (If
    $Ax = \lambda x$ then also $A\overline{x} = \overline{\lambda}\overline{x}$:
    a conjugate pair $\lambda$ and $\overline{\lambda}$.) Explain why every real
    $3$ by $3$ matrix has at least one real eigenvalue.

_Solution:_

**Proof (by contradiction):**

Suppose $A$ is a $3 \times 3$ matrix with no real eigenvalues.

A contradiction is to be derived to demonstrate that at least one eigenvalue of
$A$ is real.

When finding the eigenvalues via the standard determinant formula, we evaluate:

$$ |A - \lambda I| = 0 $$

Including repeats, this guarantees that we will have $3$ eigenvalues since $A$
is $3 \times 3$.

By the theorem provided in the problem statement, if one eigenvalue of $A$ is
not real, then another eigenvalue of $A$ must be the conjugate of the first
(_i.e._ nonreal eigenvalues come in pairs, one eigenvalue, one conjugate of said
eigenvalue).

Let $\lambda_1 = a + ib, \lambda_2 = a - ib$ (where $a, b \in \R, b \neq 0$).
Since $A$ has no real eigenvalues, it follows that $\lambda_3$ is not real, and
thus $\lambda_3 = c - id$ (with $c, d \in \R, d \neq 0$). By the provided
theorem, however, there must exist a conjugate pair to $\lambda_3$, but since
$A$ is $3 \times 3$, there can be no such conjugate pair to $\lambda_3$. It
follows that $\lambda_3$ is real, which is a contradiction.

Since a contradiction to the supposition has been derived, it can be concluded
that at least one eigenvalue of $A$ is real.

Q.E.D.

12. Here is a quick "proof" that the eigenvalues of every real matrix $A$ are
    real:

**False proof**

$$ Ax = \lambda x $$

gives

$$ x^{\mathbf{T}}Ax = \lambda x^{\mathbf{T}}x $$

so

$$ \lambda = \frac{x^{\mathbf{T}}Ax}{x^{\mathbf{T}}x} = \frac{\text{real}}{\text{real}} $$

Find the flaw in this reasoning - a hidden assumption that is not justified. You
could test those steps on the $90\degree$ rotation matrix
$\left[\begin{array}{cc}0 & -1 \\1 & 0 \\\end{array}\right]$ with $\lambda = i$
and $x = (i, 1)$.

_Solution:_

**Disproof (by counterexample):**

Consider the following matrix $A$:

$$ A =
\left[\begin{array}{rr}
0 & -1 \\
1 & 0 \\
\end{array}\right]
$$

Finding the eigenvalues of $A$ yields:

$$ |A - \lambda I | =
\begin{vmatrix}
-\lambda & -1 \\
1 & -\lambda \\
\end{vmatrix} \\
= (-\lambda)(-\lambda) - (-1)(1) \\
= \lambda^2 + 1 \\
\to \lambda^2 = -1 \\
\to \lambda = \pm i
$$

Finding the eigenvectors follows:

$$ (A - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{rr}
-i & -1 \\
1 & -i \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}i\\1\end{bmatrix}
$$

$$ (A - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{rr}
i & -1 \\
1 & i \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}-i\\1\end{bmatrix}
$$

If we then consider the problem statement's claim that:

$$ \lambda = \frac{x^{\mathbf{T}}Ax}{x^{\mathbf{T}}x} = \frac{\text{real}}{\text{real}} $$

And investigate that:

$$ x_1^{\mathbf{T}} =
\left[\begin{array}{cc}
i & 1 \\
\end{array}\right]
\begin{bmatrix}{}i\\1\end{bmatrix} = i^2 + 1 = -1 + 1 = 0
$$

We cannot divide by $0$, and thus $\lambda = \text{undefined}$.

This counterexample disproves the provided false proof.

Q.E.D.

13. Write $S$ and $B$ in the form
    $\lambda_1x_1x_1^{\mathbf{T}} + \lambda_2x_2x_2^{\mathbf{T}}$ of the special
    theorem $Q\Lambda Q^{\mathbf{T}}$:

$$ S =
\left[\begin{array}{cc}
3 & 1 \\
1 & 3 \\
\end{array}\right]
$$

$$ B =
\left[\begin{array}{cc}
9 & 12 \\
12 & 16 \\
\end{array}\right]
$$

(keep $\|x_1\| = \|x_2\| = 1$).

_Solution:_

_For $S$:_

$$ |S - \lambda I| =
\begin{vmatrix}
3 - \lambda & 1 \\
1 & 3 - \lambda \\
\end{vmatrix} \\
= (3 - \lambda)(3 - \lambda) - (1)(1) \\
= \lambda^2 - 6\lambda + 9 - 1 \\
= \lambda^2 - 6\lambda + 8 \\
= (\lambda - 4)(\lambda - 2) \\
\to \lambda_1 = 2, \lambda_2 = 4
$$

$$ (S - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{cc}
1 & 1 \\
1 & 1 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}-1\\1\end{bmatrix}
$$

$$ (S - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{cc}
-1 & 1 \\
1 & -1 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}1\\1\end{bmatrix}
$$

Since $\|x_1\| = \|x_2\| = 1$, multiply both by $\dfrac{1}{\sqrt{2}}$:

$$
x_1 = \frac{1}{\sqrt{2}}\begin{bmatrix}{}-1\\1\end{bmatrix}
$$

$$
x_2 = \frac{1}{\sqrt{2}}\begin{bmatrix}{}1\\1\end{bmatrix}
$$

Now we can write these in the provided form:

$$ S = \lambda_1x_1x_1^{\mathbf{T}} + \lambda_2x_2x_2^{\mathbf{T}} $$

$$ S =
2\frac{1}{\sqrt{2}}\frac{1}{\sqrt{2}}\begin{bmatrix}{}-1\\1\end{bmatrix}
\left[\begin{array}{cc}
-1 & 1 \\
\end{array}\right] +
4\frac{1}{\sqrt{2}}\frac{1}{\sqrt{2}}\begin{bmatrix}{}1\\1\end{bmatrix}
\left[\begin{array}{cc}
1 & 1 \\
\end{array}\right]
$$

$$ S =
\begin{bmatrix}{}-1\\1\end{bmatrix}
\left[\begin{array}{cc}
-1 & 1 \\
\end{array}\right] +
2\begin{bmatrix}{}1\\1\end{bmatrix}
\left[\begin{array}{cc}
1 & 1 \\
\end{array}\right]
$$

_For $B$:_

$$ |B - \lambda I| =
\begin{vmatrix}
9 - \lambda & 12 \\
12 & 16 - \lambda \\
\end{vmatrix} \\
= (9 - \lambda)(16 - \lambda) - (12)(12) \\
= \lambda^2 - 25\lambda + 144 - 144 \\
= \lambda^2 - 25\lambda \\
= \lambda(\lambda - 25) \\
\to \lambda_1 = 0, \lambda_2 = 25
$$

$$ (B - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{cc}
9 & 12 \\
12 & 16 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}-\frac{4}{5}\\\frac{3}{5}\end{bmatrix}
$$

$$ (B - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{cc}
-16 & 12 \\
12 & -9 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}\frac{3}{5}\\\frac{4}{5}\end{bmatrix}
$$

$$ B = \lambda_1x_1x_1^{\mathbf{T}} + \lambda_2x_2x_2^{\mathbf{T}} $$

$$ B = 25 \cdot \frac{1}{5} \cdot \frac{1}{5} \begin{bmatrix}{}3\\4\end{bmatrix}
\left[\begin{array}{cc}
3 & 4 \\
\end{array}\right]
$$

$$ B = \begin{bmatrix}{}3\\4\end{bmatrix}
\left[\begin{array}{cc}
3 & 4 \\
\end{array}\right]
$$

14. Every $2$ by $2$ symmetric matrix is
    $\lambda_1x_1x_1^{\mathbf{T}} + \lambda_2x_2x_2^{\mathbf{T}} = \lambda_1P_1 + \lambda_2P_2$
    . Explain $P_1 + P_2 = x_1x_1^{\mathbf{T}} + x_2x_2^{\mathbf{T}} = I$ from
    columns times rows of $Q$. Why is $P_1P_2 = 0$?

_Solution:_

Suppose $A$ is a $2 \times 2$ symmetric matrix, then $A$ can be expressed as the
summation of outer products of its eigenvalues multiplied by its unit
eigenvectors multiplied by its unit eigenvectors transposed:

$$ \lambda_1x_1x_1^{\mathbf{T}} + \lambda_2x_2x_2^{\mathbf{T}} $$

Each $x_n$ is a column in an orthogonal matrix $Q$ (since each $x_n$ is a _unit_
eigenvector and each $x_n$ is orthogonal to every other $x$):

$$ Q =
\left[\begin{array}{cc}
x_1 & x_2 \\
\end{array}\right]
$$

If we find $QQ^{\mathbf{T}}$:

$$ QQ^{\mathbf{T}} =
\left[\begin{array}{cc}
x_1 & x_2 \\
\end{array}\right]
\begin{bmatrix}{}x_1^{\mathbf{T}}\\x_2^{\mathbf{T}}\end{bmatrix} =
x_1x_1^{\mathbf{T}} + x_2x_2^{\mathbf{T}}
$$

It follows that this equals $I$ because $Q^{-1} = Q^{\mathbf{T}}$ (by definition
of an orthogonal matrix), and thus $QQ^{\mathbf{T}} = QQ^{-1} = I$ (by the
definition of multiplication of a matrix by its inverse).

Now, as to why $P_1P_2 = 0$, consider by substitution:

$$ P_1P_2 = x_1x_1^{\mathbf{T}}x_2x_2^{\mathbf{T}} $$

This middle term (in parentheses):

$$ = x_1(x_1^{\mathbf{T}}x_2)x_2^{\mathbf{T}} $$

Is $0$ since $x_1 \perp x_2$.

15. What are the eigenvalues of
    $A = \left[\begin{array}{rr}0 & b \\-b & 0 \\\end{array}\right]$? Create a
    $4$ by $4$ antisymmetric matrix ($A^{\mathbf{T}} = -A$) and verify that all
    its eigenvalues are imaginary.

_Solution:_

_What are the eigenvalues of
$A = \left[\begin{array}{cc}0 & b \\-b & 0 \\\end{array}\right]$?:_

$$ |A - \lambda I| =
\begin{vmatrix}
-\lambda & b \\
-b & -\lambda \\
\end{vmatrix} \\
= (-\lambda)(-\lambda) - (b)(-b) \\
= \lambda^2 + b^2 \\
\to \lambda^2 = -b^2 \\
\to \lambda = \pm ib
$$

_Create a $4$ by $4$ antisymmetric matrix ($A^{\mathbf{T}} = -A$):_

Consider $A^{\mathbf{T}}$ as given:

$$ A^{\mathbf{T}} =
\left[\begin{array}{rr}
0 & -b \\
b & 0 \\
\end{array}\right]
$$

Now consider $-A$ :

$$ -A =
\left[\begin{array}{rr}
0 & -b \\
b & 0 \\
\end{array}\right]
$$

Now if we express this as a $4 \times 4$ matrix:

$$
\left[\begin{array}{cccc}
0 & -b & 0 & 0 \\
b & 0 & 0 & 0 \\
0 & 0 & 0 & -b \\
0 & 0 & b & 0 \\
\end{array}\right]
$$

Notice that this is still a skew-symmetric matrix, essentially just placing $A$
above and below the $0$ diagonal.

_Verify that all its eigenvalues are imaginary:_

The eigenvalues of this $4 \times 4$ matrix is the same as the original $A$,
just repeated, and thus the eigenvalues of this matrix are also imaginary.

16. (Recommended) This matrix $M$ is antisymmetric and also ____. Then all its
    eigenvalues are pure imaginary and they also have $|\lambda| = 1$.
    ($\|Mx\| = \|x\|$ for every $x$ so $\|\lambda x\| = \|x\|$ for
    eigenvectors.) Find all four eigenvalues from the trace of $M$:

$$ M =
\frac{1}{\sqrt{3}}
\left[\begin{array}{rrrr}
0 & 1 & 1 & 1 \\
-1 & 0 & -1 & 1 \\
-1 & 1 & 0 & -1 \\
-1 & -1 & 1 & 0 \\
\end{array}\right]
$$

can only have eigenvalues $i$ or $-i$.

_Solution:_

orthogonal

17. Show that this $A$ (**symmetric but complex**) has only one line of
    eigenvectors:

$$ A =
\left[\begin{array}{rr}
i & 1 \\
1 & -i \\
\end{array}\right]
$$

is not even diagonalizable: eigenvalues $\lambda = 0, 0$.

$A^{\mathbf{T}} = A$ is not such a special property for complex matrices. The
good property is $\overline{A^{\mathbf{T}}} = A$ (Section 9.2). Then all
$\lambda$'s are real and the eigenvectors are orthogonal.

_Solution:_

Here, Strang is asking us to show that the eigenvectors are dependent.

Let's evaluate the eigenvalues and then eigenvectors:

$$ |A - \lambda I | =
\begin{vmatrix}
i - \lambda & 1 \\
1 & -i - \lambda \\
\end{vmatrix} \\
= (i - \lambda)(-i - \lambda) - (1)(1) \\
= \lambda^2 - i^2 - 1 \\
= \lambda^2 - (-1) - 1 \\
= \lambda^2 \\
\to \lambda_1 = 0, \lambda_2 = 0 \\
$$

$$ (A - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{rr}
i & 1 \\
1 & -i \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}i\\1\end{bmatrix}
$$

$$ (A - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{rr}
i & 1 \\
1 & -i \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}-i\\-1\end{bmatrix} = -x_1
$$

Since A has rank $1$, $Ax = 0$ has only one independent solution, so every
eigenvector is a multiple of $(i, 1)$.

18. Even if $A$ is rectangular, the block matrix
    $S = \left[\begin{array}{cc}0 & A \\A^{\mathbf{T}} & 0\end{array}\right]$ is
    symmetric:

$$ Sx = \lambda x \text{ is }
\left[\begin{array}{cc}
0 & A \\
A^{\mathbf{T}} & 0 \
\end{array}\right]
\begin{bmatrix}{}y\\z\end{bmatrix} =
\lambda
\begin{bmatrix}{}y\\z\end{bmatrix}
$$

which is

$$
Az = \lambda y \\
A^{\mathbf{T}}y = \lambda z
$$

a. Show that $-\lambda$ is also an eigenvalue, with the eigenvector $(y, -z)$.

_Solution:_

To find if $\lambda$ is an eigenvalue of $S$, it is satisfactory to demonstrate
the following equality:

$$ Sx = \lambda x $$

Thus it is suitable to demonstrate:

$$ Sx = -\lambda x $$

We are given the eigenvector $(y, -z)$, thus we are to demonstrate that:

$$ S\begin{bmatrix}{}y\\-z\end{bmatrix} = -\lambda\begin{bmatrix}{}y\\-z\end{bmatrix} $$

Now, substitute in the block matrix of $S$:

$$
\left[\begin{array}{cc}
0 & A \\
A^{\mathbf{T}} & 0 \\
\end{array}\right]
\begin{bmatrix}{}y\\-z\end{bmatrix} =
-\lambda
\begin{bmatrix}{}y\\-z\end{bmatrix}
$$

Now, evaluate the left-hand side:

$$
\left[\begin{array}{cc}
0 & A \\
A^{\mathbf{T}} & 0 \\
\end{array}\right]
\begin{bmatrix}{}y\\-z\end{bmatrix} =
\begin{bmatrix}{}-Az\\A^{\mathbf{T}}y\end{bmatrix}
$$

Now, by substitution from the given problem statement:

$$ = \begin{bmatrix}{}-\lambda y\\\lambda z\end{bmatrix} $$

Factoring out $-\lambda$ yields:

$$ = -\lambda\begin{bmatrix}{}y\\-z\end{bmatrix} $$

Which is what was to be demonstrated.

b. Show that $A^{\mathbf{T}}Az = \lambda^2z$, so that $\lambda^2$ is an
eigenvalue of $A^{\mathbf{T}}A$.

_Solution:_

By substitution:

$$ A^{\mathbf{T}}Az $$

$$ = A^{\mathbf{T}}\lambda y $$

$$ = \lambda A^{\mathbf{T}}y $$

And by substitution again:

$$ = \lambda \lambda z $$

$$ = \lambda^2z $$

c. If $A = I$ ($2$ by $2$) find all four eigenvalues and eigenvectors of $S$.

_Solution:_

This would make $S$:

$$ S =
\left[\begin{array}{cccc}
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 \\
1 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 \\
\end{array}\right]
$$

And we could find our $\lambda$'s as:

$$ |S - \lambda I | =
\begin{vmatrix}
-\lambda & 0 & 1 & 0 \\
0 & -\lambda & 0 & 1 \\
1 & 0 & -\lambda & 0 \\
0 & 1 & 0 & -\lambda \\
\end{vmatrix} = \\
(-\lambda) \cdot (-1)^{1 + 1} \cdot
\begin{vmatrix}
-\lambda & 0 & 1 \\
0 & -\lambda & 0 \\
1 & 0 & -\lambda \\
\end{vmatrix} + \\
(1) \cdot (-1)^{1 + 3} \cdot
\begin{vmatrix}
0 & -\lambda & 1 \\
1 & 0 & 0 \\
0 & 1 & -\lambda \\
\end{vmatrix}
$$

This requires more in depth to find the inner determinants:

$$
\begin{vmatrix}
-\lambda & 0 & 1 \\
0 & -\lambda & 0 \\
1 & 0 & -\lambda \\
\end{vmatrix} = \\
(-\lambda) \cdot (-1)^{1 + 1} \cdot [(-\lambda)(-\lambda) - (0)(0)] + \\
(1) \cdot (-1)^{1 + 3} \cdot [(0)(0) - (-\lambda)(1)] = \\
-\lambda \cdot \lambda^2 + \\
\lambda = \\
-\lambda^3 + \lambda
$$

$$
\begin{vmatrix}
0 & -\lambda & 1 \\
1 & 0 & 0 \\
0 & 1 & -\lambda \\
\end{vmatrix} = \\
(-\lambda) \cdot (-1)^{1 + 2} \cdot [(1)(-\lambda) - (0)(0)] + \\
(1) \cdot (-1)^{1 + 3} \cdot [(1)(1) - (0)(0)] = \\
\lambda \cdot (-\lambda) + \\
1 = \\
-\lambda^2 + 1
$$

Pulling this all back together is:

$$ |S - \lambda I | =
\begin{vmatrix}
-\lambda & 0 & 1 & 0 \\
0 & -\lambda & 0 & 1 \\
1 & 0 & -\lambda & 0 \\
0 & 1 & 0 & -\lambda \\
\end{vmatrix} = \\
(-\lambda) \cdot (-1)^{1 + 1} \cdot (-\lambda^3 + \lambda) + \\
(1) \cdot (-1)^{1 + 3} \cdot (-\lambda^2 + 1) = \\
(\lambda^4 - \lambda^2) + (-\lambda^2 + 1) = \\
\lambda^4 - 2\lambda^2 + 1 \\
= (\lambda^2 - 1)(\lambda^2 - 1) \\
= (\lambda + 1)(\lambda - 1)(\lambda + 1)(\lambda - 1) \\
\to \lambda_1 = -1, \lambda_2 = 1, \lambda_3 = -1, \lambda_4 = 1
$$

Now to find the eigenvectors:

$$ (S - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{cccc}
1 & 0 & 1 & 0 \\
0 & 1 & 0 & 1 \\
1 & 0 & 1 & 0 \\
0 & 1 & 0 & 1 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\\x_{13}\\x_{14}\end{bmatrix} =
\begin{bmatrix}{}0\\0\\0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}-1\\0\\1\\0\end{bmatrix}
$$

$$ (S - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{rrrr}
-1 & 0 & 1 & 0 \\
0 & -1 & 0 & 1 \\
1 & 0 & -1 & 0 \\
0 & 1 & 0 & -1 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\\x_{23}\\x_{24}\end{bmatrix} =
\begin{bmatrix}{}0\\0\\0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}1\\0\\1\\0\end{bmatrix}
$$

$$ (S - \lambda_3)x_3 = \mathbf{0} \to \\
\left[\begin{array}{cccc}
1 & 0 & 1 & 0 \\
0 & 1 & 0 & 1 \\
1 & 0 & 1 & 0 \\
0 & 1 & 0 & 1 \\
\end{array}\right]
\begin{bmatrix}{}x_{31}\\x_{32}\\x_{33}\\x_{34}\end{bmatrix} =
\begin{bmatrix}{}0\\0\\0\\0\end{bmatrix} \to
x_3 = \begin{bmatrix}{}0\\-1\\0\\1\end{bmatrix}
$$

$$ (S - \lambda_4)x_4 = \mathbf{0} \to \\
\left[\begin{array}{rrrr}
-1 & 0 & 1 & 0 \\
0 & -1 & 0 & 1 \\
1 & 0 & -1 & 0 \\
0 & 1 & 0 & -1 \\
\end{array}\right]
\begin{bmatrix}{}x_{41}\\x_{42}\\x_{43}\\x_{44}\end{bmatrix} =
\begin{bmatrix}{}0\\0\\0\\0\end{bmatrix} \to
x_4 = \begin{bmatrix}{}0\\1\\0\\1\end{bmatrix}
$$

19. If $A = \begin{bmatrix}{}1\\1\end{bmatrix}$ in Problem 18, find all three
    eigenvalues and eigenvectors of $S$.

_Solution:_

$S$ becomes:

$$ S =
\left[\begin{array}{ccc}
0 & 0 & 1 \\
0 & 0 & 1 \\
1 & 1 & 0 \\
\end{array}\right]
$$

Find the eigenvalues:

$$ |S - \lambda I| =
\begin{vmatrix}
-\lambda & 0 & 1 \\
0 & -\lambda & 1 \\
1 & 1 & -\lambda \\
\end{vmatrix} = \\
(-\lambda) \cdot (-1)^{1 + 1} \cdot [(-\lambda)(-\lambda) - (1)(1)] + \\
(1) \cdot (-1)^{1 + 3} \cdot [(0)(1) - (-\lambda)(1)] = \\
(-\lambda)[\lambda^2 - 1] + \\
\lambda = \\
-\lambda^3 + \lambda + \lambda = \\
-\lambda^3 + 2\lambda = \\
-\lambda(\lambda^2 - 2) \to \\
\lambda_1 = 0, \lambda_2 = \sqrt{2}, \lambda_3 = -\sqrt{2}
$$

Now for the eigenvectors:

$$ (S - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{ccc}
0 & 0 & 1 \\
0 & 0 & 1 \\
1 & 1 & 0 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\\x_{13}\end{bmatrix} =
\begin{bmatrix}{}0\\0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}-1\\1\\0\end{bmatrix}
$$

$$ (S - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{ccc}
-\sqrt{2} & 0 & 1 \\
0 & -\sqrt{2}  & 1 \\
1 & 1 & -\sqrt{2} \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\\x_{23}\end{bmatrix} =
\begin{bmatrix}{}0\\0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}1\\1\\\sqrt{2}\end{bmatrix}
$$

$$ (S - \lambda_3)x_3 = \mathbf{0} \to \\
\left[\begin{array}{ccc}
\sqrt{2} & 0 & 1 \\
0 & \sqrt{2}  & 1 \\
1 & 1 & \sqrt{2} \\
\end{array}\right]
\begin{bmatrix}{}x_{31}\\x_{32}\\x_{33}\end{bmatrix} =
\begin{bmatrix}{}0\\0\\0\end{bmatrix} \to
x_3 = \begin{bmatrix}{}1\\1\\-\sqrt{2}\end{bmatrix}
$$

20. _Another proof that eigenvectors are perpendicular when
    $S = S^{\mathbf{T}}$_. Two steps:

(1.) Suppose $Sx = \lambda x$ and $Sy = 0y$ and $\lambda \neq 0$. Then $y$ is in
the nullspace and $x$ is in the column space. They are perpendicular because
____. Go carefully - why are these subspaces orthogonal?

_Solution:_

Recall that for the standard $A$, $C(A) \perp N(A^{\mathbf{T}})$, and
$C(A^{\mathbf{T}}) \perp N(A)$.

For this problem, $y \in N(S)$ and $x \in C(S)$.

Now, since $S$ is symmetric, this means that $S = S^{\mathbf{T}}$, thus by
substitution:

$$ y \in N(S^{\mathbf{T}}) $$

By the orthogonal properties of the four fundamental subspaces, it follows that
since $N(S^{\mathbf{T}}) \perp C(S)$, that $y \perp x$.

(2.) If $Sy = \beta y$, apply that argument to $S - \beta I$. One eigenvalue of
$S - \beta I$ moves to zero. The eigenvectors $x, y$ stay the same - so they are
perpendicular.

_Solution:_

Consider $(S - \beta I)y$:

$$ (S - \beta I)y = (Sy) - \beta y $$

Then, by substitution from the problem statement:

$$ = (\beta y) - \beta y = \mathbf{0} $$

This indicates that $y \in N(S - \beta I)$

Now consider $(S - \beta I)x$:

$$ (S - \beta I)x = (Sx) - \beta x $$

From part (1), we know that $Sx = \lambda x$, so by substitution:

$$ = \lambda x - \beta x $$

Now factor out $x$:

$$ = x(\lambda - \beta) $$

As long as $\lambda \neq \beta$, this indicates that $x \in C(S - \beta I)$.

Now, consider that
$(S - \beta I)^{\mathbf{T}} = S^{\mathbf{T}} - \beta I^{\mathbf{T}} = S - \beta I$,
and thus $y \perp x$ .

21. Find the eigenvector matrices $Q$ for $S$ and $X$ for $B$. Show that $X$
    doesn't collapse at $d = 1$, even though $\lambda = 1$ is repeated. Are
    those eigenvectors perpendicular?

$$ S =
\left[\begin{array}{ccc}
0 & d & 0 \\
d & 0 & 0 \\
0 & 0 & 1 \\
\end{array}\right]
$$

$$ B =
\left[\begin{array}{rrr}
-d & 0 & 1 \\
0 & 1 & 0 \\
0 & 0 & d \\
\end{array}\right]
$$

have $\lambda = 1, d, -d$.

_Solution:_

_$Q$ for $S$:_

We are given $\lambda = 1, d, -d$, so:

$$ (S - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{rrr}
-1 & d & 0 \\
d & -1  & 0 \\
0 & 0 & 0 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\\x_{13}\end{bmatrix} =
\begin{bmatrix}{}0\\0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}0\\0\\1\end{bmatrix}
$$

$$ (S - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{rrr}
-d & d & 0 \\
d & -d  & 0 \\
0 & 0 & 1 - d \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\\x_{23}\end{bmatrix} =
\begin{bmatrix}{}0\\0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}1\\1\\0\end{bmatrix}
$$

$$ (S - \lambda_3)x_3 = \mathbf{0} \to \\
\left[\begin{array}{rrr}
d & d & 0 \\
d & d  & 0 \\
0 & 0 & 1 + d \\
\end{array}\right]
\begin{bmatrix}{}x_{31}\\x_{32}\\x_{33}\end{bmatrix} =
\begin{bmatrix}{}0\\0\\0\end{bmatrix} \to
x_3 = \begin{bmatrix}{}1\\-1\\0\end{bmatrix}
$$

Strang just finds $X$ here, so this is $X$:

$$ X =
\left[\begin{array}{rrr}
0 & 1 & 1 \\
0 & 1 & -1 \\
1 & 0 & 0 \\
\end{array}\right]
$$

_$X$ for $B$:_

$$ (B - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{rrr}
-d - 1 & 0 & 1 \\
0 & 0  & 0 \\
0 & 0 & d - 1 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\\x_{13}\end{bmatrix} =
\begin{bmatrix}{}0\\0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}0\\1\\0\end{bmatrix}
$$

$$ (B - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{rrr}
-2d & 0 & 1 \\
0 & 1 - d & 0 \\
0 & 0 & 0 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\\x_{23}\end{bmatrix} =
\begin{bmatrix}{}0\\0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}1\\0\\2d\end{bmatrix}
$$

$$ (B - \lambda_3)x_3 = \mathbf{0} \to \\
\left[\begin{array}{rrr}
0 & 0 & 1 \\
0 & 1 + d  & 0 \\
0 & 0 & 2d \\
\end{array}\right]
\begin{bmatrix}{}x_{31}\\x_{32}\\x_{33}\end{bmatrix} =
\begin{bmatrix}{}0\\0\\0\end{bmatrix} \to
x_3 = \begin{bmatrix}{}1\\0\\0\end{bmatrix}
$$

_Show that $X$ doesn't collapse at $d = 1$, even though $\lambda = 1$ is
repeated:_

Omitted.

_Are those eigenvectors perpendicular?:_

Omitted.

22. Write a $2$ by $2$ _complex_ matrix with $\overline{S^{\mathbf{T}}} = S$ (a
    "Hermitian matrix"). Find $\lambda_1$ and $\lambda_2$ for your complex
    matrix. Check that $\overline{x_1^{\mathbf{T}}}x_2 = 0$ (this is complex
    orthogonality).

Omitted.

23. _True_ (with reason) _or false_ (with example).

a. A matrix with real eigenvalues and $n$ real eigenvectors is symmetric.

False.

$$ A =
\left[\begin{array}{cc}
1 & 2 \\
0 & 1 \\
\end{array}\right]
$$

b. A matrix with real eigenvalues and $n$ orthonormal eigenvectors is symmetric.

True, $A^{\mathbf{T}} = Q\Lambda Q^{\mathbf{T}} = A$

c. The inverse of an invertible symmetric matrix is symmetric.

True, $S^{-1} = Q\Lambda^{-1}Q^{\mathbf{T}}$

d. The eigenvector matrix $Q$ of a symmetric matrix is symmetric.

False.

24. (A paradox for instructors) If $AA^{\mathbf{T}} = A^{\mathbf{T}}A$ then $A$
    and $A^{\mathbf{T}}$ share the same eigenvectors (true). $A$ and
    $A^{\mathbf{T}}$ always share the same eigenvalues. Find the flaw in this
    conclusion: $A$ and $A^{\mathbf{T}}$ must have the same $X$ and same
    $\Lambda$. Therefore $A$ equals $A^{\mathbf{T}}$.

_Solution:_

Recall that when one evaluates for eigenvalues that one can assign the
eigenvalues _in any order_. This order determines the order of the columns in
the eigenvalue matrix $\Lambda$ as well as the order of the columns in the
eigenvector matrix $X$.

It is due to this inconsistency of ordering that while $A$ and $A^{\mathbf{T}}$
can have the same eigenvalues, $\lambda$'s, and the same eigenvectors, $x$'s,
this does not necessarily mean that they have the same eigenvalue matrix
$\Lambda$ and same eigenvector matrix $X$.

25. (Recommended) Which of these classes of matrices do $A$ and $B$ belong to:
    Invertible, orthogonal, projection, permutation, diagonalizable, Markov?

$$ A =
\left[\begin{array}{ccc}
0 & 0 & 1 \\
0 & 1 & 0 \\
1 & 0 & 0 \\
\end{array}\right]
$$

$$ B =
\frac{1}{3}
\left[\begin{array}{ccc}
1 & 1 & 1 \\
1 & 1 & 1 \\
1 & 1 & 1 \\
\end{array}\right]
$$

Which of these factorizations are possible for $A$ and $B$:
$LU, QR, X\Lambda X^{-1}, Q\Lambda Q^{\mathbf{T}}$?

_Solution:_

_Which of these classes of matrices do $A$ and $B$ belong to: Invertible,
orthogonal, projection, permutation, diagonalizable, Markov?:_

$A$ belongs to invertible, orthogonal, permutation, diagonalizable, Markov.

$B$ is projection, diagonalizable, Markov.

_Which of these factorizations are possible for $A$ and $B$:
$LU, QR, X\Lambda X^{-1}, Q\Lambda Q^{\mathbf{T}}$?:_

For $A$, the following factorizations are possible: $QR$, $X \Lambda X^{-1}$,
$Q\Lambda Q^{\mathbf{T}}$.

For $B$, the following factorizations are possible: $X \Lambda X^{-1}$ and
$Q\Lambda Q^{\mathbf{T}}$.

26. What number $b$ in
    $A = \left[\begin{array}{cc}2 & b \\1 & 0 \\\end{array}\right]$ makes
    $A = Q\Lambda Q^{\mathbf{T}}$ possible? What number will make it impossible
    to diagonalize $A$? What number makes $A$ singular?

_Solution:_

_What number $b$ in
$A = \left[\begin{array}{cc}2 & b \\1 & 0 \\\end{array}\right]$ makes
$A = Q\Lambda Q^{\mathbf{T}}$ possible?:_

It is only possible if $A$ is symmetric, so $A = A^{\mathbf{T}}$ must hold, and
the only value for $b$ is $b = 1$.

_What number will make it impossible to diagonalize $A$?:_

It is not possible to diagonalize $A$ if their are repeated eigenvalues _and_
repeated eigenvectors. If $b = -1$, then evaluating for $|A - \lambda I|$
results in $\lambda^2 - 2\lambda + 1$ results in $\lambda_1, \lambda_2 = 1$, and
this will result in their being repeated eigenvectors (_i.e._ no $X$).

_What number makes $A$ singular?:_

$b = 0$.

27. Find all $2$ by $2$ matrices that are orthogonal and also symmetric. Which
    two numbers can be eigenvalues of those two matrices?

_Solution:_

Taken from Strang's solutions:

Orthogonal and symmetric requires $|\lambda| = 1$ and $\lambda$ real, so
$\lambda = \pm 1$. Then $S = \pm I$ or

$$ S = Q\Lambda Q^{\mathbf{T}} =
\left[\begin{array}{rr}
\cos\theta & -\sin\theta \\
\sin\theta & \cos\theta
\end{array}\right]
\left[\begin{array}{rr}
1 & 0 \\
0 & -1 \\
\end{array}\right]
\left[\begin{array}{rr}
\cos\theta & \sin\theta \\
-\sin\theta & \cos\theta
\end{array}\right] =
\left[\begin{array}{rr}
\cos 2\theta & \sin 2\theta \\
\sin 2\theta & -\cos 2\theta
\end{array}\right]
$$

28. This $A$ is nearly symmetric. But its eigenvectors are far from orthogonal:

$$ A =
\left[\begin{array}{cc}
1 & 10^{-15} \\
0 & 1 + 10^{-15} \\
\end{array}\right]
$$

has eigenvectors

$$
\begin{bmatrix}{}1\\0\end{bmatrix} \text{ and } [\text{?}]
$$

What is the angle between the eigenvectors?

_Solution:_

$$ |A - \lambda I| =
\begin{vmatrix}
1 - \lambda & 10^{-15} \\
0 & 1 + 10^{-15} - \lambda \\
\end{vmatrix} \\
= (1 - \lambda)(1 + 10^{-15} - \lambda) - (0)(10^{-15}) = \\
= (1 - \lambda)(1 + 10^{-15} - \lambda) \\
\to \lambda_1 = 1, \lambda_2 = 1 + 10^{-15}
$$

$$ (A - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{cc}
0 & 10^{-15} \\
0 & 10^{-15} \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}1\\0\end{bmatrix}
$$

$$ (A - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{cc}
-10^{-15} & 10^{-15} \\
0 & 0 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}1\\1\end{bmatrix}
$$

If you look at the unit circle, $x_1 = (1, 0)$ is at the $0\degree$ angle, and
then $x_2 = (1, 1)$ can correspond to
$x_2 = \left(\dfrac{\sqrt{2}}{2}, \dfrac{\sqrt{2}}{2}\right)$, which is at
$45\degree$.

29. Omitted (No MATLAB).

---

Page 369

## Problem Set 6.5

**Problems 1-13 are about tests for positive definiteness.**

1. Suppose the $2$ by $2$ tests $a > 0$ and $ac - b^2 > 0$ are passed. Then
   $c > b^2/a > 0$.

(i) $\lambda_1$ and $\lambda_2$ have the _same sign_ because their product
$\lambda_1\lambda_2$ equals ____.

_Solution:_

the determinant, so $\lambda_1\lambda_2 = |A| = ac - b^2 > 0$

(ii) That sign is positive because $\lambda_1 + \lambda_2$ equals ____.

_Solution:_

the trace, so $\lambda_1 + \lambda_2 = a + c$, with
$a > 0, c > \dfrac{b^2}{a} > 0$.

_Conclusion:_ The tests $a > 0$, $ac - b^2 > 0$ guarantee positive eigenvalues
$\lambda_1, \lambda_2$.

2. Which of $S_1, S_2, S_3, S_4$ has two positive eigenvalues? Use a test, don't
   compute the $\lambda$'s. Also find an $x$ so that $x^{\mathbf{T}}S_1x < 0$,
   so $S_1$ is not positive definite.

$$ S_1 =
\left[\begin{array}{cc}
5 & 6 \\
6 & 7 \\
\end{array}\right] \quad
S_2 =
\left[\begin{array}{rr}
-1 & -2 \\
-2 & -5 \\
\end{array}\right] \quad
S_3 =
\left[\begin{array}{cc}
1 & 10 \\
10 & 100 \\
\end{array}\right] \quad
S_4 =
\left[\begin{array}{cc}
1 & 10 \\
10 & 101 \\
\end{array}\right]
$$

_Solution:_

_For $S_1$:_

The pivots for $S$ are $5$ and $-\dfrac{1}{5}$, so $S_1$ can't have two positive
eigenvalues.

Since $S$ has all positive entries, in order for this inequality to hold, it
must be true that the two components of $x$ must have opposite signs.

Choose $x = (6, -5)$, then:

$$
\left[\begin{array}{rr}
6 & -5 \\
\end{array}\right]
\left[\begin{array}{cc}
5 & 6 \\
6 & 7 \\
\end{array}\right]
\begin{bmatrix}{}6\\-5\end{bmatrix} =
\left[\begin{array}{cc}
0 & 1 \\
\end{array}\right]
\begin{bmatrix}{}6\\-5\end{bmatrix} =
-5 < 0
$$

_For $S_2$:_

The pivots of $S_2$ are $-1$ and $-1$, so $S_2$ can't have two positive
eigenvalues.

_For $S_3$:_

$S_3$ is singular, and so at least one $\lambda$ is $0$, and thus does not have
two positive eigenvalues.

_For $S_4$:_

$S_4$ has pivots $1$ and $1$, and thus has two positive eigenvalues.

3. For which numbers $b$ and $c$ are these matrices positive definite?

$$ S =
\left[\begin{array}{cc}
1 & b \\
b & 9 \\
\end{array}\right] \quad
S =
\left[\begin{array}{cc}
2 & 4 \\
4 & c \\
\end{array}\right] \quad
S =
\left[\begin{array}{cc}
c & b \\
b & c \\
\end{array}\right]
$$

With the pivots in $D$ and multiplier in $L$, factor each $A$ into
$LDL^{\mathbf{T}}$.

_Solution:_

_First $S$:_

$$ S =
\left[\begin{array}{cc}
1 & b \\
b & 9 \\
\end{array}\right]
$$

For this $S$ to be positive definite, both $\lambda$'s must be positive, and the
inner and overall determinants must be $> 0$.

For the $\lambda$'s to be positive, the pivots must both be positive.

$$
\left[\begin{array}{cc}
1 & b \\
b & 9 \\
\end{array}\right] \to
\left[\begin{array}{cc}
1 & b \\
0 & 9 - b^2 \\
\end{array}\right]
$$

The pivots are $1$ an $9 - b^2$, so $1 > 0$ is satisfied, and $9 - b^2 > 0$ must
hold, or in other words $-b^2 > -9 \to b^2 < 9 \to -3 < b < 3$.

Additionally, the inner and overall determinants must be $> 0$. $|1| > 0$, so
that is trivially satisfied. Then,
$|S| = (1)(9) - (b)(b) > 0 \to 9 - b^2 > 0 \to -b^2 > -9 \to b^2 < 9 \to -3 < b < 3$.
This is the same inequality that must be held from our evaluation of the pivots.

Now to express $S$ as $LDL^{\mathbf{T}}$:

$$ S =
\left[\begin{array}{cc}
1 & b \\
b & 9 \\
\end{array}\right] \to
\left[\begin{array}{cc}
1 & b \\
0 & 9 - b^2 \\
\end{array}\right] = U
$$

$$ E_{21} =
\left[\begin{array}{rr}
1 & 0 \\
-b & 1 \\
\end{array}\right]
$$

$$ L = E_{21}^{-1} =
\left[\begin{array}{rr}
1 & 0 \\
b & 1 \\
\end{array}\right]
$$

$$ D =
\left[\begin{array}{cc}
1 & 0 \\
0 & 9 - b^2 \\
\end{array}\right]
$$

$$ LDL^{\mathbf{T}} =
\left[\begin{array}{rr}
1 & 0 \\
b & 1 \\
\end{array}\right]
\left[\begin{array}{cc}
1 & 0 \\
0 & 9 - b^2 \\
\end{array}\right]
\left[\begin{array}{cc}
1 & b \\
0 & 1 \\
\end{array}\right] = S
$$

_Second $S$:_

$$
S =
\left[\begin{array}{cc}
2 & 4 \\
4 & c \\
\end{array}\right]
$$

Similar tests as for the first $S$ are applied:

$$
\left[\begin{array}{cc}
2 & 4 \\
4 & c \\
\end{array}\right] \to
\left[\begin{array}{cc}
2 & 4 \\
0 & c - 8 \\
\end{array}\right]
$$

Thus $2 > 0$ is satisfied and $c - 8 > 0 \to c > 8$ must hold.

Evaluating for the determinant yields $|2| > 0$ trivially, and:

$$ (2)(c) - (4)(4) > 0 \to 2c - 16 > 0 \to c - 8 > 0 \to c > 8 $$

Once again, this is the same inequality that must hold for $c$ for this $S$ to
be positive definite.

Now to express $S$ as $LDL^{\mathbf{T}}$:

$$ S =
\left[\begin{array}{cc}
2 & 4 \\
4 & c \\
\end{array}\right] \to
\left[\begin{array}{cc}
2 & 4 \\
0 & c - 8 \\
\end{array}\right]  = U
$$

$$ E_{21} =
\left[\begin{array}{rr}
1 & 0 \\
-2 & 1 \\
\end{array}\right]
$$

$$ L = E_{21}^{-1} =
\left[\begin{array}{rr}
1 & 0 \\
2 & 1 \\
\end{array}\right]
$$

$$ D =
\left[\begin{array}{cc}
2 & 0 \\
0 & c - 8 \\
\end{array}\right]
$$

$$ LDL^{\mathbf{T}} =
\left[\begin{array}{rr}
1 & 0 \\
2 & 1 \\
\end{array}\right]
\left[\begin{array}{cc}
2 & 0 \\
0 & c - 8 \\
\end{array}\right]
\left[\begin{array}{cc}
1 & 2 \\
0 & 1 \\
\end{array}\right] = S
$$

_Third $S$:_

$$
S =
\left[\begin{array}{cc}
c & b \\
b & c \\
\end{array}\right]
$$

Similar tests as the first two:

$$
\left[\begin{array}{cc}
c & b \\
b & c \\
\end{array}\right] \to
\left[\begin{array}{cc}
c & b \\
0 & \frac{c^2 - b^2}{c} \\
\end{array}\right]
$$

Thus $c > 0$ and $\dfrac{c^2 - b^2}{c} > 0$ must hold.

Similarly for the determinant, $|c| > 0$ must hold, and:

$$ (c)(c) - (b)(b) > 0 \to c^2 - b^2 > 0 \to c^2 > b^2 $$

Must also hold.

Now to express $S = LDL^{\mathbf{T}}$:

$$ S =
\left[\begin{array}{cc}
c & b \\
b & c \\
\end{array}\right] \to
\left[\begin{array}{cc}
c & b \\
0 & \frac{c^2 - b^2}{c} \\
\end{array}\right] = U
$$

$$ E_{21} =
\left[\begin{array}{rr}
1 & 0 \\
-\frac{b}{c} & 1 \\
\end{array}\right]
$$

$$ L = E_{21}^{-1} =
\left[\begin{array}{rr}
1 & 0 \\
\frac{b}{c} & 1 \\
\end{array}\right]
$$

$$ D =
\left[\begin{array}{cc}
c & 0 \\
0 & \frac{c^2 - b^2}{c} \\
\end{array}\right]
$$

$$ LDL^{\mathbf{T}} =
\left[\begin{array}{rr}
1 & 0 \\
\frac{b}{c} & 1 \\
\end{array}\right]
\left[\begin{array}{cc}
c & 0 \\
0 & \frac{c^2 - b^2}{c} \\
\end{array}\right]
\left[\begin{array}{rr}
1 & \frac{b}{c} \\
0 & 1 \\
\end{array}\right] = S
$$

4. What is the function $f = ax^2 + 2bxy + cy^2$ for each of these matrices?
   Complete the square to write each $f$ as a sum of one or two squares
   $f = d_1(\text{\ })^2 + d_2(\text{\ })^2$.

$$ S_1 =
\left[\begin{array}{cc}
1 & 2 \\
2 & 9 \\
\end{array}\right] \quad
S_2 =
\left[\begin{array}{cc}
1 & 3 \\
3 & 9 \\
\end{array}\right] \quad
f =
\left[\begin{array}{cc}
x & y \\
\end{array}\right]
[S]\begin{bmatrix}{}x\\y\end{bmatrix}
$$

_Solution:_

_What is the function $f = ax^2 + 2bxy + cy^2$ for each of these matrices?:_

_For $S_1$:_

Just take the general formula for $S$, plug in $S_1$:

$$ f =
\left[\begin{array}{cc}
x & y \\
\end{array}\right]
\left[\begin{array}{cc}
1 & 2 \\
2 & 9 \\
\end{array}\right]
\begin{bmatrix}{}x\\y\end{bmatrix} = \\
\left[\begin{array}{cc}
x + 2y & 2x + 9y\\
\end{array}\right]
\begin{bmatrix}{}x\\y\end{bmatrix} = \\
(x + 2y)(x) + (2x + 9y)y = \\
x^2 + 2xy + 2xy + 9y^2 = \\
x^2 + 4xy + 9y^2
$$

_Complete the square to write each $f$ as a sum of one or two squares
$f = d_1(\text{\ })^2 + d_2(\text{\ })^2$:_

Note that each $d$ is a pivot, and each _elimination_ multiplier goes inside the
parenthesis. The pivots for $S$ are $1, 5$, the multiplier is $2$ inside the
first parentheses.

$$ f = (x + 2y)^2 + 5y^2 $$

_For $S_2$:_

$$ f =
\left[\begin{array}{cc}
x & y \\
\end{array}\right]
\left[\begin{array}{cc}
1 & 3 \\
3 & 9 \\
\end{array}\right]
\begin{bmatrix}{}x\\y\end{bmatrix} = \\
\left[\begin{array}{cc}
x + 3y & 3x + 9y \\
\end{array}\right]
\begin{bmatrix}{}x\\y\end{bmatrix} = \\
(x + 3y)(x) + (3x + 9y)y = \\
x^2 + 3xy + 3xy + 9y^2 = \\
x^2 + 6xy + 9y^2 \\
$$

_Complete the square to write each $f$ as a sum of one or two squares
$f = d_1(\text{\ })^2 + d_2(\text{\ })^2$:_

$S_2$ is singular, so there is only one pivot, $1$, and this means there is only
$1$ square, the elimination multiple is $3$:

$$ f = (x + 3y)^2 $$

5. Write $f(x, y) = x^2 + 4xy + 3y^2$ as a _difference_ of squares and find a
   point $(x, y)$ where $f$ is negative. No minimum at $(0, 0)$ even though $f$
   has positive coefficients.

_Solution:_

$$ f(x, y) = x^2 + 4xy + 3y^2 = (x + 2y)(x + 2y) - y^2 $$

$$ f(2, -1) = (2 + 2(-1))(2 + 2(-1)) - (-1)^2 = -1 $$

6. The function $f(x, y) = 2xy$ certainly has a saddle point and not a minimum
   at $(0, 0)$. What symmetric matrix $S$ produces this $f$? What are its
   eigenvalues?

_Solution:_

_What symmetric matrix $S$ produces this $f$?:_

Consider the generic formula:

$$ x^{\mathbf{T}}Sx = ax^2 + 2bxy + cy^2 $$

for a $2$ by $2$ matrix:

$$
\left[\begin{array}{cc}
a & b \\
b & c \\
\end{array}\right]
$$

Now, considering we want $f(x, y) = 2xy$, this means that
$ax^2 = 0 \to a = 0, cy^2 = 0 \to c = 0, b = 1$. Thus our matrix $S$ that
produces this $f$ is:

$$ S =
\left[\begin{array}{cc}
0 & 1 \\
1 & 0 \\
\end{array}\right]
$$

_What are its eigenvalues?:_

Without going through the usual determinant method, we know that the trace must
be $\lambda_1 + \lambda_2 = 0$ and the product of eigenvalues
$\lambda_1\lambda_2 = |S| = -1$, so $S$'s eigenvalues must be $\lambda = 1, -1$.

7. Test to see if $A^{\mathbf{T}}A$ is positive definite in each case: $A$ needs
   independent columns.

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
1 & 2 \\
2 & 1 \\
\end{array}\right]
$$

and

$$ A =
\left[\begin{array}{ccc}
1 & 1 & 2 \\
1 & 2 & 1 \\
\end{array}\right]
$$

_Solution:_

For $A^{\mathbf{T}}A$ to be positive definite, all that is required is that A
have independent columns (since $A^{\mathbf{T}}A$ is automatically square).

_First $A$:_

This $A$ has independent columns, therefore its $A^{\mathbf{T}}A$ is positive
definite.

_Second $A$:_

This $A$ has independent columns, therefore its $A^{\mathbf{T}}A$ is positive
definite.

_Third $A$:_

This $A$ has a single free variable, and therefore is singular, does not have
independent columns, and is therefore not positive definite.

8. The function $f(x, y) = 3(x + 2y)^2 + 4y^2$ is positive except at $(0, 0)$.
   What is the matrix in
   $f = \left[\begin{array}{cc}x & y \\\end{array}\right]S\left[\begin{array}{cc}x & y\\\end{array}\right]^{\mathbf{T}}$?
   Check that the pivots of $A$ are $3$ and $4$.

_Solution:_

_What is the matrix in
$f = \left[\begin{array}{cc}x & y \\\end{array}\right]S\left[\begin{array}{cc}x & y\\\end{array}\right]^{\mathbf{T}}$?:_

Evaluate the generic formula of:

$$
\left[\begin{array}{cc}
x & y \\
\end{array}\right]
\left[\begin{array}{cc}
a & b \\
b & c \\
\end{array}\right]
\begin{bmatrix}{}x\\y\end{bmatrix} =
ax^2 + 2bxy + cy^2 \\
$$

So, expand the given $f(x, y)$:

$$
f(x, y) = 3(x + 2y)^2 + 4y^2 = \\
3(x^2 + 4xy + 4y^2) + 4y^2 = \\
3x^2 + 12xy + 12y^2 + 4y^2 = \\
3x^2 + 12xy + 16y^2
$$

Matching this to our generic formula we get, $a = 3, b = 6, c = 16$.

So the matrix in $f$ is:

$$ A =
\left[\begin{array}{cc}
3 & 6 \\
6 & 16 \\
\end{array}\right]
$$

_Check that the pivots of $A$ are $3$ and $4$:_

$$ A =
\left[\begin{array}{cc}
3 & 6 \\
6 & 16 \\
\end{array}\right] \to
\left[\begin{array}{cc}
\boxed{3} & 6 \\
0 & \boxed{4} \\
\end{array}\right] = U
$$

9. Find the $3$ by $3$ matrix $S$ and its pivots, rank, eigenvalues, and
   determinant:

$$
\left[\begin{array}{ccc}
x_1 & x_2 & x_3 \\
\end{array}\right]
[S]\begin{bmatrix}{}x_1\\x_2\\x_3\end{bmatrix} =
4(x_1 - x_2 + 2x_3)^2
$$

_Solution:_

The generic formula for the $3 \times 3$ $S$ is:

$$
\left[\begin{array}{ccc}
x_1 & x_2 & x_3 \\
\end{array}\right]
\left[\begin{array}{ccc}
a & b & c \\
b & d & e \\
c & e & f \\
\end{array}\right]
\begin{bmatrix}{}x_1\\x_2\\x_3\end{bmatrix} =
ax_1^2 + dx_2^2 + fx_3^2 + 2bx_1x_2 + 2cx_1x_3 + 2ex_2x_3
$$

This is rather a lot, but let's see what we can do.

Expand out the given formula now:

$$
4(x_1 - x_2 + 2x_3)^2 = \\
4(x_1 - x_2 + 2x_3)(x_1 - x_2 + 2x_3)
$$

This is difficult to find on its own, but if we express this as a column times a
row:

$$
4\left[\begin{array}{ccc}
x_1 & x_2 & x_3 \\
\end{array}\right]
\underbrace{
\begin{bmatrix}{}1\\-1\\2\end{bmatrix}
\left[\begin{array}{rrr}
1 & -1 & 2 \\
\end{array}\right]
}_{\text{calclulate this first}}
\begin{bmatrix}{}x_1\\x_2\\x_3\end{bmatrix}
$$

$$ S =
4\left[\begin{array}{rrr}
1 & -1 & 2 \\
-1 & 1 & -2 \\
2 & -2 & 4 \\
\end{array}\right] =
\left[\begin{array}{rrr}
4 & -4 & 8 \\
-4 & 4 & -8 \\
8 & -8 & 16 \\
\end{array}\right]
$$

_Find $S$'s pivots:_

$$ S =
\left[\begin{array}{rrr}
4 & -4 & 8 \\
-4 & 4 & -8 \\
8 & -8 & 16 \\
\end{array}\right] \to
\left[\begin{array}{rrr}
4 & -4 & 8 \\
0 & 0 & 0 \\
8 & -8 & 16 \\
\end{array}\right] \to
\left[\begin{array}{rrr}
4 & -4 & 8 \\
0 & 0 & 0 \\
0 & 0 & 0 \\
\end{array}\right] \to U
$$

So pivots are $4$.

_Find $S$'s rank:_

From the pivots, we can see that the rank is $r = 1$.

_Find $S$'s eigenvalues:_

The eigenvalues trace is $\lambda_1 + \lambda_2 + \lambda_3 = 24$, and since $S$
is singular, we know that at least one $\lambda = 0$, we also know that
$|S| = 0$ since $S$ is singular, thus $\lambda_1\lambda_2\lambda_3 = 0$. Since
there are two dependent rows, we can ascertain that at least two $\lambda$'s are
$0$, and so, $\lambda = 24, 0, 0$.

_Find $S$'s determinant:_

As discussed in the eigenvalue section, $|S| = 0$.

10. Which $3$ by $3$ symmetric matrices $S$ and $T$ produce these quadratics?

$$ x^{\mathbf{T}}Sx = 2(x_1^2 + x_2^2 + x_3^2 - x_1x_2 - x_2x_3) $$

Why is $S$ positive definite?

$$ x^{\mathbf{T}}Tx = 2(x_1^2 + x_2^2 + x_3^2 - x_1x_2 - x_1x_3 - x_2x_3) $$

Why is $T$ semidefinite?

_Solution:_

_First, for $S$:_

$$ x^{\mathbf{T}}Sx = 2(x_1^2 + x_2^2 + x_3^2 - x_1x_2 - x_2x_3) $$

$$ = 2x_1^2 + 2x_2^2 + 2x_3^2 - 2x_1x_2 - 2x_2x_3 $$

Consider $S$ as a series of multiples:

$$ S =
\left[\begin{array}{ccc}
x_1x_1 & x_1x_2 & x_1x_3 \\
x_2x_1 & x_2x_2 & x_2x_3 \\
x_3x_1 & x_3x_2 & x_3x_3 \\
\end{array}\right] =
\left[\begin{array}{ccc}
x_1^2 & x_1x_2 & x_1x_3 \\
x_2x_1 & x_2^2 & x_2x_3 \\
x_3x_1 & x_3x_2 & x_3^2 \\
\end{array}\right]
$$

Now just plug in the coefficients from the given formula:

$$ S =
\left[\begin{array}{rrr}
2 & -1 & 0 \\
-1 & 2 & -1 \\
0 & -1 & 2 \\
\end{array}\right]
$$

Notice that for $x_2x_3, x_3x_2$ and $x_1x_2, x_2x_1$, we _add_ up the _total_
coefficients (they each add to $-2$ in this case).

_Why is $S$ positive definite?:_

For $S$ to be positive definite, the $\lambda$'s must all be $> 0$ and the inner
and overall determinants of $S$ must be $> 0$. Finding the pivots will indicate
both:

$$ S =
\left[\begin{array}{rrr}
2 & -1 & 0 \\
-1 & 2 & -1 \\
0 & -1 & 2 \\
\end{array}\right] \to
\left[\begin{array}{rrr}
2 & -1 & 0 \\
0 & \frac{3}{2} & -1 \\
0 & -1 & 2 \\
\end{array}\right] \to
\left[\begin{array}{rrr}
2 & -1 & 0 \\
0 & \frac{3}{2} & -1 \\
0 & 0 & \frac{4}{3} \\
\end{array}\right]
$$

The pivots are $2, \dfrac{3}{2}, \dfrac{4}{3}$, all positive, indicating all
positive $\lambda$'s. The determinant is then
$|S| = (2)\left(\dfrac{3}{2}\right)\left(\frac{4}{3}\right) = 4 > 0$, and thus
$S$ is indeed positive definite.

_Second, for $T$:_

$$ x^{\mathbf{T}}Tx = 2(x_1^2 + x_2^2 + x_3^2 - x_1x_2 - x_1x_3 - x_2x_3) $$

We can use the same startegy as for $S$ above:

$$ = 2x_1^2 + 2x_2^2 + 2x_3^2 - 2x_1x_2 - 2x_1x_3 - 2x_2x_3 $$

$$ T =
\left[\begin{array}{ccc}
x_1^2 & x_1x_2 & x_1x_3 \\
x_2x_1 & x_2^2 & x_2x_3 \\
x_3x_1 & x_3x_2 & x_3^2 \\
\end{array}\right] =
\left[\begin{array}{rrr}
2 & -1 & -1 \\
-1 & 2 & -1 \\
-1 & -1 & 2 \\
\end{array}\right]
$$

_Why is $T$ semidefinite?:_

For $T$ to be semidefinite, the $\lambda \geq 0$ and the $|T| \geq 0$.

Finding the pivots will reveal as such:

$$ T =
\left[\begin{array}{rrr}
2 & -1 & -1 \\
-1 & 2 & -1 \\
-1 & -1 & 2 \\
\end{array}\right] \to
\left[\begin{array}{rrr}
2 & -1 & -1 \\
0 & \frac{3}{2} & -\frac{3}{2} \\
-1 & -1 & 2 \\
\end{array}\right] \to
\left[\begin{array}{rrr}
2 & -1 & -1 \\
0 & \frac{3}{2} & -\frac{3}{2} \\
0 & -\frac{3}{2} & \frac{3}{2} \\
\end{array}\right] \to
\left[\begin{array}{rrr}
2 & -1 & -1 \\
0 & \frac{3}{2} & -\frac{3}{2} \\
0 & 0 & 0 \\
\end{array}\right] = U
$$

Thus $T$ is singular, it's pivots are $2, \dfrac{3}{2}$, it's determinant is
$0$, one of it's $\lambda$'s is $0$, and it's trace is
$\lambda_1 + \lambda_2 + \lambda_3 = 2 + 2 + 2 = 6$. Thus we have ascertained
that $|T| \geq 0$ since $|T| = 0$ and $\lambda$'s are all $\geq 0$ since we know
one $\lambda = 0$ and we know that the other two $\lambda$'s must be positive
since the two pivots are positive. Therefore $T$ is semidefinite.

11. Compute the three upper left determinants of $S$ to establish positive
    definiteness. Verify that their ratios give the second and third pivots.

$$ \textbf{Pivots} = \textbf{ratios of determinants} $$

$$ S =
\left[\begin{array}{ccc}
2 & 2 & 0 \\
2 & 5 & 3 \\
0 & 3 & 8 \\
\end{array}\right]
$$

_Solution:_

_Compute the three upper left determinants of $S$ to establish positive
definiteness:_

$$ |2| = 2 > 0 $$

$$
\begin{vmatrix}
2 & 2 \\
2 & 5 \\
\end{vmatrix} = \\
(2)(5) - (2)(2) = \\
10 - 4 = 6 > 0 \\
$$

$$
\begin{vmatrix}
2 & 2 & 0 \\
2 & 5 & 3 \\
0 & 3 & 8 \\
\end{vmatrix} = \\
2 \cdot (-1)^{1 + 1}[(5)(8) - (3)(3)] + \\
2 \cdot (-1)^{1 + 2}[(2)(8) - (3)(0)] = \\
2[40 - 9] + (-2)[16] = \\
2(31) - 32 = 62 - 32 = 30 > 0
$$

_Verify that their ratios give the second and third pivots:_

First, find the pivots of $S$:

$$ S =
\left[\begin{array}{ccc}
2 & 2 & 0 \\
2 & 5 & 3 \\
0 & 3 & 8 \\
\end{array}\right] \to
\left[\begin{array}{ccc}
2 & 2 & 0 \\
0 & 3 & 3 \\
0 & 3 & 8 \\
\end{array}\right] \to
\left[\begin{array}{ccc}
\boxed{2} & 2 & 0 \\
0 & \boxed{3} & 3 \\
0 & 0 & \boxed{5} \\
\end{array}\right] = U
$$

So, the ratio of one determinant divided by the previous determinant yields:

$$ \frac{30}{6} = 5 = \text{third pivot} $$

$$ \frac{6}{2} = 3 = \text{second pivot} $$

12. For what numbers $c$ and $d$ are $S$ and $T$ positive definite? Test their
    $3$ determinants:

$$ S =
\left[\begin{array}{ccc}
c & 1 & 1 \\
1 & c & 1 \\
1 & 1 & c \\
\end{array}\right]
$$

and

$$ T =
\left[\begin{array}{ccc}
1 & 2 & 3 \\
2 & d & 4 \\
3 & 4 & 5 \\
\end{array}\right]
$$

_Solution:_

_For $S$:_

For $S$ to be positive definite, the $\lambda$'s must all be $> 0$ and the
determinant $\det(S) > 0$.

The trace tells us that $\lambda_1 + \lambda_2 + \lambda_3 = c + c + c = 3c$,
and thus $c > 0$ must hold.

Now, to run the determinant test, go down from the left down:

$$ |c| = c > 0 $$

$$
\begin{vmatrix}
c & 1 \\
1 & c \\
\end{vmatrix} =
(c)(c) - (1)(1) = c^2 - 1 > 0 \\
\to c^2 > 1 \\
\to |c| > 1 \\
\to c > 1 \\
$$

$$
\begin{vmatrix}
c & 1 & 1 \\
1 & c & 1 \\
1 & 1 & c \\
\end{vmatrix} = \\
(c) \cdot (-1)^{1 + 1} \cdot [(c)(c) - (1)(1)] + \\
(1) \cdot (-1)^{1 + 2} \cdot [(1)(c) - (1)(1)] + \\
(1) \cdot (-1)^{1 + 3} \cdot [(1)(1) - (c)(1)] = \\
c[c^2 - 1] + (-1)[c - 1] + (1)[1 - c] = \\
c(c + 1)(c - 1) - (c - 1) - (c - 1) = \\
(c - 1)[c(c + 1) - 1 - 1] = \\
(c - 1)[c^2 + c - 2] = \\
(c - 1)(c + 2)(c - 1) =  \\
(c - 1)^2(c + 2) \\
\to c - 1 > 0 \wedge c + 2 > 0 \\
\to c > 1 \wedge c > -2 \\
\to c > 1
$$

Thus for $S$ to be positive definite, $c > 1$ must hold.

_For $T$:_

For $T$ to be positive definite, all its $\lambda$'s must be $> 0$, and its
sub-determinant's and determinant $\det(T) > 0$ must also hold.

The trace tells us that
$\lambda_1 + \lambda_2 + \lambda_3 = 1 + d + 5 = 6 + d > 0 \to d > -6$.

Now to find the three determinants:

$$ |1| = 1 > 0 $$

$$
\begin{vmatrix}
1 & 2 \\
2 & d \\
\end{vmatrix} = \\
(1)(d) - (2)(2) = \\
d - 4 > 0 \to d > 4
$$

$$
\begin{vmatrix}
1 & 2 & 3 \\
2 & d & 4 \\
3 & 4 & 5 \\
\end{vmatrix} = \\
(1) \cdot (-1)^{1 + 1} \cdot [(d)(5) - (4)(4)] + \\
(2) \cdot (-1)^{1 + 2} \cdot [(2)(5) - (4)(3)] + \\
(3) \cdot (-1)^{1 + 3} \cdot [(2)(4) - (d)(3)] = \\
(1)[5d - 16] + (-2)[10 - 12] + (3)[8 - 3d] = \\
5d - 16 - 20 + 24 + 24 - 9d = \\
12 - 4d > 0 \to \\
-4d > -12 \to \\
d < 3
$$

Notice that $d > 4$ and $d < 3$, which is a contradiction, thus there is no
value for $d$ that will make $T$ positive definite.

13. Find a matrix with $a > 0$ and $c > 0$ and $a + c > 2b$ that has a negative
    eigenvalue.

_Solution:_

This refers to a generic $2 \times 2$ matrix:

$$ S =
\left[\begin{array}{cc}
a & b \\
b & c \\
\end{array}\right]
$$

Since there are only two eigenvalues possible, this means that
$\lambda_1\lambda_2 < 0$ if there is also one positive eigenvalue.

Since $\lambda_1 + \lambda_2 = a + c$, this means that
$\lambda_1 + \lambda_2 > 2b$ by the supposition. Since $a > 0, c > 0$, it
follows that at least one $\lambda$ is $> 0$.

Additionally consider that $\det(S) = \lambda_1\lambda_2$, Thus in order for
there to be a negative eigenvalue, $\det(S) = \lambda_1\lambda_2 < 0$ since at
least one $\lambda$ is $> 0$.

Choosing a positive number for $a$ should cascade the rest of the choices.

Let $a = 1$, then $\det(S) = ac - b^2 = c - b^2 < 0 \to c < b^2$ must hold.

So now we have two inequalities that must hold:

$$ a + c = 1 + c > 2b \wedge c < b^2 $$

Choose for $b$, let $b = 6$, then:

$$ 1 + c > 12 \wedge c < 36  $$

This means that:

$$ c > 11 \wedge c < 36 $$

So, let $c = 12$, evaluate the $\lambda$'s to be sure.

$$ |S - \lambda I| =
\begin{vmatrix}
1 - \lambda & 6 \\
6 & 12 - \lambda \\
\end{vmatrix} = \\
(1 - \lambda)(12 - \lambda) - (6)(6) = \\
\lambda^2 - 13\lambda + 12 - 36 = \\
\lambda^2 - 13\lambda - 24
$$

$$ \lambda = \frac{-(-13) \pm \sqrt{(-13)^2 - 4(1)(-24)}}{2(1)} $$

$$ \lambda = \frac{13 \pm \sqrt{265}}{2} \approx 14.63941030, -1.639410298 $$

Thus we have a single negative eigenvalue, and our final matrix is:

$$ S =
\left[\begin{array}{cc}
1 & 6 \\
6 & 12 \\
\end{array}\right]
$$

**Problems 14-20 are about applications of the tests.**

14. _If $S$ is positive definite then $S^{-1}$ is positive definite_. Best
    proof: The eigenvalues of $S^{-1}$ are positive because ____. _Second proof_
    (only for $2$ by $2$):

The entries of
$S^{-1} = \dfrac{1}{ac - b^2}\left[\begin{array}{rr}c & - b\\-b & a \\\end{array}\right]$
pass the determinant tests ____.

_Solution:_

_Best proof: The eigenvalues of $S^{-1}$ are positive because (?):_

**Proof:**

Suppose $S$ is a matrix that is positive definite.

It is to be demonstrated that $S^{-1}$ is positive definite.

To demonstrate that $S^{-1}$ is positive definite, it must be demonstrated that
the eigenvalues of $S^{-1}$ are positive.

Consider the standard eigenvalue formula for $S$:

$$ Sx = \lambda x $$

If we multiply both sides by $S^{-1}$:

$$ x = \lambda S^{-1}x $$

$$ S^{-1}x = \frac{1}{\lambda}x $$

Which is the standard eigenvalue formula for $S^{-1}$, and thus
$\dfrac{1}{\lambda}$ is an eigenvalue for $S^{-1}$. By the supposition, since
$S$ is a positive definite matrix, all $\lambda$ of $S$ are positive. It follows
by algebra that $\dfrac{1}{\lambda}$ is positive.

This is what was to be demonstrated.

Q.E.D.

_The entries of
$S^{-1} = \dfrac{1}{ac - b^2}\left[\begin{array}{rr}c & - b\\-b & a \\\end{array}\right]$
pass the determinant tests (?):_

_Proof:_*

Suppose $S$ is a $2 \times 2$ positive definite matrix.

It is to be demonstrated that $S^{-1}$ is positive definite (by demonstrating
that $S^{-1}$ passes the determinant test).

Consider the standard $S$:

$$ S =
\left[\begin{array}{cc}
a & b \\
b & c \\
\end{array}\right]
$$

Since $S$ is positive definite, then $\det(S) = ac - b^2 > 0$ must hold. It
follows that for the given $S^{-1}$, the $\dfrac{1}{\det(S)} > 0$ holds and does
not change the signs of the matrix
$\left[\begin{array}{cc}c & -b \\-b & a \\\end{array}\right]$.

The upper left determinant $\dfrac{1}{ac - b^2}|c| > 0$ thus holds.

If we then calculate the determinant of this inner matrix we get $ca - b^2$. The
inequality $ca - b^2 > 0$ must also hold.

Now, consider our original $\det(S) = ac - b^2 > 0$, this is also $ac > b^2$.
Now consider the determinant of $S^{-1}$ without the fraction, this is
$ca - b^2 > 0$, which is also $ac > b^2$.

Thus since $\det(S) > 0$ holds, it follows that $\det(S^{-1}) > 0$ must also
hold since $ac > b^2$ holds and $\dfrac{1}{ac - b^2} > 0$ also holds.

This is what was to be demonstrated.

Q.E.D.

15. _If $S$ and $T$ are positive definite, their sum $S + T$ is positive
    definite._ Pivots and eigenvalues are not convenient for $S + T$. Better to
    use $x^{\mathbf{T}}(S + T)x > 0$. Also $S = A^{\mathbf{T}}A$ and
    $T = B^{\mathbf{T}}B$ give
    $S + T = \left[\begin{array}{cc}A & B \\\end{array}\right]^{\mathbf{T}}\begin{bmatrix}{}A\\B\end{bmatrix}$
    with independent columns.

_Solution:_

**Proof:**

Suppose $S$ and $T$ are positive definite matrices.

It is to be demonstrated that $S + T$ is positive definite.

Consider the following inequality that demonstrates that for any nonzero vector
$x$, the following inequality must hold for all positive definite matrices:

$$ x^{\mathbf{T}}Sx > 0 $$

By the supposition, this inequality holds for both $S$ and $T$, and thus, by
vector algebra/arithmetic, it follows that the following inequality also holds:

$$ x^{\mathbf{T}}Sx + x^{\mathbf{T}}Tx > 0 $$

By the distributive law of vectors, we can factor out $x^{\mathbf{T}}$:

$$ x^{\mathbf{T}}(Sx + Tx) > 0 $$

Similarly, we can also factor out $x$:

$$ x^{\mathbf{T}}(S + T)x > 0 $$

Since this inequality holds by the supposition and the distributive law of
vectors, it can be concluded that $S + T$ is positive definite, which is what
was to be demonstrated.

Q.E.D.

16. A positive definite matrix cannot have a zero (or even worse, a negative
    number) on its main diagonal. Show that this matrix fails to have
    $x^{\mathbf{T}}Sx > 0$:

$$
\left[\begin{array}{ccc}
x_1 & x_2 & x_3 \\
\end{array}\right]
\left[\begin{array}{ccc}
4 & 1 & 1 \\
1 & 0 & 2 \\
1 & 2 & 5 \\
\end{array}\right]
\begin{bmatrix}{}x_1\\x_2\\x_3\end{bmatrix}
$$

is not positive when $(x_1, x_2, x_3) = (\text{\ }, \text{\ }, \text{\ })$.

_Solution:_

When $x = \begin{bmatrix}{}0\\1\\0\end{bmatrix}$, this
$x^{\mathbf{T}}Sx = \mathbf{0} \cancel{>} 0$.

17. A diagonal entry $s_{jj}$ of a symmetric matrix cannot be smaller than all
    the $\lambda$'s. If it were, then $S - s_{jj}I$ would have ____ eigenvalues
    and would be positive definite. But $S - s_{jj}I$ has a ____ on the main
    diagonal.

_Solution:_

_If it were, then $S - s_{jj}I$ would have ____ eigenvalues and would be
positive definite:_

positive

_But $S - s_{jj}I$ has a ____ on the main diagonal:_

0

18. If $Sx = \lambda x$ then $x^{\mathbf{T}}Sx =$ ____. Why is this number
    positive when $\lambda > 0$?

_Solution:_

_If $Sx = \lambda x$ then $x^{\mathbf{T}}Sx =$ (?):_

$$ \lambda x^{\mathbf{T}}x $$

_Why is this number positive when $\lambda > 0$?:_

Because every entry of $x^{\mathbf{T}}x$ is a square and added, and since
$x \neq \mathbf{0}$, $x^{\mathbf{T}}x > 0$, and thus
$\lambda x^{\mathbf{T}}x > 0$ when $\lambda > 0$ by algebra.

19. Reverse Problem 18 to show that _if all_ $\lambda > 0$ _then_
    $x^{\mathbf{T}}Sx > 0$. We must do this for **every nonzero** $x$, not just
    the eigenvectors. So write $x$ as a combination of the eigenvectors and
    _explain why all "cross terms" are_ $x_i^{\mathbf{T}}x_j = 0$. Then
    $x^{\mathbf{T}}Sx$ is

$$ (c_1x_2 + \cdots + c_nx_n)^{\mathbf{T}}(c_1\lambda_1x_1 + \cdots + c_n\lambda_nx_n) = c_1^2\lambda_1x_1^{\mathbf{T}}x_1 + \cdots c_n^2\lambda_nx_n^{\mathbf{T}}x_n > 0 $$

_Solution:_

From 18 we know that $x^{\mathbf{T}}Sx = \lambda x^{\mathbf{T}}x$ since
$Sx = \lambda x$. Since $x \neq \mathbf{0}$, and since $S$ is symmetric, we know
that $S$ can have orthogonal eigenvectors when chosen as such (we can always
take the eigenvector matrix $X$ to an orthogonal matrix $Q$ as demonstrated in
section 6.4).

Recall that the value for any orthonormal vector of $Q$, $q_{ij}$, that the
following equality holds: $q_{ij}^{\mathbf{T}}q_{ij} = 0$ if $i \neq j$, and
otherwise $= 1$ if $i = j$.

Thus when we take the dot product of $x_i^{\mathbf{T}}x_j$ we get $0$'s except
when $i = j$. This ultimately concludes with their overall summation being
$> 0$.

20. Give a quick reason why each of these statements is true:

a. Every positive definite matrix is invertible.

_Solution:_

If $S$ is positive definite matrix, then its determinant is $> 0$, and all
invertible matrices have $\det(A) \neq 0$.

b. The only positive definite projection matrix is $P = I$.

_Solution:_

All projection matrices except for $I$ are singular.

c. A diagonal matrix with positive diagonal entries is positive definite.

_Solution:_

A diagonal matrix with positive diagonal matrices contains the eigenvalues along
its diagonal, and thus the eigenvalues are all positive, satisfying that test
for positive definite.

d. A symmetric matrix with a positive determinant might not be positive
definite!

_Solution:_

If one of the smaller upper left determinants is not positive, then that
symmetric matrix is not positive definite.

**Problems 21-24 use the eigenvalues; Problems 25-27 are based on pivots.**

21. For which $s$ and $t$ do $S$ and $T$ have all $\lambda > 0$ (therefore
    positive definite)?

$$ S =
\left[\begin{array}{rrr}
s & -4 & -4 \\
-4 & s & -4 \\
-4 & -4 & s \\
\end{array}\right]
$$

and

$$ T =
\left[\begin{array}{ccc}
t & 3 & 0 \\
3 & t & 4 \\
0 & 4 & t \\
\end{array}\right]
$$

_Solution:_

_For $S$:_

For all $\lambda > 0$, it means the trace
$\lambda_1 + \lambda_2 + \lambda_3 = s + s + s = 3s > 0 \to s > 0$ must hold.

$$ |s| = s > 0 $$

must hold

$$
\begin{vmatrix}
s & -4 \\
-4 & s \\
\end{vmatrix} = \\
(s)(s) - (-4)(-4) = \\
s^2 - 16 = \\
(s + 4)(s - 4) > 0 \to \\
s > -4, s > 4 \to \\
s > 4
$$

Must hold.

$$
\begin{vmatrix}
s & -4 & -4 \\
-4 & s & -4 \\
-4 & -4 & s \\
\end{vmatrix} = \\
(s) \cdot (-1)^{1 + 1} \cdot [(s)(s) - (-4)(-4)] + \\
(-4) \cdot (-1)^{1 + 2} \cdot [(-4)(s) - (-4)(-4)] + \\
(-4) \cdot (-1)^{1 + 3} \cdot [(-4)(-4) - (s)(-4)] = \\
s[s^2 - 16] + (4)[-4s - 16] + (-4)[16 + 4s] = \\
s(s + 4)(s - 4) + (4)(-4)(s + 4) + (-4)(4)(s + 4) = \\
s(s + 4)(s - 4) - 16(s + 4) - 16(s + 4) = \\
s(s + 4)(s - 4) - 32(s + 4) = \\
(s + 4)[s(s - 4) - 32] = \\
(s + 4)(s^2 - 4s - 32) = \\
(s + 4)(s - 8)(s + 4) = \\
(s + 4)^2(s - 8) \to \\
s > -4, s > 8 \to \\
s > 8
$$

must hold.

Thus for $s$ to be positive definite, $s > 8$ must hold.

_For $T$:_

The trace shows that
$\lambda_1 + \lambda_2 + \lambda_3 = t + t + t = 3t > 0 \to t > 0$ must hold.

$$ |t| = t > 0 $$

must hold

$$
\begin{vmatrix}
t & 3 \\
3 & t \\
\end{vmatrix} = \\
(t)(t) - (3)(3) = \\
t^2 - 9 = \\
(t + 3)(t - 3) \to \\
t > -3, t > 3 \to \\
t > 3
$$

must hold

$$
\begin{vmatrix}
t & 3 & 0 \\
3 & t & 4 \\
0 & 4 & t \\
\end{vmatrix} = \\
(t) \cdot (-1)^{1 + 1} \cdot [(t)(t) - (4)(4)] + \\
(3) \cdot (-1)^{1 + 2} \cdot [(3)(t) - (4)(0)] = \\
t[t^2 - 16] + (-3)[3t] = \\
t(t + 4)(t - 4) - 9t = \\
t[(t + 4)(t - 4) - 9] = \\
t[t^2 - 16 - 9] = \\
t[t^2 - 25] = \\
t(t + 5)(t - 5) \to \\
t > 0, t > -5, t > 5 \to \\
t > 5
$$

must hold

22. From $S = Q\Lambda Q^{\mathbf{T}}$ compute the positive definite symmetric
    square root $Q\sqrt{\Lambda}Q^{\mathbf{T}}$ of each matrix. Check that this
    square root gives $A^{\mathbf{T}}A = S$:

$$ S =
\left[\begin{array}{cc}
5 & 4 \\
4 & 5 \\
\end{array}\right]
$$

and

$$ S =
\left[\begin{array}{cc}
10 & 6 \\
6 & 10 \\
\end{array}\right]
$$

_Solution:_

_First $S$:_

$$ |S - \lambda I | =
\begin{vmatrix}
5 - \lambda & 4 \\
4 & 5 - \lambda \\
\end{vmatrix} = \\
(5 - \lambda)(5 - \lambda) - (4)(4) = \\
\lambda^2 - 10\lambda + 25 - 16 = \\
\lambda^2 - 10\lambda + 9 = \\
(\lambda - 9)(\lambda - 1) \to \\
\lambda_1 = 1, \lambda_2 = 9
$$

$$ (S - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{cc}
4 & 4 \\
4 & 4 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}-1\\1\end{bmatrix}
$$

$$ (S - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{cc}
-4 & 4 \\
4 & -4 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}1\\1\end{bmatrix}
$$

$$ q_1 = \frac{x_1}{\|x_1\|}, q_2 = \frac{x_2}{\|x_2\|} $$

$$ \|x_1\| = \sqrt{(-1)^2 + (1)^2} = \sqrt{2} $$

$$ \|x_2\| = \sqrt{(1)^2 + (1)^2} = \sqrt{2} $$

$$ Q =
\frac{1}{\sqrt{2}}
\left[\begin{array}{rr}
-1 & 1 \\
1 & 1 \\
\end{array}\right]
$$

$$ \Lambda =
\left[\begin{array}{cc}
1 & 0 \\
0 & 9 \\
\end{array}\right]
$$

$$ \sqrt{\Lambda} =
\left[\begin{array}{cc}
1 & 0 \\
0 & 3 \\
\end{array}\right]
$$

$$ Q\sqrt{\Lambda}Q^{\mathbf{T}} =
\frac{1}{\sqrt{2}}
\frac{1}{\sqrt{2}}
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
\end{array}\right] = \\
\frac{1}{2}
\left[\begin{array}{rr}
-1 & 3 \\
1 & 3 \\
\end{array}\right]
\left[\begin{array}{rr}
-1 & 1 \\
1 & 1 \\
\end{array}\right] = \\
\frac{1}{2}
\left[\begin{array}{rr}
4 & 2 \\
2 & 4 \\
\end{array}\right] =
\left[\begin{array}{rr}
2 & 1 \\
1 & 2 \\
\end{array}\right] = A
$$

_Second $S$:_

$$ S =
\left[\begin{array}{cc}
10 & 6 \\
6 & 10 \\
\end{array}\right]
$$

$$ |S - \lambda I| =
\begin{vmatrix}
10 - \lambda & 6 \\
6 & 10 - \lambda \\
\end{vmatrix} = \\
(10 - \lambda)(10 - \lambda) - (6)(6) = \\
\lambda^2 - 20\lambda + 100 - 36 = \\
\lambda^2 - 20\lambda + 64 = \\
(\lambda - 16)(\lambda - 4) \to \\
\lambda_1 = 4, \lambda_2 = 16
$$

$$ (S - \lambda_1)x_1 = \mathbf{0} \to \\
\left[\begin{array}{cc}
6 & 6 \\
6 & 6 \\
\end{array}\right]
\begin{bmatrix}{}x_{11}\\x_{12}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_1 = \begin{bmatrix}{}-1\\1\end{bmatrix}
$$

$$ (S - \lambda_2)x_2 = \mathbf{0} \to \\
\left[\begin{array}{cc}
-6 & 6 \\
6 & -6 \\
\end{array}\right]
\begin{bmatrix}{}x_{21}\\x_{22}\end{bmatrix} =
\begin{bmatrix}{}0\\0\end{bmatrix} \to
x_2 = \begin{bmatrix}{}1\\1\end{bmatrix}
$$

$$ q_1 = \frac{x_1}{\|x_1\|}, q_2 = \frac{x_2}{\|x_2\|} $$

$$ \|x_1\| = \sqrt{(-1)^2 + (1)^2} = \sqrt{2} $$

$$ \|x_2\| = \sqrt{(1)^2 + (1)^2} = \sqrt{2} $$

$$ Q =
\frac{1}{\sqrt{2}}
\left[\begin{array}{rr}
-1 & 1 \\
1 & 1 \\
\end{array}\right]
$$

$$ \Lambda =
\left[\begin{array}{cc}
4 & 0 \\
0 & 16 \\
\end{array}\right]
$$

$$ \sqrt{\Lambda} =
\left[\begin{array}{cc}
2 & 0 \\
0 & 4 \\
\end{array}\right]
$$

$$ Q\sqrt{\Lambda}Q^{\mathbf{T}} =
\frac{1}{\sqrt{2}}
\frac{1}{\sqrt{2}}
\left[\begin{array}{rr}
-1 & 1 \\
1 & 1 \\
\end{array}\right]
\left[\begin{array}{cc}
2 & 0 \\
0 & 4 \\
\end{array}\right]
\left[\begin{array}{rr}
-1 & 1 \\
1 & 1 \\
\end{array}\right] = \\
\frac{1}{2}
\left[\begin{array}{rr}
-2 & 4 \\
2 & 4 \\
\end{array}\right]
\left[\begin{array}{rr}
-1 & 1 \\
1 & 1 \\
\end{array}\right] = \\
\frac{1}{2}
\left[\begin{array}{rr}
6 & 2 \\
2 & 6 \\
\end{array}\right] =
\left[\begin{array}{cc}
3 & 1 \\
1 & 3 \\
\end{array}\right] = A
$$

23. You may have seen the equation for an ellipse as $x^2/a^2 + y^2/b^2 = 1$.
    What are $a$ and $b$ when the equation is written
    $\lambda_1x^2 + \lambda_2y^2 = 1$? The ellipse $9x^2 + 4y^2 = 1$ has axes
    with half-lengths $a =$ ____ and $b =$ ____.

_Solution:_

_What are $a$ and $b$ when the equation is written
$\lambda_1x^2 + \lambda_2y^2 = 1$?:_

Consider the standard ellipse formula:

$$ \frac{x^2}{a^2} + \frac{y^2}{b^2} = 1 $$

And then the $\lambda$ equation:

$$ \lambda_1x^2 + \lambda^2y^2 = 1 $$

Then $a^2 = \dfrac{1}{\lambda_1}, b^2 = \dfrac{1}{\lambda_2}$, and thus
$a = \dfrac{1}{\sqrt{\lambda_1}}, b = \dfrac{1}{\sqrt{\lambda_2}}$.

_The ellipse $9x^2 + 4y^2 = 1$ has axes with half-lengths $a =$ (?) and $b =$
(?):_

$$ a = \frac{1}{\sqrt{9}}, b = \frac{1}{\sqrt{4}} \to a = \frac{1}{3}, b = \frac{1}{2} $$

24. Draw the tilted ellipse $x^2 + xy + y^2 = 1$ and find the half-lengths of
    its axes from the eigenvalues of the corresponding matrix $S$.

_Solution:_

Drawing Omitted.

Recall the standard formula for a standard $2 \times 2$ symmetric matrix $S$:

$$ S =
\left[\begin{array}{cc}
a & b \\
b & c \\
\end{array}\right]
$$

$$ x^{\mathbf{T}}Sx = ax^2 + 2bxy + cy^2 $$

Matching this to the given equation, we have:

$$ a = 1, b = \dfrac{1}{2}, c = 1 $$

Thus our evaluated $S$ is:

$$ S =
\left[\begin{array}{cc}
1 & \frac{1}{2} \\
\frac{1}{2} & 1 \\
\end{array}\right]
$$

$$ |S - \lambda I| =
\begin{vmatrix}
1 - \lambda & \frac{1}{2} \\
\frac{1}{2} & 1 - \lambda \\
\end{vmatrix} = \\
(1 - \lambda)(1 - \lambda) - \left(\frac{1}{2}\right)\left(\frac{1}{2}\right) = \\
\lambda^2 - 2\lambda + 1 - \frac{1}{4} = \\
\lambda^2 - 2\lambda + \frac{3}{4} = \\
4\lambda^2 - 8\lambda + 3 = \\
(2\lambda - 1)(2\lambda - 3) \to \\
\lambda_1 = \frac{1}{2}, \lambda_2 = \frac{3}{2} \\
$$

Now, recall the formula from problem 23 for ellipse that we derived as it
relates to the half-lengths, $a$, and $b$:

$$ a = \dfrac{1}{\sqrt{\lambda_1}}, b = \dfrac{1}{\sqrt{\lambda_2}} $$

So, plug in our findings for $\lambda$'s:

$$ a = \dfrac{1}{\sqrt{\dfrac{1}{2}}}, b = \dfrac{1}{\sqrt{\dfrac{3}{2}}} $$

$$ a = \sqrt{2}, b = \sqrt{\frac{2}{3}}$$

These are our half-lengths.

25. With positive pivots in $D$, the factorization $S = LDL^{\mathbf{T}}$
    becomes $L\sqrt{D}\sqrt{D}L^{\mathbf{T}}$. (Square roots of the pivots give
    $D = \sqrt{D}\sqrt{D}$.) Then $C = \sqrt{D}L^{\mathbf{T}}$ yields the
    _Cholesky factorization_ $A = C^{\mathbf{T}}C$ which is "symmetrized $LU$":

From

$$ C =
\left[\begin{array}{cc}
3 & 1 \\
0 & 2 \\
\end{array}\right]
$$

find $S$.

From

$$ S =
\left[\begin{array}{cc}
4 & 8 \\
8 & 25 \\
\end{array}\right]
$$

find $C = \textbf{chol}(S)$.

Omitted.

26. In the Cholesky factoriztion $S = C^{\mathbf{T}}C$, with
    $C = \sqrt{D}L^{\mathbf{T}}$, the square roots of the pivots are on the
    diagonal of $C$. Find $C$ (upper triangular) for

$$ S =
\left[\begin{array}{ccc}
9 & 0 & 0 \\
0 & 1 & 2 \\
0 & 2 & 8 \\
\end{array}\right]
$$

and

$$ S =
\left[\begin{array}{ccc}
1 & 1 & 1 \\
1 & 2 & 2 \\
1 & 2 & 7 \\
\end{array}\right]
$$

Omitted.

27. The symmetric factorization $S = LDL^{\mathbf{T}}$ means that
    $x^{\mathbf{T}}Sx = x^{\mathbf{T}}LDL^{\mathbf{T}}x$:

$$
\left[\begin{array}{cc}
x & y \\
\end{array}\right]
\left[\begin{array}{cc}
a & b \\
b & c \\
\end{array}\right]
\begin{bmatrix}{}x\\y\end{bmatrix} =
\left[\begin{array}{cc}
x & y \\
\end{array}\right]
\left[\begin{array}{cc}
1 & 0 \\
\frac{b}{a} & 1 \\
\end{array}\right]
\left[\begin{array}{cc}
a & 0 \\
0 & \frac{(ac - b^2)}{a} \\
\end{array}\right]
\left[\begin{array}{cc}
1 & \frac{b}{a} \\
0 & 1 \\
\end{array}\right]
\begin{bmatrix}{}x\\y\end{bmatrix}
$$

The left side is $ax^2 + 2bxy + cy^2$. The right side is
$a\left(x + \dfrac{b}{a}y\right)^2 +$ ____ $y^2$. The second pivot completes the
square! Test with $a = 2, b = 4, c = 10$.

_Solution:_

$$ \frac{ac - b^2}{a}y^2 $$

28. Without multiplying
    $S = \left[\begin{array}{rr}\cos\theta & -\sin\theta \\\sin\theta & \cos\theta \\\end{array}\right]\left[\begin{array}{cc}2 & 0 \\0 & 5 \\\end{array}\right]\left[\begin{array}{rr}\cos\theta & \sin\theta \\-\sin\theta & \cos\theta \\\end{array}\right]$,
    find

a. the determinant of $S$

_Solution:_

The product of the $\lambda$'s of $\Lambda$: $(2)(5) = 10$

b. the eigenvalues of $S$

_Solution:_

$$ 2, 5 $$

c. the eigenvectors of $S$

_Solution:_

$$
\begin{bmatrix}{}\cos\theta\\\sin\theta\end{bmatrix},
\begin{bmatrix}{}-\sin\theta\\\cos\theta\end{bmatrix}
$$

d. a reason why $S$ is symmetric positive definite.

_Solution:_

$\lambda_1 = 2 > 0, \lambda_2 = 5 > 0$

29. For $F_1(x, y) = \dfrac{1}{4}x^4 + x^2y + y^2$ and
    $F_2(x, y) = x^3 + xy - x$ find the second derivative matrices $S_1$ and
    $S_2$:

**Test for minimum**

$$ S =
\left[\begin{array}{cc}
\frac{\partial^2F}{\partial x^2} & \frac{\partial^2F}{\partial x\partial y} \\
\frac{\partial^2F}{\partial y\partial x} & \frac{\partial^2F}{\partial y^2} \\
\end{array}\right]
$$

is positive definite

$S_1$ is positive definite so $F_1$ is concave up (= convex). Find the minimum
point of $F_1$. _Find the saddle point of_ $F_2$ (look only where first
derivatives are zero).

Omitted.

30. The graph of $z = x^2 + y^2$ is a bowl opening upward. _The graph_ of
    $z = x^2 - y^2$ is _a saddle_. The graph of $z = -x^2 - y^2$ is a bowl
    opening downward. What is a test on $a, b, c$ for $z = ax^2 + 2bxy + cy^2$
    to have a saddle point at $(x, y) = (0, 0)$?

_Solution:_

The given problem statement indicates the standard $2 \times 2$ matrix $S$ we
have used throughout this section:

$$ S =
\left[\begin{array}{cc}
a & b \\
b & c \\
\end{array}\right]
$$

If we have a saddle point, this means that $S$ is not positive definite, and
thus it's determinant is $< 0$:

$$
(a)(c) - (b)(b) < 0  \to \\
ac - b^2 < 0 \to \\
ac < b^2
$$

This inequality holds when $S$ is not positive definite, and can be utilized to
determine if there is a saddle point.

31. Which values of $c$ give a bowl and which $c$ give a saddle point for the
    graph of $z = 4x^2 + 12xy + cy^2$? Describe this graph at the borderline
    value of $c$.

**The Minimum of a Function $F(x, y, z)$**

What tests would you expect for a minimum point? First come zero slopes:

**First derivatives are zero**

$$ \frac{\partial F}{\partial x} = \frac{\partial F}{\partial y} = \frac{\partial F}{\partial z} = \mathbf{0} $$

at the minimum point.

Next comes the linear algebra version of the actual calculus test
$\dfrac{d^2f}{dx^2} > 0$:

**Second derivative matrix $S$ is positive definite**

$$ S =
\left[\begin{array}{ccc}
F_{xx} & F_{xy} & F_{xz} \\
F_{yx} & F_{yy} & F_{yz} \\
F_{zx} & F_{zy} & F_{zz} \\
\end{array}\right]
$$

Here
$F_{xy} = \dfrac{\partial}{\partial x}\left(\dfrac{\partial F}{\partial y}\right) = \dfrac{\partial}{\partial y}\left(\dfrac{\partial F}{\partial x}\right) = F_{yx}$
is a "mixed" second derivative.

Omitted.
