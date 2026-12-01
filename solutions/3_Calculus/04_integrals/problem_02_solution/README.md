# Problem 2: Powers, Roots, and the Domain

## Problem Statement

### Problem 2. Powers, Roots, and the Domain

Compute

$$
\int\left(2\sqrt{x}+\frac{3}{x^2}-x^{1/3}\right)\,dx.
$$

First rewrite the terms as powers, determine the domain of the original expression, and verify the result by differentiation.

## Solution

Rewrite the integrand as

$$
2x^{1/2}+3x^{-2}-x^{1/3}.
$$

For real $x$, the square root requires $x\ge0$, and $3/x^2$ excludes $x=0$. Thus the original integrand's domain is $(0,\infty)$.

Apply the power rule term by term:

$$
\int\left(2x^{1/2}+3x^{-2}-x^{1/3}\right)\,dx
=\frac43x^{3/2}-3x^{-1}-\frac34x^{4/3}+C.
$$

Differentiate on $x>0$:

$$
\left(\frac43x^{3/2}-\frac3x-\frac34x^{4/3}+C\right)'
=2x^{1/2}+3x^{-2}-x^{1/3},
$$

which recovers the integrand.

**Final answer:** $\boxed{\frac43x^{3/2}-\frac3x-\frac34x^{4/3}+C}$ on $(0,\infty)$.
