Page 258

# 5.1 The Properties of Determinants

---

Page 258

1. The **determinant** of
   $A = \left[\begin{array}{cc}a & b \\c & d \\\end{array}\right]$. Singular
   matrix $A = \left[\begin{array}{cc}a & xa \\c & xc \\\end{array}\right]$ has
   $\det = \mathbf{0}$.

2. **Row exchange reverses signs**
   $PA = \left[\begin{array}{cc}0 & 1 \\1 & 0 \\\end{array}\right]\left[\begin{array}{cc}a & b \\c & d \\\end{array}\right] = \left[\begin{array}{cc}c & d \\a & b \\\end{array}\right]$
   has $\det PA = bc - ad = -\det A$.

3. The determinant of
   $\left[\begin{array}{cc}xa + yA & xb + yB \\c & d \\\end{array}\right]$ is
   $x(ad - bc)+ y(Ad - Bc)$. **Det is linear in row 1 by itself.**

4. **Elimination**
   $EA = \left[\begin{array}{cc}a & b \\0 & d - \dfrac{c}{a}b\end{array}\right]$
   $\det EA = a\left(d - \dfrac{c}{a}b\right) =$ **product of pivots**
   $= \det A$.

5. If $A$ is $n$ by $n$ then $1, 2, 3, 4$ remain true: $\det = \mathbf{0}$ when
   $A$ is singular, $\det$ reverses sign when rows are exchanged, $\det$ is
   linear in row $1$ by itself, $\det =$ product of the pivots. Always
   $\det BA = (\det B)(\det A)$ and $\det A^{\mathbf{T}} = \det A$. This is an
   amazing number.

---

Page 264

**REVIEW OF THE KEY IDEAS**

1. The determinant is defined by $\det I = 1$, sign reversal, and linearity in
   each row.

2. After elimination $\det A$ is $\pm$ (product of the pivots).

3. The determinant is zero exactly when $A$ is not invertible.

4. Two remarkable properties are $\det AB = (\det A)(\det B)$ and
   $\det A^{\mathbf{T}} = \det A$.

---

Page 269

## 5.2 Permutations and Cofactors

1. $2$ by $2$: $ad - bc$ has $2!$ terms with $\pm$ signs. $n$ by $n$: $\det A$
   adds $n!$ terms with $\pm$ signs.

2. For $n = 3$, $\det A$ adds $3! = 6$ terms. Two terms are
   $+a_{12}a_{23}a_{31}$ and $-a{13}a_{22}a_{31}$. Rows 1, 2, 3 and columns 1,
   2, 3 appear once in each term.

3. That minus sign came because the column order $3, 2, 1$ needs one exchange to
   recover $1, 2, 3$.

4. The six terms include
   $+a_{11}a_{22}a_{33} - a_{11}a_{23}a_{32} = a_{11}(a_{22}a_{33} - a_{23}a_{32}) = a_{11}(\text{cofactor } C_{11})$

5. Always $\det A = a_{11}C_{11} + a_{12}C_{12} + \cdots + a_{1n}C_{1n}$.
   Cofactors are determinants of size $n - 1$.

---

Page 270

$$ (\det P)(\det A) = (\det L)(\det U) \text{ gives } \det A = \pm(d_1d_2 \cdots d_n) $$

---

Page 270

**Pivots from determinants**

The $k$th pivot is

$$ d_k = \frac{d_1d_2 \cdots d_k}{d_1d_2 \cdots d_{k - 1}} = \frac{\det A_k}{\det A_{k - 1}} $$

---

Page 272

$\det A =$ sum of all $n!$ column permutations
$P = (\alpha, \beta, \dots, \omega)$

$$ = \sum(\det P)a_{1\alpha}a_{2\beta} \cdots a_{n\omega} = \textbf{BIG FORMULA} $$

---

Page 275

The determinant is the dot product of any row $i$ of $A$ with its cofactors
using other rows:

**COFACTOR FORMULA**

$$ \det A = a_{i1}C_{i1} + a_{i2}C_{i2} + \cdots + a_{in}C_{in} $$

Each cofactor $C_{ij}$ (order $n - 1$, without row $i$ and column $j$) includes
its correct sign:

**Cofactor**

$$ C_{ij} = (-1)^{i + j}\det M_{ij} $$

---

Page 276

**REVIEW OF THE KEY IDEAS**

1. With no row exchanges, $\det A = (\textit{product of pivots})$. In the upper
   left corner of $A$,
   $\det A_k = (\textit{product of the first } k \textit{pivots})$.

2. Every term in the big formula (8) uses each row and column once. Half of the
   $n!$ terms have plus signs (when $\det P = + 1$) and half have minus signs.

3. The cofactor $C_{ij}$ is $(-1)^{i + j}$ times the smaller determinant that
   omits row $i$ and column $j$ (because $a_{ij}$ uses that row and column).

4. The determinant is the dot product of any row of $A$ with its row of
   cofactors. When a row of $A$ has a lot of zeros, we only need a few
   cofactors.

---

Page 284

## 5.3 Cramer's Rule, Inverses, and Volumes

---

Page 284

1. $A^{-1}$ equals $\dfrac{C^{\mathbf{T}}}{\det A}$. Then $(A^{-1})_{ij} =$
   cofactor $C_{ji}$ divided by the determinant of $A$.

2. **Cramer's Rule** computes $x = A^{-1}b$ from
   $x_j = \dfrac{\det(A \text{ with columns } j \text{ changed to } b)}{\det A}$.

3. **Area of parallelogram** $= |ad - bc|$ if the four corners are
   $(0, 0), (a, b), (c, d)$, and $(a + c, b + d)$.

4. **Volume of box** $= |\det A|$ if the rows of $A$ (or the columns of $A$)
   give the sides of the box.

5. The **cross product** $w = u \times v$ is
   $\det\begin{vmatrix}i & j & k \\ u_1 & u_2 & u_3 \\ v_1 & v_2 & v_3 \end{vmatrix}$.
   Notice $v \times u$ = -(u \times v)$. $w_1, w_2, w_3$ are cofactors of row
   $1$. Notice $w^{\mathbf{T}}u = 0$ and $w^{\mathbf{T}}v = 0$.

---

Page 284

**Product rule**

$$ (\det A)(x_1) = \det B_1 \quad \text{or} \quad x_1 = \frac{\det B_1}{\det A} $$

---

Page 285

**CRAMER'S RULE**

If $\det A$ is not zero, $Ax = b$ is solved by determinants:

$$ x_1 = \frac{\det B_1}{\det A} \quad x_2 = \frac{\det B_2}{\det A} \quad \cdots \quad x_n = \frac{\det B_n}{\det A} $$

The matrix $B_j$ has the $j$th column of $A$ replaced by the vector $b$.

---

Page 286

The $i, j$ entry of $A^{-1}$ is the cofactor $C_{ji}$ (not $C_{ij}$) divided by
$\det A$:

**FORMULA FOR $A^{-1}$**

$$ (A^{-1})_{ij} = \frac{C_{ji}}{\det A} \quad \text{and} \quad A^{-1} = \frac{C^{\mathbf{T}}}{\det A} $$

---

Page 287

The triangle with corners $(x_1, y_1)$ and $(x_2, y_2)$ and $(x_3, y_3)$ has
$\text{area} = \dfrac{\text{determinant}}{2}$:

**Area of triangle**

$$
\frac{1}{2}
\begin{vmatrix}
x_1 & y_1 & 1 \\
x_2 & y_2 & 1 \\
x_3 & y_3 & 1 \\
\end{vmatrix}
$$

$$
\text{Area} =
\frac{1}{2}
\begin{vmatrix}
x_1 & y_1 \\
x_2 & y_2 \\
\end{vmatrix} \quad \text{when} \quad
(x_3, y_3) = (0, 0)
$$

---

Page 290

**DEFINITION**

The _cross product_ of $u = (u_1, u_2, u_3)$ and $v = (v_1, v_2, v_3)$ is a
vector

$$ u \times v =
\begin{vmatrix}
i & j & k \\
u_1 & u_2 & u_3 \\
v_1 & v_2 & v_3 \\
\end{vmatrix} =
(u_2v_3 - u_3v_2)i + (u_3v_1 - u_1v_3)j + (u_1v_2 - u_2v_1)k
$$

This vector $u \times v$ is perpendicular to $u$ and $v$. The cross product
$v \times u$ is $-(u \times v)$.

---

Page 291

**DEFINITION**

The _cross product_ is a vector with length $\|u\|\|v\||\sin \theta|$. Its
direction is perpendicular to $u$ and $v$. It points "up" or "down" by the right
hand rule.

---

Page 292

**REVIEW OF THE KEY IDEAS**

1. Cramer's Rule solves $Ax = b$ by ratios like
   $x_1 = \dfrac{|B_1|}{|A|} = \dfrac{|ba_2 \cdots a_n|}{|A|}$.

2. When $C$ is the cofactor matrix for $A$, the inverse is
   $A^{-1} = \dfrac{C^{\mathbf{T}}}{\det A}$.

3. The volume of a box is $|\det A|$, when the box edges are the rows of $A$.

4. Area and volume are needed to change variables in double and triple
   integrals.

5. In $\R^3$, the cross product $u \times v$ is perpendicular to $u$ and $v$.
   Notice $i \times j = k$.
