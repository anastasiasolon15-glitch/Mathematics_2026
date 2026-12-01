# Problem 11: Volume of a Solid of Revolution

## Problem Statement

### Problem 11. Volume of a Solid of Revolution

The region under the graph

$$
y=\sqrt{x},\qquad x\in[0,4],
$$

is rotated about the $x$-axis.

1. Construct the integral describing the volume using the disk method.
2. Compute the volume.
3. Explain where the factor $\pi y^2$ in the integral comes from.

## Solution

At each $x\in[0,4]$, rotation about the $x$-axis makes a disk of radius $y=\sqrt{x}$. Its area is $\pi y^2=\pi x$, so the disk method gives

$$
V=\int_0^4\pi(\sqrt{x})^2\,dx
=\pi\int_0^4x\,dx
=\pi\left[\frac{x^2}{2}\right]_0^4
=8\pi.
$$

The factor $\pi y^2$ is the area of a circular cross-section of radius $y$; integrating these areas across the $x$-interval sums the volume of the disks.

**Final answer:** $\boxed{V=8\pi\ \text{cubic units}}$.