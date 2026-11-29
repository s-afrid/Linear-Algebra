# Section 1.4 — The Matrix Equation $A\mathbf{x}=\mathbf{b}$

*Linear Algebra and Its Applications, 5th Edition*

The main idea of this section is that the matrix equation $A\mathbf{x}=\mathbf{b}$ asks whether the vector $\mathbf{b}$ can be made by taking a linear combination of the columns of $A$.

## 1. The matrix equation

Suppose

$$
A =
\begin{bmatrix}
1 & 2 \\
3 & 4
\end{bmatrix}
\qquad
\mathbf{x} =
\begin{bmatrix}
x_1 \\
x_2
\end{bmatrix}
\qquad
\mathbf{b} =
\begin{bmatrix}
5 \\
11
\end{bmatrix}
$$

Then

$$
A\mathbf{x}=\mathbf{b}
$$

means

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
\end{bmatrix}
$$

This is equivalent to the system

$$
\begin{aligned}
x_1+2x_2 &= 5 \\
3x_1+4x_2 &= 11
\end{aligned}
$$

So a matrix equation is another way to write a system of linear equations.

## 2. Matrix-vector multiplication

Let $A$ be an $m \times n$ matrix, and let $\mathbf{x}$ be a vector in $\mathbb{R}^n$. The product $A\mathbf{x}$ is a vector in $\mathbb{R}^m$.

If the columns of $A$ are $\mathbf{a}_1,\mathbf{a}_2,\ldots,\mathbf{a}_n$, then

$$
A\mathbf{x}
=
x_1\mathbf{a}_1+x_2\mathbf{a}_2+\cdots+x_n\mathbf{a}_n
$$

This is the **column-vector rule**: multiply each column of $A$ by the matching entry of $\mathbf{x}$, then add the resulting vectors.

The **row-vector rule** calculates each entry of $A\mathbf{x}$ by taking the dot product of a row of $A$ with $\mathbf{x}$. Both rules give the same result.

### Example using the column-vector rule

$$
A =
\begin{bmatrix}
2 & 3 & 4 \\
1 & 5 & 3 \\
6 & 2 & 8
\end{bmatrix}
\qquad
\mathbf{x} =
\begin{bmatrix}
x_1 \\
x_2 \\
x_3
\end{bmatrix}
$$

Therefore,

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
\end{bmatrix}
$$

### Example using the row-vector rule

For the same matrix,

$$
A\mathbf{x}
=
\begin{bmatrix}
2x_1+3x_2+4x_3 \\
x_1+5x_2+3x_3 \\
6x_1+2x_2+8x_3
\end{bmatrix}
$$

## 3. The matrix equation and the vector equation

For a matrix whose columns are $\mathbf{a}_1,\ldots,\mathbf{a}_n$, the equation $A\mathbf{x}=\mathbf{b}$ can be written as

$$
x_1\mathbf{a}_1+x_2\mathbf{a}_2+\cdots+x_n\mathbf{a}_n
=
\mathbf{b}
$$

This is the corresponding **vector equation**.

The unknown entries of $\mathbf{x}$ are the weights used to combine the columns of $A$.

## 4. When does $A\mathbf{x}=\mathbf{b}$ have a solution?

The equation has a solution exactly when $\mathbf{b}$ is a linear combination of the columns of $A$.

In other words,

$$
\mathbf{b}
\in
\mathrm{Span}\{\mathbf{a}_1,\ldots,\mathbf{a}_n\}
$$

To test whether a solution exists for a particular $\mathbf{b}$, row reduce the augmented matrix

$$
\left[
\begin{array}{c|c}
A & \mathbf{b}
\end{array}
\right]
$$

If row reduction produces a row that represents $0=c$, where $c$ is nonzero, the system is inconsistent and has no solution.

## 5. Theorem 4 — When the columns of a matrix span $\mathbb{R}^m$

Let $A$ be an $m \times n$ matrix. The following statements are logically equivalent:

1. For each $\mathbf{b}$ in $\mathbb{R}^m$, the equation $A\mathbf{x}=\mathbf{b}$ has a solution.
2. Each $\mathbf{b}$ in $\mathbb{R}^m$ is a linear combination of the columns of $A$.
3. The columns of $A$ span $\mathbb{R}^m$.
4. $A$ has a pivot position in every row.

The four statements are either all true or all false.

**Main conclusion:**

$$
\boxed{
\text{A has a pivot in every row}
\iff
\text{The columns of A span }\mathbb{R}^m
}
$$

A pivot in every row does not necessarily mean a pivot in every column.

This theorem concerns the coefficient matrix $A$. It says that if $A$ has a pivot in every row, then $A\mathbf{x}=\mathbf{b}$ is consistent for every possible right-hand-side vector $\mathbf{b}$ in $\mathbb{R}^m$.

## 6. The identity matrix

An identity matrix is a square matrix with ones on its main diagonal and zeros everywhere else. For example,

$$
I_3 =
\begin{bmatrix}
1 & 0 & 0 \\
0 & 1 & 0 \\
0 & 0 & 1
\end{bmatrix}
$$

For every vector $\mathbf{x}$ in $\mathbb{R}^n$,

$$
I_n\mathbf{x}=\mathbf{x}
$$

Multiplication by the identity matrix leaves a vector unchanged.

## 7. Theorem 5 — Properties of matrix-vector multiplication

Let $A$ be an $m \times n$ matrix, let $\mathbf{u}$ and $\mathbf{v}$ be vectors in $\mathbb{R}^n$, and let $c$ be a scalar.

**Property (a):**

$$
A(\mathbf{u}+\mathbf{v})
=
A\mathbf{u}+A\mathbf{v}
$$

A matrix distributes over the sum of two vectors.

**Property (b):**

$$
A(c\mathbf{u})
=
c(A\mathbf{u})
$$

A scalar can be multiplied into the vector before matrix multiplication, or taken outside the matrix-vector product.

## 8. Numerical note

The section notes that computer memory layout can affect which way of computing $A\mathbf{x}$ is more efficient:

- Fortran stores matrices by columns, so the column-vector rule is convenient.
- C stores matrices by rows, so the row-vector rule is convenient.

The mathematical result is the same; the difference is related to computational efficiency.

## 9. Quick revision table

| Concept | Key idea |
|---|---|
| Matrix equation | $A\mathbf{x}=\mathbf{b}$ |
| Matrix-vector product | A linear combination of the columns of $A$ |
| Vector equation | $x_1\mathbf{a}_1+\cdots+x_n\mathbf{a}_n=\mathbf{b}$ |
| Solution exists | $\mathbf{b}$ belongs to the span of the columns of $A$ |
| Theorem 4 | A pivot in every row iff the columns span $\mathbb{R}^m$ |
| Identity matrix | $I_n\mathbf{x}=\mathbf{x}$ |
| Theorem 5(a) | $A(\mathbf{u}+\mathbf{v})=A\mathbf{u}+A\mathbf{v}$ |
| Theorem 5(b) | $A(c\mathbf{u})=c(A\mathbf{u})$ |

## 10. Check your understanding

- [ ] Explain what $A\mathbf{x}=\mathbf{b}$ represents.
- [ ] Calculate $A\mathbf{x}$ using the column-vector rule.
- [ ] Calculate $A\mathbf{x}$ using the row-vector rule.
- [ ] Explain why $A\mathbf{x}=\mathbf{b}$ is a linear-combination question.
- [ ] State all four equivalent parts of Theorem 4.
- [ ] Explain why a pivot in every row guarantees a solution for every $\mathbf{b}$ in $\mathbb{R}^m$.
- [ ] Explain what the identity matrix does.
- [ ] Apply both properties in Theorem 5.
