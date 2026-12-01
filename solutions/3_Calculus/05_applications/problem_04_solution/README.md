# Problem 4: Area Between Curves

## Problem Statement

### Problem 4. Area Between Curves

Find the area of the region bounded by the graphs

$$
y=x
$$

and

$$
y=x^2.
$$

First find the intersection points and justify which function is greater on the relevant interval.

## Solution

Intersections satisfy $x=x^2$, so $x(x-1)=0$ and the curves meet at $(0,0)$ and $(1,1)$. On $[0,1]$,

$$
x-x^2=x(1-x)\ge0,
$$

so the line $y=x$ lies above the parabola $y=x^2$. The bounded region is between them over this interval, and its area is

$$
A=\int_0^1(x-x^2)\,dx
=\left[\frac{x^2}{2}-\frac{x^3}{3}\right]_0^1
=\frac12-\frac13=\frac16.
$$

**Final answer:** The bounded area is $\boxed{\frac16}$ square units.