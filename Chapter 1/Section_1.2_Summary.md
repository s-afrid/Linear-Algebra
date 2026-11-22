# Section 1.2 — Row Reduction and Echelon Forms

## 1. Why this section matters

Section 1.2 develops row reduction into an algorithm that can be applied to **any matrix**. For an augmented matrix, it helps us determine whether a system is consistent and whether its solution is unique or infinite. It also shows how to describe every solution of a system.

## 2. Echelon form (REF)

A rectangular matrix is in **echelon form** if it satisfies all three conditions:

1. All nonzero rows are above any rows of all zeros.
2. The leading entry of each lower row is to the right of the leading entry in the row above it.
3. Every entry below a leading entry is zero.

The **leading entry** of a nonzero row is its leftmost nonzero entry. The leading entries form a step-like pattern moving down and to the right.

Example of REF:

$$
\begin{bmatrix}
2 & 1 & 4 & 0\\
0 & 3 & 5 & 7\\
0 & 0 & 0 & 6\\
0 & 0 & 0 & 0
\end{bmatrix}
$$

The leading entries do not have to be 1. Entries above a leading entry may be nonzero.

## 3. Reduced echelon form (RREF)

A matrix in REF is in **reduced echelon form** if it also satisfies:

4. Every leading entry is 1.
5. Each leading 1 is the only nonzero entry in its column (all other entries above and below it are zero).

Example of RREF:

$$
\begin{bmatrix}
1 & 0 & 3 & 0\\
0 & 1 & -2 & 0\\
0 & 0 & 0 & 1\\
0 & 0 & 0 & 0
\end{bmatrix}
$$

**Remember:** Every RREF matrix is also in REF, but not every REF matrix is in RREF.

## 4. Uniqueness of RREF

- A matrix can have more than one possible REF, depending on the row operations used.
- Every matrix is row equivalent to **one and only one RREF**.
- The pivot positions are fixed for a given matrix, even though the actual numerical values used as pivots during elimination can differ.

## 5. Pivot positions and pivot columns

- A **pivot position** in the original matrix is the location corresponding to a leading 1 in its RREF.
- A **pivot column** is a column containing a pivot position.
- A **pivot** is a nonzero entry in a pivot position used to create zeros through row operations.
- To identify pivot columns, row reduce the matrix to REF and locate its leading entries. Mark those same positions in the original matrix.

The number of pivots is the number of pivot positions. A column without a pivot is a nonpivot column.

## 6. The row reduction algorithm

The algorithm has four steps to obtain REF and a fifth step to obtain RREF.

### Forward phase — obtain REF

1. **Start with the leftmost nonzero column.** This is the next pivot column; place the pivot position at the top of the part of the matrix still being reduced.
2. **Choose a nonzero entry** in that column as the pivot. Interchange rows if needed to move it into the pivot position.
3. **Create zeros below the pivot** using row replacement operations.
4. **Cover the pivot row and the rows above it.** Apply Steps 1–3 to the remaining submatrix. Repeat until there are no more nonzero rows to modify.

### Backward phase — obtain RREF

5. Starting with the **rightmost pivot and working upward and to the left**, create zeros above each pivot. If a pivot is not 1, scale its row to make it 1.

The first four steps are the **forward phase**. Step 5 is the **backward phase**.

## 7. Basic variables and free variables

When an augmented matrix is in RREF:

- A variable whose column is a pivot column of the **coefficient matrix** is a **basic variable**.
- A variable whose column is not a pivot column is a **free variable**.
- Free variables can be assigned any real values. The basic variables are then expressed in terms of them.

Example:

$$
\begin{bmatrix}
1 & 0 & -5 & | & 1\\
0 & 1 & 1 & | & 4\\
0 & 0 & 0 & | & 0
\end{bmatrix}
$$

The equations are:

$$
x_1-5x_3=1, \qquad x_2+x_3=4.
$$

Columns 1 and 2 are pivot columns, so $x_1$ and $x_2$ are basic variables. Column 3 has no pivot, so $x_3$ is free. Let $x_3=t$:

$$
x_1=1+5t,\qquad x_2=4-t,\qquad x_3=t.
$$

This is a **parametric description** of the solution set. The parameter $t$ can be any real number.

## 8. Parametric descriptions and back-substitution

- A **general solution** must describe every variable and identify which variables are free.
- Use the free variables as parameters when writing the parametric description.
- If the system is inconsistent, its solution set is empty; it has no parametric description.
- **Back-substitution** solves an echelon-form system by starting with the last nonzero equation and substituting upward.
- The textbook recommends using RREF to solve a system by hand because the matrix format helps reduce computational errors. A computer may use back-substitution instead of finding the full RREF.

## 9. Consistency and uniqueness

A system is **consistent** if it has at least one solution. It is **inconsistent** if it has no solution.

Look for a row in the echelon form of the augmented matrix of the form:

$$
\begin{bmatrix}0 & 0 & \cdots & 0 & | & b\end{bmatrix},\qquad b\ne 0.
$$

This represents the contradiction $0=b$, so the system is inconsistent.

A row of all zeros, including the augmented entry, represents $0=0$. It does not make the system inconsistent.

### Existence and Uniqueness Theorem

A linear system is consistent if and only if the rightmost column of its augmented matrix is **not** a pivot column. Equivalently, its echelon form has no row of the contradictory form above.

If the system is consistent:

- **Unique solution:** there are no free variables (every variable column is a pivot column).
- **Infinitely many solutions:** there is at least one free variable.

**Important:** Free variables alone do not guarantee infinitely many solutions. The system must first be consistent.

## 10. Procedure for solving a linear system using row reduction

1. Write the augmented matrix.
2. Row reduce to an equivalent matrix in REF. Check consistency. If inconsistent, stop.
3. Continue row reduction to RREF.
4. Write the system of equations represented by the RREF.
5. Express each basic variable in terms of any free variables.

## 11. Numerical notes: computation and accuracy

### Partial pivoting

When choosing a pivot, a computer program usually selects the entry in the pivot column with the **largest absolute value**. This is called **partial pivoting**. The strategy reduces roundoff errors in calculations.

### Floating-point operations (flops)

A **flop** is one arithmetic operation (addition, subtraction, multiplication, or division) on two real floating-point numbers.

For an $n\times(n+1)$ matrix, the textbook gives these approximate operation counts:

- Forward phase, to reach REF: $\frac{2n^3}{3}+\frac{n^2}{2}-\frac{7n}{6}$ flops. For moderately large $n$, this is approximately $\frac{2n^3}{3}$.
- Backward phase, to reach RREF: at most $n^2$ flops.

Therefore, for large systems, the forward phase generally requires much more computation than the backward phase.

## 12. Quick revision checklist

Make sure you can:

- [ ] Identify whether a matrix is in REF or RREF.
- [ ] Find leading entries, pivot positions, and pivot columns.
- [ ] Perform the five steps of the row reduction algorithm.
- [ ] Distinguish the forward phase (REF) from the backward phase (RREF).
- [ ] Identify basic and free variables from pivot columns.
- [ ] Write a general solution using free variables as parameters.
- [ ] Recognize an inconsistent row $[0\;0\;\cdots\;0\mid b]$ where $b\ne0$.
- [ ] Decide whether a consistent system has a unique solution or infinitely many solutions.
- [ ] Explain partial pivoting and the meaning of a flop.

## 13. Key ideas to remember

1. **REF** has a step-like pivot pattern and zeros below each leading entry.
2. **RREF** additionally has leading 1s that are the only nonzero entries in their columns.
3. **Pivot columns** identify basic variables; nonpivot variable columns identify free variables.
4. A contradictory row means **no solution**.
5. A consistent system with no free variables has **one solution**; with one or more free variables it has **infinitely many solutions**.
6. The RREF of a matrix is unique, even though its REF may not be.
