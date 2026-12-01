# Problem 7: Integration by Parts as Reversing the Product Rule

## Problem Statement

### Problem 7. Integration by Parts as Reversing the Product Rule

Compute

$$
\int xe^x\,dx.
$$

First write the product differentiation rule and, on that basis, explain the meaning of the integration-by-parts formula. Verify the result by differentiation.

## Solution

The product rule is

$$
(uv)'=u'v+uv'.
$$

Integrating both sides and rearranging gives

$$
\int u\,v'\,dx=uv-\int u'v\,dx,
$$

the integration-by-parts formula. Choose $u=x$ and $v'=e^x$, so $u'=1$ and $v=e^x$. Then

$$
\int xe^x\,dx=xe^x-\int e^x\,dx
=xe^x-e^x+C=e^x(x-1)+C.
$$

Differentiate:

$$
\big(e^x(x-1)+C\big)'=e^x(x-1)+e^x=xe^x.
$$

**Final answer:** $\boxed{e^x(x-1)+C}$.