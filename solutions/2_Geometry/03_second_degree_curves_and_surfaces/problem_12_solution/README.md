# Problem 12: Recognizing a Surface from Cross-Sections

## Problem Statement

### Exercise 12. Recognizing a Surface from Cross-Sections

A certain surface has the following properties:
- the cross-section $z=0$ is a point,
- for $z>0$, the cross-sections $z=\mathrm{const}$ are circles with increasing radius,
- vertical cross-sections through the $Oz$ axis are parabolas.

Propose a simple equation for such a surface and justify your choice.

## Solution

Choose

$$
x^2+y^2=z.
$$

At $z=0$, this gives $x^2+y^2=0$, so the section is only $(0,0,0)$. At a fixed $z>0$,

$$
x^2+y^2=z,
$$

is a circle of radius $\sqrt z$, which increases as $z$ increases.

For any vertical plane through the $Oz$ axis, let $u$ denote the horizontal coordinate in that plane. The equation reduces to $u^2=z$, a parabola. In particular, the sections $x=0$ and $y=0$ are $z=y^2$ and $z=x^2$.

This equation is the simplest rotationally symmetric choice satisfying all three properties. More generally, $x^2+y^2=kz$ for any $k>0$ has the same qualitative properties, but $k=1$ gives the requested simple example.

**Final answer:** One suitable equation is $x^2+y^2=z$.