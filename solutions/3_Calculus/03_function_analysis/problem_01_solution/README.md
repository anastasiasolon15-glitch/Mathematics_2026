# Problem 1: A Cubic Polynomial

## Problem Statement

### Problem 1. A Cubic Polynomial

Analyze the monotonicity and extrema of

$$
f(x)=x^3-3x^2+2.
$$

Sketch the graph based on the results and mark the critical points.

## Solution

Differentiate:

$$
f'(x)=3x^2-6x=3x(x-2).
$$

The critical points are $x=0$ and $x=2$. The sign of the factors gives $f'>0$ on $(-\infty,0)$, $f'<0$ on $(0,2)$, and $f'>0$ on $(2,\infty)$. Hence $f$ increases, then decreases, then increases. Since the sign changes from positive to negative at $0$, there is a local maximum $f(0)=2$. At $x=2$ the sign changes from negative to positive, giving a local minimum $f(2)=-2$.

For a sketch, the cubic tends to $-\infty$ as $x\to-\infty$ and $+\infty$ as $x\to+\infty$. Its zeros are $x=1$ and $x=1\pm\sqrt3$, since

$$
f(x)=(x-1)(x^2-2x-2).
$$

The critical points to mark are $(0,2)$ and $(2,-2)$. The inflection point is $(1,0)$, because $f''(x)=6x-6$ changes sign at $1$.

**Final answer:** Increasing on $\boxed{(-\infty,0)\text{ and }(2,\infty)}$, decreasing on $\boxed{(0,2)}$; local maximum $(0,2)$ and local minimum $(2,-2)$.

![Labeled sketch of the cubic, critical points, and inflection point](graph.svg)