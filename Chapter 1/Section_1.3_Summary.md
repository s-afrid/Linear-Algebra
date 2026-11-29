# Section 1.3 — Vector Equations
*Based on Chapter 1, Section 1.3 of Linear Algebra and Its Applications, 5th Edition.*

## 1. What is a vector?

A **vector** is an ordered list of numbers, usually written as a column.

$$
\mathbf{u}=\begin{bmatrix}3\\1\end{bmatrix}
$$

- $\mathbb{R}^2$: vectors containing two real numbers.
- $\mathbb{R}^3$: vectors containing three real numbers.
- $\mathbb{R}^n$: vectors containing $n$ real numbers.

**Order matters.** For example,

$$
\begin{bmatrix}4\\7\end{bmatrix}\neq\begin{bmatrix}7\\4\end{bmatrix}
$$

## 2. Vector addition

Add corresponding entries of two vectors.

$$
\mathbf{u}=\begin{bmatrix}1\\2\end{bmatrix},\quad
\mathbf{v}=\begin{bmatrix}2\\5\end{bmatrix}
$$

$$
\mathbf{u}+\mathbf{v}
=\begin{bmatrix}1+2\\2+5\end{bmatrix}
=\begin{bmatrix}3\\7\end{bmatrix}
$$

Geometrically, vector addition follows the **parallelogram rule**: the sum is the fourth vertex of the parallelogram formed by the two vectors and the origin.

## 3. Scalar multiplication

A scalar is an ordinary real number that multiplies every entry of a vector.

$$
\mathbf{u}=\begin{bmatrix}3\\1\end{bmatrix},
\qquad
2\mathbf{u}=2\begin{bmatrix}3\\1\end{bmatrix}
=\begin{bmatrix}6\\2\end{bmatrix}
$$

Geometrically:
- Positive scalar: same direction.
- Negative scalar: opposite direction.
- Scalar greater than 1: longer vector.
- Scalar between 0 and 1: shorter vector.

All scalar multiples of one nonzero vector lie on a line through the origin.

## 4. Vectors in $\mathbb{R}^n$

The same addition and scalar multiplication rules work for vectors with any number of entries.

| Property | Rule |
|---|---|
| Commutative addition | $\mathbf{u}+\mathbf{v}=\mathbf{v}+\mathbf{u}$ |
| Associative addition | $(\mathbf{u}+\mathbf{v})+\mathbf{w}=\mathbf{u}+(\mathbf{v}+\mathbf{w})$ |
| Zero vector | $\mathbf{u}+\mathbf{0}=\mathbf{u}$ |
| Additive inverse | $\mathbf{u}+(-\mathbf{u})=\mathbf{0}$ |
| Distributive property | $c(\mathbf{u}+\mathbf{v})=c\mathbf{u}+c\mathbf{v}$ |
| Scalar multiplication | $c(d\mathbf{u})=(cd)\mathbf{u}$ |

Vector subtraction is defined by

$$
\mathbf{u}-\mathbf{v}=\mathbf{u}+(-\mathbf{v})
$$

## 5. Linear combinations

A **linear combination** is formed by multiplying vectors by scalars and adding the results.

For vectors $\mathbf{v}_1,\mathbf{v}_2,\ldots,\mathbf{v}_p$,

$$
\boxed{\mathbf{y}=c_1\mathbf{v}_1+c_2\mathbf{v}_2+\cdots+c_p\mathbf{v}_p}
$$

Here, $\mathbf{v}_i$ are vectors, $c_i$ are scalar weights, and $\mathbf{y}$ is the resulting vector.

Example:

$$
\mathbf{v}_1=\begin{bmatrix}1\\1\end{bmatrix},
\quad
\mathbf{v}_2=\begin{bmatrix}2\\1\end{bmatrix}
$$

Choose weights 3 and 2:

$$
3\mathbf{v}_1+2\mathbf{v}_2
=3\begin{bmatrix}1\\1\end{bmatrix}
+2\begin{bmatrix}2\\1\end{bmatrix}
=\begin{bmatrix}3\\3\end{bmatrix}
+\begin{bmatrix}4\\2\end{bmatrix}
=\begin{bmatrix}7\\5\end{bmatrix}
$$

The weights can be **any real numbers, including zero**.

## 6. Connecting vector equations to linear systems

Suppose you want to determine whether vector $\mathbf{b}$ can be constructed from vectors $\mathbf{a}_1$ and $\mathbf{a}_2$.

Ask whether scalars $x_1,x_2$ exist such that

$$
x_1\mathbf{a}_1+x_2\mathbf{a}_2=\mathbf{b}
$$

This is called a **vector equation**.

To solve it:
1. Multiply each vector by its corresponding scalar.
2. Add the vectors.
3. Equate corresponding entries.
4. Solve the resulting system of linear equations.

For example,

$$
x_1\begin{bmatrix}1\\2\end{bmatrix}
+x_2\begin{bmatrix}2\\5\end{bmatrix}
=\begin{bmatrix}7\\4\end{bmatrix}
$$

This produces

$$
\begin{cases}
x_1+2x_2=7\\
2x_1+5x_2=4
\end{cases}
$$

So a vector equation can be solved using the row-reduction methods from Sections 1.1 and 1.2.

**Key connection:** A vector equation has the same solution set as the corresponding linear system.

## 7. Span of vectors

The **span** of a set of vectors is the collection of every possible linear combination of those vectors.

For two vectors,

$$
\operatorname{Span}\{\mathbf{u},\mathbf{v}\}
=\{c_1\mathbf{u}+c_2\mathbf{v}:c_1,c_2\in\mathbb{R}\}
$$

In simple terms:

**Span means all the vectors you can create using the given vectors and scalar weights.**

Geometrically, in $\mathbb{R}^3$:
- One nonzero vector spans a line through the origin.
- Two independent vectors span a plane through the origin.
- If two vectors are scalar multiples of each other, their span is a line, not a plane.

The zero vector always belongs to the span.

## 8. How to check whether a vector belongs to a span

Suppose you are given $\operatorname{Span}\{\mathbf{a}_1,\mathbf{a}_2\}$ and asked whether $\mathbf{b}$ belongs to this span.

Set up

$$
x_1\mathbf{a}_1+x_2\mathbf{a}_2=\mathbf{b}
$$

Then form the augmented matrix

$$
\boxed{[\mathbf{a}_1\quad\mathbf{a}_2\quad\mathbf{b}]}
$$

Row reduce it:
- If the system is consistent, $\mathbf{b}$ belongs to the span.
- If the system is inconsistent, $\mathbf{b}$ does not belong to the span.

This connects vector equations, spans, and row reduction.

## 9. Applications

The textbook illustrates how linear combinations can represent practical quantities.

For example, a company produces two products. Each product has different material, labor, and overhead costs.

If the cost vectors are $\mathbf{b}$ and $\mathbf{c}$, producing $x_1$ dollars of the first product and $x_2$ dollars of the second gives total costs:

$$
\mathbf{C}=x_1\mathbf{b}+x_2\mathbf{c}
$$

This is a practical use of linear combinations.

---

## Important formulas to remember

| Concept | Formula |
|---|---|
| Vector addition | $\mathbf{u}+\mathbf{v}$ |
| Scalar multiplication | $c\mathbf{u}$ |
| Vector subtraction | $\mathbf{u}-\mathbf{v}$ |
| Linear combination | $c_1\mathbf{v}_1+\cdots+c_p\mathbf{v}_p$ |
| Span | $\operatorname{Span}\{\mathbf{v}_1,\ldots,\mathbf{v}_p\}$ |
| Vector equation | $x_1\mathbf{a}_1+\cdots+x_n\mathbf{a}_n=\mathbf{b}$ |

## Revision checklist

- [ ] Understand what a vector and $\mathbb{R}^n$ mean.
- [ ] Know how to add and subtract vectors.
- [ ] Understand scalar multiplication algebraically and geometrically.
- [ ] Understand what a linear combination is.
- [ ] Convert a vector equation into a system of linear equations.
- [ ] Understand span geometrically and algebraically.
- [ ] Use row reduction to determine whether a vector belongs to a span.

## Main takeaway

Section 1.3 teaches you to think of vectors as building blocks. By scaling and adding them, you can construct other vectors. The collection of everything you can construct is called their **span**.

For robotics, this way of thinking becomes useful when describing positions, directions, forces, and combinations of movements.
