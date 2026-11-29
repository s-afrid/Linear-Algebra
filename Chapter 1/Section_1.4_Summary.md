# Section 1.4 — The Matrix Equation $A\mathbf{x}=\mathbf{b}$

*Linear Algebra and Its Applications, 5th Edition*

The central idea of this section is that $A\mathbf{x}=\mathbf{b}$ asks whether $\mathbf{b}$ can be written as a linear combination of the columns of $A$.

## 1. The matrix equation

Suppose

$$
A=
\begin{bmatrix}
1 & 2 \\
3 & 4
\end{bmatrix},
\qquad
\mathbf{x}=
\begin{bmatrix}
x_1 \\
x_2
\end{bmatrix},
\qquad
\mathbf{b}=
\begin{bmatrix}
5 \\
11
\end{bmatrix}.
$$

Then the matrix equation is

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

A matrix equation is another way to represent a system of linear equations.

## 2. Matrix-vector multiplication

Let $A$ be an $m\times n$ matrix and let $\mathbf{x}\in\mathbb{R}^n$. Then $A\mathbf{x}\in\mathbb{R}^m$.

If the columns of $A$ are $\mathbf{a}_1,\mathbf{a}_2,\ldots,\mathbf{a}_n$, then

$$
A\mathbf{x}
=
x_1\mathbf{a}_1+x_2\mathbf{a}_2+\cdots+x_n\mathbf{a}_n.
$$

This is the **column-vector rule**: multiply each column of $A$ by the corresponding entry of $\mathbf{x}$, then add the resulting vectors.

The **row-vector rule** calculates each entry of $A\mathbf{x}$ by taking the dot product of a row of $A$ with $\mathbf{x}$. Both methods give the same result.

### Example: column-vector rule

$$
A=
\begin{bmatrix}
2 & 3 & 4 \\
1 & 5 & 3 \\
6 & 2 & 8
\end{bmatrix},
\qquad
\mathbf{x}=
\begin{bmatrix}
x_1 \\
x_2 \\
x_3
\end{bmatrix}.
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
\end{bmatrix}.
$$

### Example: row-vector rule

For the same matrix,

$$
A\mathbf{x}
=
\begin{bmatrix}
2x_1+3x_2+4x_3 \\
x_1+5x_2+3x_3 \\
6x_1+2x_2+8x_3
\end{bmatrix}.
$$

## 3. Matrix equation and vector equation

The matrix equation $A\mathbf{x}=\mathbf{b}$ is equivalent to the vector equation

$$
x_1\mathbf{a}_1+x_2\mathbf{a}_2+\cdots+x_n\mathbf{a}_n
=
\mathbf{b},
$$

where $\mathbf{a}_1,\ldots,\mathbf{a}_n$ are the columns of $A$.

The entries of $\mathbf{x}$ are the weights used to combine the columns of $A$.

## 4. When does a solution exist?

The equation $A\mathbf{x}=\mathbf{b}$ has a solution if and only if $\mathbf{b}$ is a linear combination of the columns of $A$.

Equivalently,

$$
\mathbf{b}\in\mathrm{Span}\{\mathbf{a}_1,\ldots,\mathbf{a}_n\}.
$$

To test whether a solution exists for a particular $\mathbf{b}$, row reduce the augmented matrix

$$
\left[
\begin{array}{c|c}
A & \mathbf{b}
\end{array}
\right].
$$

If row reduction produces a contradictory equation $0=c$, where $c\ne0$, the system is inconsistent and has no solution.

## 5. Theorem 4 — When the columns span $\mathbb{R}^m$

Let $A$ be an $m\times n$ matrix. The following four statements are logically equivalent:

1. For each $\mathbf{b}\in\mathbb{R}^m$, the equation $A\mathbf{x}=\mathbf{b}$ has a solution.
2. Each $\mathbf{b}\in\mathbb{R}^m$ is a linear combination of the columns of $A$.
3. The columns of $A$ span $\mathbb{R}^m$.
4. $A$ has a pivot position in every row.

For a given matrix $A$, these statements are either all true or all false.

**Main conclusion:**

$$
\boxed{
\text{$A$ has a pivot in every row}
\iff
\text{the columns of $A$ span }\mathbb{R}^m
}
$$

A pivot in every row does not necessarily mean a pivot in every column. The theorem concerns the coefficient matrix $A$ and guarantees a solution for every possible right-hand-side vector $\mathbf{b}\in\mathbb{R}^m$.

## 6. The identity matrix

An identity matrix is a square matrix with ones on its main diagonal and zeros everywhere else. For example,

$$
I_3=
\begin{bmatrix}
1 & 0 & 0 \\
0 & 1 & 0 \\
0 & 0 & 1
\end{bmatrix}.
$$

For every vector $\mathbf{x}\in\mathbb{R}^n$,

$$
I_n\mathbf{x}=\mathbf{x}.
$$

Multiplication by the identity matrix leaves a vector unchanged.

## 7. Theorem 5 — Properties of matrix-vector multiplication

Let $A$ be an $m\times n$ matrix, let $\mathbf{u},\mathbf{v}\in\mathbb{R}^n$, and let $c$ be a scalar.

**Property (a):**

$$
A(\mathbf{u}+\mathbf{v})=A\mathbf{u}+A\mathbf{v}.
$$

Matrix multiplication distributes over vector addition.

**Property (b):**

$$
A(c\mathbf{u})=c(A\mathbf{u}).
$$

A scalar can be multiplied into the vector before matrix multiplication or factored out after multiplication.

## 8. Numerical note

The section notes that computer memory layout can affect which calculation method is more efficient:

- Fortran stores matrices by columns, making the column-vector rule convenient.
- C stores matrices by rows, making the row-vector rule convenient.

The mathematical result is the same; the difference concerns computational efficiency.

## 9. Quick revision table

| Concept | Key idea |
|---|---|
| Matrix equation | $A\mathbf{x}=\mathbf{b}$ |
| Matrix-vector product | Linear combination of the columns of $A$ |
| Vector equation | $x_1\mathbf{a}_1+\cdots+x_n\mathbf{a}_n=\mathbf{b}$ |
| Solution exists | $\mathbf{b}$ belongs to the span of the columns of $A$ |
| Theorem 4 | Pivot in every row iff columns span $\mathbb{R}^m$ |
| Identity matrix | $I_n\mathbf{x}=\mathbf{x}$ |
| Theorem 5(a) | $A(\mathbf{u}+\mathbf{v})=A\mathbf{u}+A\mathbf{v}$ |
| Theorem 5(b) | $A(c\mathbf{u})=c(A\mathbf{u})$ |

## 10. Revision checklist

- [ ] Explain what $A\mathbf{x}=\mathbf{b}$ represents.
- [ ] Calculate $A\mathbf{x}$ using the column-vector rule.
- [ ] Calculate $A\mathbf{x}$ using the row-vector rule.
- [ ] Explain why solving $A\mathbf{x}=\mathbf{b}$ is a linear-combination question.
- [ ] State all four equivalent parts of Theorem 4.
- [ ] Explain why a pivot in every row guarantees a solution for every $\mathbf{b}\in\mathbb{R}^m$.
- [ ] Explain what the identity matrix does.
- [ ] Apply both properties in Theorem 5.
