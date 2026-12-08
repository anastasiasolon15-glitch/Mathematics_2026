# Problem 12: Symmetry, Sign, and Absolute Value

## Problem Statement

### Problem 12. Symmetry, Sign, and Absolute Value

Compare

$$
\int_{-2}^{2}x\,dx
$$

and

$$
\int_{-2}^{2}|x|\,dx.
$$

Before calculating, predict the results from symmetry and a sketch, then carry out the calculation and explain the difference.

## Solution

![Labeled graphs of y=x and y=|x| on [-2,2], showing signed cancellation and positive area](graph.svg)

The function $x$ is odd, and the interval is symmetric about zero, so its signed integral is zero:

$$
\int_{-2}^{2}x\,dx=0.
$$

Geometrically, the triangle below the axis on $[-2,0]$ cancels the equal triangle above the axis on $[0,2]$.

The function $|x|$ is even and is nonnegative. By symmetry,

$$
\int_{-2}^{2}|x|\,dx
=2\int_0^2x\,dx
=2\left[\frac{x^2}{2}\right]_0^2=4.
$$

Its graph is a V with vertex $(0,0)$; the two triangles each have area $2$, so the total area is $4$. The first integral records signed area and cancellation, while the second integrates nonnegative values.

**Final answers:** $\boxed{\int_{-2}^{2}x\,dx=0}$ and $\boxed{\int_{-2}^{2}|x|\,dx=4}$.