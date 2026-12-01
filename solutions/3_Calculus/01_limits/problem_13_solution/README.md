# Problem 13: Fundamental Trigonometric Limit

## Problem Statement

### Exercise 13. Fundamental Trigonometric Limit

Using

$$
\lim_{x\to0}\frac{\sin x}{x}=1,
$$

compute

$$
\lim_{x\to0}\frac{\sin5x}{x},\qquad \lim_{x\to0}\frac{\sin2x}{\sin3x}.
$$

In each case, show how you reduce the expression to the fundamental limit.

## Solution

For the first limit, multiply and divide by $5$:

$$
\frac{\sin5x}{x}
=5\frac{\sin5x}{5x}\longrightarrow5\cdot1=5.
$$

For the second, multiply and divide to form both fundamental-limit expressions:

$$
\frac{\sin2x}{\sin3x}
=\frac23
\left(\frac{\sin2x}{2x}\right)
\left(\frac{3x}{\sin3x}\right).
$$

As $x\to0$, the first parenthesized factor tends to $1$, and the second is the reciprocal of $\sin3x/(3x)$, so it also tends to $1$. Therefore the limit is $2/3$.

**Final answers:** $\boxed{5}$ and $\boxed{\frac23}$.