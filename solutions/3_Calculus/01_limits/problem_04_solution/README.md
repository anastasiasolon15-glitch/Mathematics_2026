# Problem 4: Powers and Oscillation

## Problem Statement

### Exercise 4. Powers and Oscillation

Analyze

$$
\left(\frac23\right)^n,\qquad \left(\frac32\right)^n,\qquad (-1)^n,\qquad \frac{(-1)^n}{n}.
$$

For each sequence, describe the type of behavior and justify your answer.

## Solution

1. Since $0<\frac23<1$, powers of $\frac23$ decrease to zero:

   $$
   \left(\frac23\right)^n\longrightarrow0.
   $$

2. Since $\frac32>1$, its powers grow without bound:

   $$
   \left(\frac32\right)^n\longrightarrow+\infty.
   $$

3. $(-1)^n$ alternates between $1$ and $-1$. Its even-indexed subsequence is constantly $1$ and its odd-indexed subsequence is constantly $-1$, so the sequence oscillates and does not converge.

4. $\frac{(-1)^n}{n}$ alternates in sign, but its absolute value is $\frac1n\to0$. By the squeeze theorem,

   $$
   -\frac1n\le\frac{(-1)^n}{n}\le\frac1n
   \quad\Longrightarrow\quad
   \frac{(-1)^n}{n}\longrightarrow0.
   $$

Thus oscillation alone does not prevent convergence: the oscillation in the last sequence shrinks to zero.

**Final answers:** The sequences tend respectively to $\boxed{0}$ and $\boxed{+\infty}$, the third does not converge, and the fourth converges to $\boxed{0}$.