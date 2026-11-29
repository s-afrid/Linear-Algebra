# Section 1.4 --- The Matrix Equation $A\mathbf{x}=\mathbf{b}$

Based on *Linear Algebra and Its Applications, 5th Edition*, Section
1.4.

The central idea is:

**A matrix equation is another way of expressing a linear combination of
the columns of a matrix.**

## 1. The matrix equation $A\mathbf{x}=\mathbf{b}$

Suppose

$$
A=\begin{bmatrix}1&2\\3&4\end{bmatrix},\qquad
\mathbf{x}=\begin{bmatrix}x_1\\x_2\end{bmatrix},\qquad
\mathbf{b}=\begin{bmatrix}5\\11\end{bmatrix}.
$$

The matrix equation is $A\mathbf{x}=\mathbf{b}$. Expanding the
multiplication gives

$$
\begin{bmatrix}1&2\\3&4\end{bmatrix}
\begin{bmatrix}x_1\\x_2\end{bmatrix}
=
\begin{bmatrix}5\\11\end{bmatrix},
$$

which is equivalent to

$$
\begin{aligned}
x_1+2x_2&=5,\\
3x_1+4x_2&=11.
\end{aligned}
$$

A matrix equation therefore represents a system of linear equations.

## 2. Matrix-vector multiplication

If $A$ is an $m\times n$ matrix and $\mathbf{x}\in\mathbb{R}^n$, then
$A\mathbf{x}$ is a vector in $\mathbb{R}^m$.

Write the columns of $A$ as
$\mathbf{a}_1,\mathbf{a}_2,\ldots,\mathbf{a}_n$. Then

$$
A\mathbf{x}
=x_1\mathbf{a}_1+x_2\mathbf{a}_2+\cdots+x_n\mathbf{a}_n.
$$

This is the **column-vector rule**: multiply each column by the
corresponding entry of $\mathbf{x}$, then add the resulting vectors.

The **row-vector rule** calculates each entry of $A\mathbf{x}$ by taking
the dot product of a row of $A$ with $\mathbf{x}$. Both rules give the
same result.

## 3. Matrix equation and vector equation

For

$$
A=\begin{bmatrix}1&2\\3&4\end{bmatrix},
$$

the matrix equation $A\mathbf{x}=\mathbf{b}$ can be written as

$$
x_1\begin{bmatrix}1\\3\end{bmatrix}
+x_2\begin{bmatrix}2\\4\end{bmatrix}
=\mathbf{b}.
$$

The columns of $A$ are the vectors being combined. Solving the matrix
equation means finding coefficients that combine those columns to
produce $\mathbf{b}$.

## 4. When does a solution exist?

The equation $A\mathbf{x}=\mathbf{b}$ has a solution if and only if
$\mathbf{b}$ is a linear combination of the columns of $A$.
Equivalently,

$$
\mathbf{b}\in\text{Span}\{\mathbf{a}_1,\ldots,\mathbf{a}_n\}.
$$

To test whether a solution exists, row reduce the augmented matrix

$$
[A\mid\mathbf{b}].
$$

If row reduction produces a contradictory row, such as
$[0\ \cdots\ 0\mid c]$ with $c\ne0$, the equation has no solution.

## 5. Theorem 4 --- When the columns span the whole output space

Let $A$ be an $m\times n$ matrix. The following four statements are
logically equivalent:

1.  For each $\mathbf{b}\in\mathbb{R}^m$, the equation
    $A\mathbf{x}=\mathbf{b}$ has a solution.
2.  Each $\mathbf{b}\in\mathbb{R}^m$ is a linear combination of the
    columns of $A$.
3.  The columns of $A$ span $\mathbb{R}^m$.
4.  $A$ has a pivot position in every row.

All four statements are either true together or false together.

**Central rule:**

$$
\text{Pivot in every row}
\iff
\text{Columns span }\mathbb{R}^m.
$$

A pivot in every row does not necessarily mean a pivot in every column.

## 6. Theorem 5 --- Properties of matrix-vector multiplication

Let $A$ be an $m\times n$ matrix, let
$\mathbf{u},\mathbf{v}\in\mathbb{R}^n$, and let $c$ be a scalar.

**Property (a):**

$$
A(\mathbf{u}+\mathbf{v})=A\mathbf{u}+A\mathbf{v}.
$$

Matrix multiplication distributes over vector addition.

**Property (b):**

$$
A(c\mathbf{u})=c(A\mathbf{u}).
$$

A scalar can be multiplied into the vector before matrix multiplication
or factored out after multiplication.

## 7. Identity matrix

An identity matrix is a square matrix with ones on its main diagonal and
zeros everywhere else. For example,

$$
I_3=\begin{bmatrix}
1&0&0\\
0&1&0\\
0&0&1
\end{bmatrix}.
$$

For every $\mathbf{x}\in\mathbb{R}^n$,

$$
I_n\mathbf{x}=\mathbf{x}.
$$

The identity matrix leaves a vector unchanged.

## 8. Numerical note

The textbook notes that how a computer stores matrix data can influence
the efficient way to calculate $A\mathbf{x}$:

-   Fortran stores matrices by columns, making column-based calculations
    convenient.
-   C stores matrices by rows, making row-based calculations convenient.

The mathematical result is the same; the difference concerns
computational efficiency.

## 9. Quick revision table

  -----------------------------------------------------------------------------------------
  Concept                             Remember
  ----------------------------------- -----------------------------------------------------
  Matrix equation                     $A\mathbf{x}=\mathbf{b}$

  Matrix-vector product               Linear combination of the columns of $A$

  Vector equation                     $x_1\mathbf{a}_1+\cdots+x_n\mathbf{a}_n=\mathbf{b}$

  Solution exists                     $\mathbf{b}$ belongs to the span of the columns

  Theorem 4                           Pivot in every row iff columns span $\mathbb{R}^m$

  Theorem 5(a)                        Matrix multiplication distributes over addition

  Theorem 5(b)                        Scalar can be factored out

  Identity matrix                     $I_n\mathbf{x}=\mathbf{x}$
  -----------------------------------------------------------------------------------------

## 10. Revision checklist

-   [ ] Calculate a matrix-vector product using both methods.
-   [ ] Convert a matrix equation into a vector equation.
-   [ ] Explain why matrix multiplication represents a linear
    combination of columns.
-   [ ] Determine whether $A\mathbf{x}=\mathbf{b}$ has a solution.
-   [ ] Recall all four equivalent statements of Theorem 4.
-   [ ] Apply both properties in Theorem 5.
-   [ ] Explain what an identity matrix does.
