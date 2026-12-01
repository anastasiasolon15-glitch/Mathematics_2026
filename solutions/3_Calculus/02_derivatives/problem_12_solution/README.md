# Problem 12: Several Rules at Once

## Problem Statement

### Problem 12. Several Rules at Once

For

$$
f(x)=(x^2+1)^3e^x
$$

compute the derivative. Before calculating, write down a plan: which rule applies to the whole expression and which rule applies to one of its factors. Finally, organize the result by factoring out common factors.

## Solution

The whole expression is a product, so use the product rule. To differentiate the factor $(x^2+1)^3$, use the chain rule:

$$
\frac{d}{dx}(x^2+1)^3=3(x^2+1)^2(2x)=6x(x^2+1)^2.
$$

Then

$$
f'(x)=6x(x^2+1)^2e^x+(x^2+1)^3e^x.
$$

Factor out the common terms:

$$
f'(x)=e^x(x^2+1)^2\bigl(6x+x^2+1\bigr).
$$

**Final answer:** $\boxed{f'(x)=e^x(x^2+1)^2(x^2+6x+1)}$.