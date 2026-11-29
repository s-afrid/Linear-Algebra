# Section 1.4 — The Matrix Equation $A\mathbf{x}=\mathbf{b}$

Based on *Linear Algebra and Its Applications, 5th Edition*, Section 1.4.

The central idea of this section is:

**The equation $A\mathbf{x}=\mathbf{b}$ has a solution if and only if $\mathbf{b}$ is a linear combination of the columns of $A$.**

## 1. The matrix equation

Suppose

$$
A =
\begin{bmatrix}
1 & 2 \\
3 & 4
\end{bmatrix},
\qquad
\mathbf{x} =
\begin{bmatrix}
x_1 \\
x_2
\end{bmatrix},
\qquad
\mathbf{b} =
\begin{bmatrix}
5 \\
11
\end{bmatrix}.
$$

The matrix equation is

$$
A\mathbf{x}=\mathbf{b}.
$$

Expanding the multiplication gives

$$
\begin{bmatrix}
1 & 2 \\
3 & 4
\end{bmatrix}
\begin{bmatrix}
x_1 \\
x_2
\end{bmatrix}
=
\begin{bmatrix}
5 \\
11
\end{bmatrix}.
$$

This is equivalent to the system

$$
\begin{aligned}
x_1+2x_2 &= 5, \\
3x_1+4x_2 &= 11.
\end{aligned}
$$

Therefore, a matrix equation is another way to represent a system of linear equations.

## 2. When does a solution exist?

The equation

$$
A\mathbf{x}=\mathbf{b}
$$

has a solution if and only if $\mathbf{b}$ is a linear combination of the columns of $A$.

If the columns of $A$ are $\mathbf{a}_1,\mathbf{a}_2,\ldots,\mathbf{a}_n$, this means

$$
\mathbf{b}
=
x_1\mathbf{a}_1+x_2\mathbf{a}_2+\cdots+x_n\mathbf{a}_n.
$$

Equivalently,

$$
\mathbf{b}\in\text{Span}\{\mathbf{a}_1,\ldots,\mathbf{a}_n\}.
$$

To check whether a solution exists, row reduce the augmented matrix

$$
[A \mid \mathbf{b}].
$$

If row reduction produces a contradictory row such as

$$
\begin{bmatrix}
0 & 0 & \cdots & 0 & \mid & c
\end{bmatrix},
\qquad c\ne 0,
$$

then the equation has no solution.

## 3. Theorem 4 — When the columns span $\mathbb{R}^m$

Let $A$ be an $m\times n$ matrix. The following four statements are logically equivalent. For a particular matrix $A$, they are either all true or all false.

1. For each $\mathbf{b}\in\mathbb{R}^m$, the equation $A\mathbf{x}=\mathbf{b}$ has a solution.
2. Each $\mathbf{b}\in\mathbb{R}^m$ is a linear combination of the columns of $A$.
3. The columns of $A$ span $\mathbb{R}^m$.
4. $A$ has a pivot position in every row.

**Central rule:**

$$
\text{A has a pivot in every row}
\iff
\text{The columns of A span }\mathbb{R}^m.
$$

Important: Theorem 4 is about the **coefficient matrix $A$**, not the augmented matrix $[A\mid\mathbf{b}]$.

A pivot in every row of $A$ guarantees that $A\mathbf{x}=\mathbf{b}$ has a solution for every possible $\mathbf{b}\in\mathbb{R}^m$. It does not require a pivot in every column.

## 4. Computing $A\mathbf{x}$

There are two useful ways to calculate the product of a matrix and a vector.

### Method 1: Column-vector rule

If the columns of $A$ are $\mathbf{a}_1,\ldots,\mathbf{a}_n$, then

$$
A\mathbf{x}
=
x_1\mathbf{a}_1+x_2\mathbf{a}_2+\cdots+x_n\mathbf{a}_n.
$$

Multiply each column by its corresponding entry in $\mathbf{x}$, then add the resulting vectors.

For example,

$$
A =
\begin{bmatrix}
2 & 3 & 4 \\
1 & 5 & 3 \\
6 & 2 & 8
\end{bmatrix},
\qquad
\mathbf{x} =
\begin{bmatrix}
x_1 \\
x_2 \\
x_3
\end{bmatrix}.
$$

Then

$$
A\mathbf{x}
=
x_1
\begin{bmatrix}
2 \\
1 \\
6
\end{bmatrix}
+
x_2
\begin{bmatrix}
3 \\
5 \\
2
\end{bmatrix}
+
x_3
\begin{bmatrix}
4 \\
3 \\
8
\end{bmatrix}.
$$

### Method 2: Row-vector rule

The $i$th entry of $A\mathbf{x}$ is the sum of the products of corresponding entries from row $i$ of $A$ and from $\mathbf{x}$.

For the example above,

$$
A\mathbf{x}
=
\begin{bmatrix}
2x_1+3x_2+4x_3 \\
x_1+5x_2+3x_3 \\
6x_1+2x_2+8x_3
\end{bmatrix}.
$$

Both methods give the same result.

## 5. Identity matrix

An identity matrix is a square matrix with ones on its main diagonal and zeros everywhere else.

For example,

$$
I_3 =
\begin{bmatrix}
1 & 0 & 0 \\
0 & 1 & 0 \\
0 & 0 & 1
\end{bmatrix}.
$$

For every $\mathbf{x}\in\mathbb{R}^n$,

$$
I_n\mathbf{x}=\mathbf{x}.
$$

The identity matrix leaves a vector unchanged.

## 6. Theorem 5 — Properties of the matrix-vector product

If $A$ is an $m\times n$ matrix, $\mathbf{u}$ and $\mathbf{v}$ are vectors in $\mathbb{R}^n$, and $c$ is a scalar, then:

**Property (a):**

$$
A(\mathbf{u}+\mathbf{v})=A\mathbf{u}+A\mathbf{v}.
$$

The matrix product distributes over vector addition.

**Property (b):**

$$
A(c\mathbf{u})=c(A\mathbf{u}).
$$

A scalar can be multiplied into the vector before matrix multiplication or factored out after multiplication.

## 7. Numerical note

The textbook explains that memory layout can affect the efficiency of computing $A\mathbf{x}$:

- Fortran stores a matrix as a set of columns. Column-based computation is convenient.
- C stores matrices by rows. The row-vector rule is convenient.

The mathematical result is the same; the difference is computational efficiency.

## 8. Quick revision table

| Concept | Remember |
|---|---|
| Matrix equation | $A\mathbf{x}=\mathbf{b}$ |
| Matrix-vector product | A linear combination of the columns of $A$ |
| Solution exists | $\mathbf{b}$ is in the span of the columns of $A$ |
| Theorem 4 | A pivot in every row iff the columns span $\mathbb{R}^m$ |
| Column-vector rule | Combine columns using entries of $\mathbf{x}$ as weights |
| Row-vector rule | Compute each output entry using a row dot product |
| Identity matrix | $I_n\mathbf{x}=\mathbf{x}$ |
| Theorem 5(a) | $A(\mathbf{u}+\mathbf{v})=A\mathbf{u}+A\mathbf{v}$ |
| Theorem 5(b) | $A(c\mathbf{u})=c(A\mathbf{u})$ |

## 9. Revision checklist

- [ ] Explain what the matrix equation $A\mathbf{x}=\mathbf{b}$ represents.
- [ ] Explain why a solution exists exactly when $\mathbf{b}$ is a linear combination of the columns of $A$.
- [ ] Recall all four equivalent statements of Theorem 4.
- [ ] Distinguish a pivot in every row of $A$ from a pivot in every row of the augmented matrix.
- [ ] Calculate $A\mathbf{x}$ using the column-vector rule.
- [ ] Calculate $A\mathbf{x}$ using the row-vector rule.
- [ ] Explain what an identity matrix does.
- [ ] Apply both properties in Theorem 5.
