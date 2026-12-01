# Problem 7: Limit at a Point and Canceling a Factor

## Problem Statement

### Exercise 7. Limit at a Point and Canceling a Factor

Compute

$$
\lim_{x\to3}\frac{x^2-4x+3}{x-3}.
$$

Explain why the value of the function at $x=3$ is not needed to compute the limit.

## Solution

Factor the numerator:

$$
x^2-4x+3=(x-1)(x-3).
$$

For $x\ne3$, cancel the common factor:

$$
\frac{x^2-4x+3}{x-3}=x-1.
$$

The limit depends on values arbitrarily close to $3$, not necessarily the value at $3$. Even though the original quotient is undefined at $x=3$, its punctured-neighborhood values equal $x-1$, which tends to $2$.

**Final answer:** $\boxed{2}$.