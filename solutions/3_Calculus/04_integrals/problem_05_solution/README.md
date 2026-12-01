# Problem 5: The Same Substitution in a Different Context

## Problem Statement

### Problem 5. The Same Substitution in a Different Context

Compute

$$
\int xe^{x^2}\,dx.
$$

First compare the structure with Problem 4 and explain what is common despite the different appearance of the function.

## Solution

As in Problem 4, the integrand has an outer function of an inner expression, multiplied by a constant multiple of the inner derivative. Here take

$$
u=x^2,\qquad du=2x\,dx,\qquad x\,dx=\frac12du.
$$

Then

$$
\int xe^{x^2}\,dx
=\frac12\int e^u\,du
=\frac12e^u+C
=\frac12e^{x^2}+C.
$$

Differentiation checks the result:

$$
\left(\frac12e^{x^2}+C\right)'
=\frac12e^{x^2}(2x)=xe^{x^2}.
$$

Problem 4 has a power as its outer function, while this one has an exponential. In both, substitution reverses the chain rule because the inner derivative is present up to a constant factor.

**Final answer:** $\boxed{\frac12e^{x^2}+C}$.
