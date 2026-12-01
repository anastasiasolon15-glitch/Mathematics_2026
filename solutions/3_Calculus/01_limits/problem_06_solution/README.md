# Problem 6: From a Sequence to a Function — Limit at Infinity

## Problem Statement

### Exercise 6. From a Sequence to a Function — Limit at Infinity

Compute

$$
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}.
$$

Compare the method with Exercise 1. Explain what changes when moving from $n$ to a real variable $x$, and what stays the same.

## Solution

Divide numerator and denominator by $x^2$:

$$
\frac{3x^2-x+1}{5x^2+4x-2}
=\frac{3-\frac1x+\frac1{x^2}}{5+\frac4x-\frac2{x^2}}.
$$

As $x\to\infty$, the reciprocal terms tend to zero and the denominator tends to $5\ne0$. Therefore

$$
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}=\frac35.
$$

This is the same dominant-term method as in Exercise 1: divide by the highest power. The difference is that $x$ varies continuously over real values rather than taking only integer values. The limits of $1/x$ and $1/x^2$ are still zero, so the calculation is unchanged.

**Final answer:** $\boxed{\frac35}$.