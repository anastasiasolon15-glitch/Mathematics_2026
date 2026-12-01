# Problem 7: A Trigonometric Composition

## Problem Statement

### Problem 7. A Trigonometric Composition

For

$$
f(x)=\sin(x^2+1)
$$

compute the derivative. Explicitly identify the outer function, the inner function, and the derivative of the inner function. Finally, determine the sign of $f'(0)$.

## Solution

The inner function is $u(x)=x^2+1$, with $u'(x)=2x$; the outer function is $g(u)=\sin u$, with $g'(u)=\cos u$. The chain rule gives

$$
f'(x)=\cos(x^2+1)\cdot2x.
$$

At $x=0$,

$$
f'(0)=2(0)\cos(1)=0.
$$

Thus the derivative at zero is zero (neither positive nor negative).

**Final answer:** $\boxed{f'(x)=2x\cos(x^2+1)}$ and $\boxed{f'(0)=0}$.