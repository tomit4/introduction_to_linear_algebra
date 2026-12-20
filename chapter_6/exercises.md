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
