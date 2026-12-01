# Problem 1: Dominant Terms in a Sequence

## Problem Statement

### Exercise 1. Dominant Terms in a Sequence

Compute

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}.
$$

Explain why the highest-degree terms determine the result.

## Solution

Divide the numerator and denominator by $n^2$, the highest power:

$$
\frac{4n^2-3n+1}{2n^2+5n-7}
=\frac{4-\frac3n+\frac1{n^2}}{2+\frac5n-\frac7{n^2}}.
$$

As $n\to\infty$, the terms involving $1/n$ and $1/n^2$ tend to zero. The denominator tends to $2\ne0$, so the quotient limit law gives

$$
\lim_{n\to\infty}\frac{4-\frac3n+\frac1{n^2}}{2+\frac5n-\frac7{n^2}}
=\frac42=2.
$$

The quadratic terms dominate because all lower-degree terms become negligible relative to $n^2$ after division by $n^2$.

**Final answer:** $\boxed{2}$.