# Problem 4: Substitution as Reversing the Chain Rule

## Problem Statement

### Problem 4. Substitution as Reversing the Chain Rule

Compute

$$
\int 2x(x^2+1)^4\,dx.
$$

Before calculating, identify a candidate for the new variable $u$ and show that its derivative appears in the integral. Finally, verify the result by differentiation.

## Solution

The inner expression $x^2+1$ is a natural substitution because its derivative $2x$ is the remaining factor. Set

$$
u=x^2+1,\qquad du=2x\,dx.
$$

Then

$$
\int2x(x^2+1)^4\,dx
=\int u^4\,du=\frac{u^5}{5}+C
=\frac{(x^2+1)^5}{5}+C.
$$

By the chain rule, differentiation verifies the answer:

$$
\frac{d}{dx}\left(\frac{(x^2+1)^5}{5}+C\right)
=\frac15\cdot5(x^2+1)^4\cdot2x
=2x(x^2+1)^4.
$$

**Final answer:** $\boxed{\frac{(x^2+1)^5}{5}+C}$.
