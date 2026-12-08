# Exercise 7: A Line Relative to a Plane

## Problem Statement

**Given:** The line and plane

$$
L:(x,y,z)=(1,1,0)+t(1,-1,0),\qquad \Pi:x+y+z=2,
$$

**Required:** Determine whether the line intersects the plane at one point, is parallel to it, or lies in it. Explain the role of the dot product of the direction vector and plane normal.

## Solution

The line direction is $v=(1,-1,0)$, and the plane normal is $n=(1,1,1)$. Their dot product is

$$
n\cdot v=1-1+0=0.
$$

Thus the line is parallel to the plane.

Test the line point $p=(1,1,0)$:

$$
1+1+0=2.
$$

It satisfies the plane equation, so the entire line lies in the plane.
