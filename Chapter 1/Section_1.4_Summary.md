# Section 1.4 --- The Matrix Equation $Ax=b$

**Textbook:** *Linear Algebra and Its Applications*, 5th Edition\
**Chapter 1:** Linear Equations in Linear Algebra

## 1. The main idea

A matrix multiplied by a vector can be understood as a **linear
combination of the columns of the matrix**.

Suppose $A$ is an $m\times n$ matrix with columns
$\mathbf a_1,\mathbf a_2,\ldots,\mathbf a_n$, and let

$$
\mathbf x=
\begin{bmatrix}
x_1\\
x_2\\
\vdots\\
x_n
\end{bmatrix}.
$$

Then

$$
A\mathbf x
=
\begin{bmatrix}
\mathbf a_1&\mathbf a_2&\cdots&\mathbf a_n
\end{bmatrix}
\begin{bmatrix}
x_1\\
x_2\\
\vdots\\
x_n
\end{bmatrix}
=
x_1\mathbf a_1+x_2\mathbf a_2+\cdots+x_n\mathbf a_n.
$$

The entries of $\mathbf x$ are the weights used to combine the columns
of $A$.

**Dimension rule:** The product $A\mathbf x$ is defined only when the
number of columns of $A$ equals the number of entries in $\mathbf x$. If
$A$ is $m\times n$, then $\mathbf x$ must have $n$ entries, and the
result $A\mathbf x$ has $m$ entries.

## 2. Example: multiplying a matrix by a vector

Let

$$
A=
\begin{bmatrix}
1&2&-1\\
0&5&3
\end{bmatrix},
\qquad
\mathbf x=
\begin{bmatrix}
4\\
3\\
7
\end{bmatrix}.
$$

Using the columns of $A$,

$$
A\mathbf x
=
4\begin{bmatrix}1\\0\end{bmatrix}
+3\begin{bmatrix}2\\5\end{bmatrix}
+7\begin{bmatrix}-1\\3\end{bmatrix}.
$$

Therefore,

$$
A\mathbf x
=
\begin{bmatrix}4\\0\end{bmatrix}
+
\begin{bmatrix}6\\15\end{bmatrix}
+
\begin{bmatrix}-7\\21\end{bmatrix}
=
\begin{bmatrix}3\\36\end{bmatrix}.
$$

The matrix-vector product is the weighted sum of the matrix's columns.

## 3. Writing a system of equations as $A\mathbf x=\mathbf b$

Consider the system

$$
\begin{aligned}
x_1+2x_2-x_3&=4,\\
5x_2+3x_3&=1.
\end{aligned}
$$

Its coefficient matrix is

$$
A=
\begin{bmatrix}
1&2&-1\\
0&5&3
\end{bmatrix},
$$

the variable vector is

$$
\mathbf x=
\begin{bmatrix}
x_1\\x_2\\x_3
\end{bmatrix},
$$

and the right-hand-side vector is

$$
\mathbf b=
\begin{bmatrix}
4\\1
\end{bmatrix}.
$$

The system can be written compactly as

$$
\boxed{
\begin{bmatrix}
1&2&-1\\
0&5&3
\end{bmatrix}
\begin{bmatrix}
x_1\\x_2\\x_3
\end{bmatrix}
=
\begin{bmatrix}
4\\1
\end{bmatrix}}
$$

or simply

$$
\boxed{A\mathbf x=\mathbf b}.
$$

Here, $A$ contains the coefficients, $\mathbf x$ contains the unknown
variables, and $\mathbf b$ contains the constants on the right-hand
side.

## 4. Three equivalent ways to represent a linear system

A system of linear equations can be represented in three equivalent
forms.

### Form 1: System of equations

$$
\begin{aligned}
x_1+2x_2-x_3&=4,\\
5x_2+3x_3&=1.
\end{aligned}
$$

### Form 2: Vector equation

$$
x_1\begin{bmatrix}1\\0\end{bmatrix}
+x_2\begin{bmatrix}2\\5\end{bmatrix}
+x_3\begin{bmatrix}-1\\3\end{bmatrix}
=
\begin{bmatrix}4\\1\end{bmatrix}.
$$

### Form 3: Matrix equation

$$
\begin{bmatrix}
1&2&-1\\
0&5&3
\end{bmatrix}
\begin{bmatrix}
x_1\\x_2\\x_3
\end{bmatrix}
=
\begin{bmatrix}
4\\1
\end{bmatrix}.
$$

**Theorem 3:** These three representations have exactly the same
solution set. They are different ways of expressing the same
mathematical problem.

To solve the system, form the augmented matrix $[A\ \mathbf b]$ and use
row reduction.

## 5. When does $A\mathbf x=\mathbf b$ have a solution?

From the column-combination definition,

$$
A\mathbf x
=x_1\mathbf a_1+x_2\mathbf a_2+\cdots+x_n\mathbf a_n.
$$

Therefore, solving $A\mathbf x=\mathbf b$ means finding weights that
combine the columns of $A$ to produce $\mathbf b$.

So,

$$
\boxed{
A\mathbf x=\mathbf b\text{ is consistent}
\iff
\mathbf b\in\operatorname{Span}\{\mathbf a_1,\ldots,\mathbf a_n\}.
}
$$

In simple terms, a solution exists exactly when $\mathbf b$ can be
written as a linear combination of the columns of $A$.

### Theorem 4: Conditions for a solution for every $\mathbf b$

For an $m\times n$ matrix $A$, the following statements are equivalent:

1.  $A\mathbf x=\mathbf b$ has a solution for every
    $\mathbf b\in\mathbb R^m$.
2.  Every vector in $\mathbb R^m$ is a linear combination of the columns
    of $A$.
3.  The columns of $A$ span $\mathbb R^m$.
4.  $A$ has a pivot position in every row.

The theorem is about the coefficient matrix $A$. It says that every
possible right-hand-side vector of the correct size can be reached when
the columns of $A$ span the whole space.

**Important:** Having a free variable does not automatically mean that a
system is consistent. Consistency must be checked by row reduction.

## 6. The row-vector rule

Matrix-vector multiplication can also be calculated row by row.

If

$$
A=
\begin{bmatrix}
a_{11}&a_{12}&\cdots&a_{1n}\\
a_{21}&a_{22}&\cdots&a_{2n}\\
\vdots&\vdots&\ddots&\vdots\\
a_{m1}&a_{m2}&\cdots&a_{mn}
\end{bmatrix},
\qquad
\mathbf x=
\begin{bmatrix}
x_1\\x_2\\\vdots\\x_n
\end{bmatrix},
$$

then the $i$th entry of $A\mathbf x$ is

$$
(A\mathbf x)_i
=a_{i1}x_1+a_{i2}x_2+\cdots+a_{in}x_n.
$$

Each output entry is the dot product of one row of $A$ with $\mathbf x$.

For the earlier example,

$$
A\mathbf x=
\begin{bmatrix}
1&2&-1\\
0&5&3
\end{bmatrix}
\begin{bmatrix}
4\\3\\7
\end{bmatrix}
=
\begin{bmatrix}
1(4)+2(3)-1(7)\\
0(4)+5(3)+3(7)
\end{bmatrix}
=
\begin{bmatrix}
3\\36
\end{bmatrix}.
$$

The column-combination view and row-by-row calculation produce the same
result.

## 7. The identity matrix

The $n\times n$ identity matrix is

$$
I_n=
\begin{bmatrix}
1&0&\cdots&0\\
0&1&\cdots&0\\
\vdots&\vdots&\ddots&\vdots\\
0&0&\cdots&1
\end{bmatrix}.
$$

For every vector $\mathbf x\in\mathbb R^n$,

$$
\boxed{I_n\mathbf x=\mathbf x}.
$$

The identity matrix leaves a vector unchanged when multiplied by it.

## 8. Linearity properties of matrix multiplication

**Theorem 5:** If $A$ is an $m\times n$ matrix, and
$\mathbf u,\mathbf v\in\mathbb R^n$, then

### Addition

$$
\boxed{A(\mathbf u+\mathbf v)=A\mathbf u+A\mathbf v}
$$

Multiplying a sum of two vectors by a matrix gives the same result as
multiplying each vector separately and adding the results.

### Scalar multiplication

For any scalar $c$,

$$
\boxed{A(c\mathbf u)=c(A\mathbf u)}
$$

Multiplying a vector by a scalar before applying the matrix gives the
same result as applying the matrix first and then multiplying by that
scalar.

These properties are important because they describe how a matrix
interacts with vector addition and scalar multiplication.

## 9. Numerical note: row-major and column-major storage

The section discusses how programming languages can store matrix entries
in memory in different orders:

-   **Column-major order:** Matrix entries are stored column by column.
    Fortran is an example.
-   **Row-major order:** Matrix entries are stored row by row. C is an
    example.

The column-combination viewpoint is natural when thinking in terms of
columns, while the row-vector rule is natural when calculating each
output entry from a row. Memory layout can affect computational
efficiency because accessing contiguous memory locations is often
faster.

## 10. Why this matters in robotics

Robotics frequently uses matrix-vector multiplication to represent
relationships between multiple quantities.

Examples include:

-   **Kinematics:** Matrices help represent transformations and
    relationships between coordinate frames.
-   **Dynamics:** Matrix equations are used to represent relationships
    among forces, accelerations, and other mechanical quantities.
-   **State estimation:** Linear algebra helps combine measurements and
    estimate a robot's state.
-   **Control systems:** Matrix equations describe and calculate how a
    system responds to inputs.
-   **Computer vision:** Matrices are used in coordinate transformations
    and geometric calculations.

Many real robotic systems are nonlinear, but matrix operations and
linear algebra provide essential tools for representing, analyzing, and
solving parts of these problems.

## 11. Quick revision

  ---------------------------------------------------------------------------------------------------------
  Concept                                                               Meaning
  --------------------------------------------------------------------- -----------------------------------
  $A\mathbf x$                                                          Linear combination of the columns
                                                                        of $A$, weighted by entries of
                                                                        $\mathbf x$

  $A\mathbf x=\mathbf b$                                                Matrix form of a linear system

  $\mathbf b\in\operatorname{Span}\{\mathbf a_1,\ldots,\mathbf a_n\}$   The system has at least one
                                                                        solution

  Pivot in every row                                                    The system is solvable for every
                                                                        $\mathbf b\in\mathbb R^m$

  Row-vector rule                                                       Each output entry is a
                                                                        row-dot-vector product

  $I_n\mathbf x=\mathbf x$                                              The identity matrix leaves the
                                                                        vector unchanged

  $A(\mathbf u+\mathbf v)=A\mathbf u+A\mathbf v$                        Matrix multiplication distributes
                                                                        over vector addition

  $A(c\mathbf u)=c(A\mathbf u)$                                         Scalar multiplication can be moved
                                                                        outside the matrix product
  ---------------------------------------------------------------------------------------------------------

## 12. Check your understanding

1.  If $A$ has 4 columns, how many entries must $\mathbf x$ have for
    $A\mathbf x$ to be defined?
2.  What does each entry of $\mathbf x$ represent in the
    column-combination view?
3.  What are the three equivalent ways to represent a linear system?
4.  When does $A\mathbf x=\mathbf b$ have at least one solution?
5.  What does a pivot position in every row tell you?
6.  What does the identity matrix do to a vector?
7.  State the two linearity properties from Theorem 5.

------------------------------------------------------------------------

**Source:** *Linear Algebra and Its Applications*, 5th Edition, Section
1.4, "The Matrix Equation $Ax=b$." This study note paraphrases and
organizes the section for review.
