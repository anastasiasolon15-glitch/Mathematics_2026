# Problem 11: Two Similar Surfaces

## Problem Statement

### Exercise 11. Two Similar Surfaces

Compare

$$
x^2+y^2-z^2=1
$$

and

$$
x^2+y^2-z^2=-1.
$$

For several values $z=c$, check whether the cross-section exists and what its radius is. Based on this, describe qualitatively the difference between the surfaces and make sketches.

## Solution

At $z=c$, the first surface gives

$$
x^2+y^2=1+c^2.
$$

This is a circle for every real $c$, with radius $\sqrt{1+c^2}$. For example, at $c=0$ the radius is $1$, at $c=1$ and $c=-1$ it is $\sqrt2$, and at $c=2$ and $c=-2$ it is $\sqrt5$. The radius is smallest at $z=0$ and increases in both directions. The surface is connected and has a narrow waist at $z=0$.

For the second surface,

$$
x^2+y^2=c^2-1.
$$

A real cross-section exists only if $c^2-1\ge0$:

- If $|c|>1$, it is a circle of radius $\sqrt{c^2-1}$.
- If $|c|=1$, it is a single point of radius $0$.
- If $|c|<1$, there are no real points.

For example, at $c=0$ there is no section; at $c=\pm1$ there is a point; and at $c=\pm2$ there is a circle of radius $\sqrt3$. This produces two disconnected pieces, one above $z=1$ and one below $z=-1$, each widening away from its tip.

**Sketches:** Draw the first surface as a connected, waisted surface with circular sections at every height. Draw the second as two separate bowl-like sheets beginning at $(0,0,\pm1)$ and widening outward.

**Final answer:** The equation with right-hand side $1$ has circular sections of radius $\sqrt{1+c^2}$ for every $c$; the equation with right-hand side $-1$ has sections only for $|c|\ge1$, of radius $\sqrt{c^2-1}$ (a point at equality).

![Axonometric wireframes of the one-sheet and two-sheet hyperboloids](graph.svg)