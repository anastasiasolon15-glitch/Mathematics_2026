# Problem 6: Shifted Ellipse

## Problem Statement

### Exercise 6. Shifted Ellipse

Reduce

$$
4x^2+9y^2-16x+18y-11=0
$$

to canonical form. Give the center and semiaxis lengths. Check that substituting the coordinates of the center into the left-hand side gives a value consistent with the form you obtained.

## Solution

Group terms and complete the squares:

$$
4(x^2-4x)+9(y^2+2y)-11=0,
$$

$$
4\big((x-2)^2-4\big)+9\big((y+1)^2-1\big)-11=0.
$$

Thus

$$
4(x-2)^2+9(y+1)^2=36,
$$

or, after dividing by $36$,

$$
\frac{(x-2)^2}{9}+\frac{(y+1)^2}{4}=1.
$$

The center is $(2,-1)$. The semiaxis lengths are $3$ along the $x$-axis and $2$ along the $y$-axis.

At the center, the left-hand side of the original equation is

$$
4(2)^2+9(-1)^2-16(2)+18(-1)-11
=16+9-32-18-11=-36.
$$

This agrees with the completed-square equation $4(x-2)^2+9(y+1)^2-36=0$: at the center both squared terms vanish and the left-hand side is $-36$.

**Final answer:** The canonical ellipse is $\frac{(x-2)^2}{9}+\frac{(y+1)^2}{4}=1$, centered at $(2,-1)$, with semiaxes $3$ and $2$.