# Problem 13: Intersection of a Sphere and a Plane

## Problem Statement

### Exercise 13. Intersection of a Sphere and a Plane

Given the sphere

$$
x^2+y^2+z^2=25
$$

and the plane $z=3$, find the equation of the intersection curve and its radius. Then describe what happens for $z=c$ depending on $c$.

## Solution

On the plane $z=3$, substitute into the sphere equation:

$$
x^2+y^2+3^2=25
\quad\Longrightarrow\quad
x^2+y^2=16.
$$

The intersection is a circle in the plane $z=3$, centered at $(0,0,3)$ with radius $4$.

More generally, on $z=c$ the sphere gives

$$
x^2+y^2=25-c^2.
$$

If $|c|<5$, the intersection is a circle centered at $(0,0,c)$ with radius $\sqrt{25-c^2}$. If $|c|=5$, it is a single tangent point $(0,0,c)$ (radius $0$). If $|c|>5$, the right-hand side is negative, so there is no real intersection.

**Final answer:** At $z=3$ the intersection is $x^2+y^2=16$ with radius $4$; for $z=c$ it is a circle of radius $\sqrt{25-c^2}$ when $|c|<5$, a point when $|c|=5$, and empty when $|c|>5$.