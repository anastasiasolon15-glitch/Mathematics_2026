# Problem 14: A $0/0$ Limit with Trigonometry

## Problem Statement

### Exercise 14. A $0/0$ Limit with Trigonometry

Compute

$$
\lim_{x\to0}\frac{1-\cos x}{x^2}.
$$

Justify the result without using l'Hôpital's rule, using a trigonometric identity and the fundamental limit.

## Solution

Use the identity $1-\cos x=2\sin^2(x/2)$:

$$
\frac{1-\cos x}{x^2}
=\frac{2\sin^2(x/2)}{x^2}
=\frac12\left(\frac{\sin(x/2)}{x/2}\right)^2.
$$

As $x\to0$, $x/2\to0$, so the fundamental limit $\sin u/u\to1$ gives

$$
\lim_{x\to0}\frac12\left(\frac{\sin(x/2)}{x/2}\right)^2
=\frac12.
$$

This uses only the identity and the fundamental trigonometric limit, not l'Hôpital's rule.

**Final answer:** $\boxed{\frac12}$.