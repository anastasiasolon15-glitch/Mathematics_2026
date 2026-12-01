# Problem 5: The Chain Rule as Working Through Layers

## Problem Statement

### Problem 5. The Chain Rule as Working Through Layers

For

$$
f(x)=(3x^2-2x+1)^5
$$

identify the inner and outer functions, compute their derivatives, and combine the result according to the chain rule. Explain the origin of the additional factor.

## Solution

Let the inner function be $u(x)=3x^2-2x+1$ and the outer function be $g(u)=u^5$. Their derivatives are

$$
u'(x)=6x-2,\qquad g'(u)=5u^4.
$$

Since $f=g\circ u$, the chain rule gives

$$
f'(x)=g'(u(x))u'(x)
=5(3x^2-2x+1)^4(6x-2).
$$

The extra factor $6x-2$ appears because the inner input changes with $x$; the chain rule multiplies the outer derivative by the rate of change of the inner function.

**Final answer:** $\boxed{f'(x)=5(3x^2-2x+1)^4(6x-2)}$.