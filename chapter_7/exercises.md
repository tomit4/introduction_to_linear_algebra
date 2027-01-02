Page 381

## Problem Set 7.1

1. What are the ranks $r$ for these matrices with entries $i$ times $j$ and $i$
   plus $j$? Write $A$ and $B$ as the sum of $r$ pieces $uv^{\mathbf{T}}$ of
   rank one. Not requiring
   $u_1^{\mathbf{T}}u_2 = v_1^{\mathbf{T}}v_2 = \mathbf{0}$.

$$ A =
\left[\begin{array}{cccc}
1 & 2 & 3 & 4 \\
2 & 4 & 6 & 8 \\
3 & 6 & 9 & 12 \\
4 & 8 & 12 & 16 \\
\end{array}\right] \quad
B =
\left[\begin{array}{cccc}
2 & 3 & 4 & 5 \\
3 & 4 & 5 & 6 \\
4 & 5 & 6 & 7 \\
5 & 6 & 7 & 8 \\
\end{array}\right]
$$

2. We usually think that the identity matrix $I$ is as simple as possible. But
   why is $I$ complete incompressible? _Draw a rank $5$ flag with a cross_.

3. These flags have rank $2$. Write $A$ and $B$ in any way as
   $u_1v_1^{\mathbf{T}} + u_2v_2^{\mathbf{T}}$.

$$ A_{\text{Sweden}} = A_{\text{Finland}} =
\left[\begin{array}{cccc}
1 & 2 & 1 & 1 \\
2 & 2 & 2 & 2 \\
1 & 2 & 1 & 1 \\
\end{array}\right] \quad
B_{\text{Benin}} =
\left[\begin{array}{ccc}
1 & 2 & 2 \\
1 & 3 & 3 \\
\end{array}\right]
$$

4. Now find the trace and determinant of $BB^{\mathbf{T}}$ and $B^{\mathbf{T}}B$
   in Problem 3. The singular values of $B$ are close to
   $\sigma_1^2 = 28 - \dfrac{1}{14}$ and $\sigma_2^2 = \dfrac{1}{14}$. Is $B$
   compressible or not?

5. Use $[U, S, V] = \text{svd}(A)$ to find two orthogonal pieces
   $\sigma uv^{\mathbf{T}} = A_{\text{Sweden}}$.

6. Find the eigenvalues and the singular values of this $2$ by $2$ matrix $A$.

$$ A =
\left[\begin{array}{cc}
2 & 1 \\
4 & 2 \\
\end{array}\right] \quad \text{with} \quad
A^{\mathbf{T}}A =
\left[\begin{array}{cc}
20 & 10 \\
10 & 5 \\
\end{array}\right] \quad \text{and} \quad
AA^{\mathbf{T}} =
\left[\begin{array}{cc}
5 & 10 \\
10 & 20 \\
\end{array}\right]
$$

The eigenvectors $(1, 2)$ and $(1, -2)$ of $A$ are not orthogonal. How do you
know the eigenvectors $v_1, v_2$ of $A^{\mathbf{T}}A$ are orthogonal? Notice
that $A^{\mathbf{T}}A$ and $AA^{\mathbf{T}}$ have the same eigenvalues ($25$ and
$0$).

7. How does the second form $AV = U\Sigma$ in equation (3) follow from the first
   form $A = U\Sigma V^{\mathbf{T}}$? That is the most famous form of the SVD.

8. The two columns of $AV = U\Sigma$ are $Av_1 = \sigma_1u_1$ and
   $Av_2 = \sigma_2u_2$. So we hope that

$$ Av_1 =
\left[\begin{array}{cc}
1 & 0 \\
1 & 1 \\
\end{array}\right]
\begin{bmatrix}{}\sigma_1\\1\end{bmatrix} =
\sigma_1\begin{bmatrix}{}1\\\sigma_1\end{bmatrix} \quad \text{and} \quad
\left[\begin{array}{cc}
1 & 0 \\
1 & 1 \\
\end{array}\right]
\begin{bmatrix}{}1\\-\sigma_1\end{bmatrix} =
\sigma_2\begin{bmatrix}{}\sigma_1\\-1\end{bmatrix}
$$

The first needs $\sigma_1 + 1 = \sigma_1^2$ and the second needs
$1 - \sigma_1 = -\sigma_2$. Are those true?

9. Omitted (NO MATLAB).
