# Problem 3: A Square Root and Removing an Indeterminate Form

## Problem Statement

### Exercise 3. A Square Root and Removing an Indeterminate Form

Compute

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right).
$$

Use the conjugate expression and explain why this transformation removes the difficulty.

## Solution

Both terms grow like $n$, so their difference has an indeterminate form $\infty-\infty$. Multiply by the conjugate:

$$
\sqrt{n^2+5n}-n
=\frac{(\sqrt{n^2+5n}-n)(\sqrt{n^2+5n}+n)}
{\sqrt{n^2+5n}+n}
=\frac{5n}{\sqrt{n^2+5n}+n}.
$$

For positive $n$, divide numerator and denominator by $n$:

$$
\frac{5n}{\sqrt{n^2+5n}+n}
=\frac5{\sqrt{1+\frac5n}+1}\longrightarrow\frac5{1+1}=\frac52.
$$

Conjugation uses the difference-of-squares identity, eliminating the subtraction of two large, nearly equal quantities and leaving a quotient with a finite, direct limit.

**Final answer:** $\boxed{\frac52}$.