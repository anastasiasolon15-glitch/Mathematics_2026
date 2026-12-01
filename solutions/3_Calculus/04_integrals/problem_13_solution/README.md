# Problem 13: An Integral Depending on the Upper Limit

## Problem Statement

### Problem 13. An Integral Depending on the Upper Limit

Let

$$
F(x)=\int_0^x(t^2+1)\,dt.
$$

Determine $F(x)$, compute $F'(x)$, and compare the result with the integrand. Explain in your own words why the height of the function describes the local rate of increase of the accumulated area.

## Solution

Integrate with respect to the dummy variable $t$:

$$
F(x)=\left[\frac{t^3}{3}+t\right]_0^x
=\frac{x^3}{3}+x.
$$

By the Fundamental Theorem of Calculus, since $t^2+1$ is continuous, $F'(x)=x^2+1$. Direct differentiation confirms:

$$
F'(x)=x^2+1.
$$

This equals the integrand evaluated at the moving endpoint $t=x$. Over a short increase $\Delta x$, the accumulated area changes by approximately the current height $(x^2+1)\Delta x$, so the height is the local rate at which area accumulates.

**Final answer:** $\boxed{F(x)=x^3/3+x,\quad F'(x)=x^2+1}$.