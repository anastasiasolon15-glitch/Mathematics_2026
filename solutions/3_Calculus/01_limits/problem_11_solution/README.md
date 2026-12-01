# Problem 11: An n-th Root

## Problem Statement

### Exercise 11. An n-th Root

Compute

$$
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}.
$$

Explain which term dominates and why the transformation looks different from the case of a quotient of polynomials.

## Solution

Factor out the larger exponential term inside the root:

$$
\sqrt[n]{5^n+2^n}
=5\sqrt[n]{1+\left(\frac25\right)^n}.
$$

Since $0<2/5<1$, $(2/5)^n\to0$. The expression inside the remaining root tends to $1$, and its $n$-th root also tends to $1$; for example, for all $n$,

$$
1\le\sqrt[n]{1+(2/5)^n}\le\sqrt[n]{2}\longrightarrow1
$$

in the squeeze sense, since the sharper upper bound $\sqrt[n]{2}$ tends to $1$. Hence the original expression tends to $5$.

The term $5^n$ dominates because $(2/5)^n\to0$ after factoring it out. Unlike polynomial quotients, the comparison is between exponential bases, and the $n$-th root converts the dominant factor $5^n$ back to $5$.

**Final answer:** $\boxed{5}$.