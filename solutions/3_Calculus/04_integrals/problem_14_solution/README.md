# Problem 14: A Piecewise-Defined Function

## Problem Statement

### Problem 14. A Piecewise-Defined Function

Let

$$
f(x)=
\begin{cases}
x+1,&-1\le x<1, \\
2,&1\le x\le3.
\end{cases}
$$

Sketch the graph, decide where to split the integral, compute

$$
\int_{-1}^{3}f(x)\,dx
$$

and verify the result geometrically.

## Solution

![Labeled graph of the piecewise function, with the triangle and rectangle areas shaded](graph.svg)

The formula changes at $x=1$, so split the integral there:

$$
\int_{-1}^{3}f(x)\,dx
=\int_{-1}^{1}(x+1)\,dx+\int_1^3 2\,dx.
$$

Evaluate each part:

$$
\int_{-1}^{1}(x+1)\,dx
=\left[\frac{x^2}{2}+x\right]_{-1}^{1}
=2,
$$

$$
\int_1^3 2\,dx=2(3-1)=4.
$$

The total is $6$. For a sketch, draw the line segment from $(-1,0)$ to $(1,2)$, followed by the horizontal segment $y=2$ through $x=3$. Geometrically, the first part is a triangle of area $\frac12(2)(2)=2$; the second is a rectangle of area $(2)(2)=4$. Their sum confirms the integral. The branches agree at $x=1$, so the endpoint convention does not affect the integral.

**Final answer:** $\boxed{\int_{-1}^{3}f(x)\,dx=6}$.