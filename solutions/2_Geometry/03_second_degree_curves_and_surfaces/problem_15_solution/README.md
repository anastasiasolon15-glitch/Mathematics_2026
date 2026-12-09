# Problem 15: Recognition and Sketch Without a Given Name

## Problem Statement

### Exercise 15. Recognition and Sketch Without a Given Name

Consider the two equations:

$$
4x^2+9y^2-8x+36y+4=0,
$$

$$
4x^2+y^2=z^2.
$$

For the first equation, reduce it to canonical form, recognize the curve, give its most important features, and make a sketch.

For the second equation, do not begin by using a ready-made name for the surface. First describe the cross-sections $z=c$ and the cross-sections by the planes $x=0$ and $y=0$, paying attention to the different scales along the axes. Only then identify the surface and make a sketch.

## Solution

### First equation

Complete the squares:

$$
4(x^2-2x)+9(y^2+4y)+4=0,
$$

$$
4\big((x-1)^2-1\big)+9\big((y+2)^2-4\big)+4=0.
$$

Therefore

$$
4(x-1)^2+9(y+2)^2=36,
$$

or

$$
\frac{(x-1)^2}{9}+\frac{(y+2)^2}{4}=1.
$$

This is an ellipse centered at $(1,-2)$, with horizontal semiaxis $3$ and vertical semiaxis $2$. Its vertices are $(4,-2)$ and $(-2,-2)$; its co-vertices are $(1,0)$ and $(1,-4)$. Since $c^2=3^2-2^2=5$, its foci are $(1\pm\sqrt5,-2)$.

**Sketch:** Draw an ellipse centered at $(1,-2)$, wider horizontally, through the four vertices and co-vertices.

### Second equation: cross-sections first

At $z=c$,

$$
4x^2+y^2=c^2.
$$

For $c\ne0$, this is an ellipse centered at $(0,0,c)$ in the horizontal plane, with semiaxis $|c|/2$ in the $x$-direction and $|c|$ in the $y$-direction. At $c=0$, the section is just the origin. The sections widen linearly as $|c|$ increases, and the $y$ semiaxis is twice the $x$ semiaxis.

In the plane $x=0$, the equation becomes

$$
y^2=z^2,
$$

so the section consists of the lines $y=z$ and $y=-z$.

In the plane $y=0$, it becomes

$$
4x^2=z^2,
$$

so the section consists of $z=2x$ and $z=-2x$ (equivalently, $x=\pm z/2$). This confirms the different scales in the two vertical directions.

These sections identify the surface as an elliptic double cone with vertex at the origin and axis along $z$.

**Sketch:** Draw two nappes meeting at the origin; horizontal sections are ellipses, twice as wide in $y$ as in $x$, and the vertical sections are the line pairs just found.

**Final answers:** The first equation is the ellipse $\frac{(x-1)^2}{9}+\frac{(y+2)^2}{4}=1$, centered at $(1,-2)$ with semiaxes $3$ and $2$. The second equation describes an elliptic double cone, with horizontal section semiaxes $|c|/2$ and $|c|$ at $z=c$.

![Labeled sketch of the translated ellipse and axonometric wireframe of the elliptic double cone](graph.svg)