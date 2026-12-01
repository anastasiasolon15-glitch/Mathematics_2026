# Problem 9: Definite Integral and Geometric Area

## Problem Statement

### Problem 9. Definite Integral and Geometric Area

Compute

$$
\int_{-1}^{2}x\,dx.
$$

Then separately compute the areas of the parts of the graph below and above the $x$-axis and explain the difference between the definite integral and geometric area.

## Solution

An antiderivative is $F(x)=x^2/2$. Therefore

$$
\int_{-1}^{2}x\,dx
=\left[\frac{x^2}{2}\right]_{-1}^{2}
=2-\frac12=\frac32.
$$

For geometric areas, on $[-1,0]$ the line is below the axis and forms a triangle with base $1$ and height $1$, so its area is $1/2$. On $[0,2]$ it is above the axis and forms a triangle with base $2$ and height $2$, so its area is $2$. The total geometric area is

$$
\frac12+2=\frac52.
$$

The definite integral is signed accumulation: it subtracts the below-axis area from the above-axis area, giving $2-\frac12=\frac32$. Geometric area adds both positive areas, giving $5/2$.

**Final answer:** The signed integral is $\boxed{\frac32}$; the total geometric area is $\boxed{\frac52}$.