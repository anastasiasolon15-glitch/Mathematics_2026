# Problem 6: Average Value of a Function

## Problem Statement

### Problem 6. Average Value of a Function

Compute the average value of the function

$$
f(x)=x^2
$$

on the interval $[0,3]$.

Find a point $c\in[0,3]$ for which $f(c)$ is equal to this average value, and interpret the result geometrically.

## Solution

The average value on $[a,b]$ is $\frac1{b-a}\int_a^b f(x)\,dx$. Therefore

$$
f_{\mathrm{avg}}
=\frac13\int_0^3x^2\,dx
=\frac13\left[\frac{x^3}{3}\right]_0^3
=3.
$$

Solve $f(c)=f_{\mathrm{avg}}$:

$$
c^2=3.
$$

The solutions are $c=\pm\sqrt3$, and only $c=\sqrt3$ lies in $[0,3]$. Geometrically, the rectangle with width $3$ and height $3$ has the same area as the region under $y=x^2$ on $[0,3]$; at $x=\sqrt3$ the curve reaches that average height.

**Final answer:** The average value is $\boxed3$, attained by $f$ at $\boxed{c=\sqrt3}$.