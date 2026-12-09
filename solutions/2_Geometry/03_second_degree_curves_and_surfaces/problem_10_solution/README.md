# Problem 10: Paraboloids

## Problem Statement

### Exercise 10. Paraboloids

Compare

$$
z=x^2+y^2
$$

and

$$
z=x^2-y^2.
$$

For each surface, describe the cross-sections $x=0$, $y=0$, and $z=c$, then make a qualitative sketch.

## Solution

### Surface 1: $z=x^2+y^2$

- At $x=0$, $z=y^2$, an upward-opening parabola in the $yz$-plane.
- At $y=0$, $z=x^2$, an upward-opening parabola in the $xz$-plane.
- At $z=c$, $x^2+y^2=c$. If $c>0$, this is a circle of radius $\sqrt c$; if $c=0$, it is the origin; if $c<0$, there are no real points.

**Sketch:** The two vertical sections open upward and the horizontal circular sections grow with height. Draw a bowl opening upward with vertex at the origin.

### Surface 2: $z=x^2-y^2$

- At $x=0$, $z=-y^2$, a downward-opening parabola in the $yz$-plane.
- At $y=0$, $z=x^2$, an upward-opening parabola in the $xz$-plane.
- At $z=c$, $x^2-y^2=c$. For $c>0$ this is a hyperbola opening along the $x$-direction; for $c<0$ it opens along the $y$-direction. For $c=0$, it factors as $(x-y)(x+y)=0$, the two lines $y=\pm x$.

**Sketch:** The vertical sections curve upward in one direction and downward in the perpendicular direction. Draw a saddle through the origin.

**Final answer:** $z=x^2+y^2$ is an upward-opening bowl with circular horizontal sections; $z=x^2-y^2$ is a saddle with hyperbolic horizontal sections (and two intersecting lines at height zero).

![Axonometric wireframe sketches of the upward bowl and saddle surfaces](graph.svg)