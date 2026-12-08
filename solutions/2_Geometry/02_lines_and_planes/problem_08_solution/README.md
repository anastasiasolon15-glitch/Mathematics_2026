# Exercise 8: Intersection Point of a Line and a Plane

## Problem Statement

**Given:** The line

$$
(x,y,z)=(1,0,2)+t(1,2,-1)
$$

and the plane $x+y+z=4$.

**Required:** Find their intersection point and verify that it satisfies both the line and plane equations.

## Solution

The line is

$$
(x,y,z)=(1+t,2t,2-t).
$$

Substitute into $x+y+z=4$:

$$
(1+t)+2t+(2-t)=4.
$$

Hence

$$
3+2t=4,\qquad t=\frac12.
$$

The intersection point is

$$
\left(1+\frac12,\,2\cdot\frac12,\,2-\frac12\right)
=\left(\frac32,1,\frac32\right).
$$

Check:

$$
\frac32+1+\frac32=4.
$$

The point also satisfies the line description at $t=\frac12$:

$$
(1,0,2)+\frac12(1,2,-1)=\left(\frac32,1,\frac32\right).
$$
