# Problem 1: Motion — from Position to Velocity

## Problem Statement

### Problem 1. Motion — from Position to Velocity

The position of a point is described by

$$
s(t)=t^3-6t^2+9t+2,\qquad t\ge0.
$$

1. Determine the velocity and acceleration.
2. Find the times at which the point stops.
3. Determine on which intervals the point moves in the positive direction of the axis and on which intervals it moves in the negative direction.

## Solution

Velocity is the derivative of position, and acceleration is the derivative of velocity:

$$
v(t)=s'(t)=3t^2-12t+9=3(t-1)(t-3),
\qquad
a(t)=v'(t)=6t-12.
$$

The point stops when $v(t)=0$, which occurs at $t=1$ s and $t=3$ s. On the given domain $t\ge0$, the sign of the factors shows $v>0$ for $0\le t<1$ and $t>3$, and $v<0$ for $1<t<3$. At the stopping instants, the velocity is zero.

**Final answer:** $v(t)=\boxed{3(t-1)(t-3)}$, $a(t)=\boxed{6t-12}$; it stops at $\boxed{t=1,3}$ s, moves positively on $[0,1)$ and $(3,\infty)$, and negatively on $(1,3)$.