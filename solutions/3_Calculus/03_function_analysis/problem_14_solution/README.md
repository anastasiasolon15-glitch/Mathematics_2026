# Problem 14: Reconstructing Information from the Derivative

## Problem Statement

### Problem 14. Reconstructing Information from the Derivative

It is known that

$$
f'(x)=(x-1)(x+2).
$$

Determine the monotonicity and the locations of the extrema, and sketch a possible qualitative shape of the function. Then, for

$$
g(x)=\frac{x^3}{3}+\frac{x^2}{2}-2x
$$

verify that $g'(x)=(x-1)(x+2)$, and compare the specific graph with the earlier qualitative sketch.

## Solution

The derivative is a quadratic with positive leading coefficient and zeros $-2$ and $1$. Therefore it is positive on $(-\infty,-2)$ and $(1,\infty)$ and negative on $(-2,1)$. Any differentiable function with this derivative increases, decreases, then increases, with a local maximum at $x=-2$ and a local minimum at $x=1$. Its vertical position is not determined by the derivative alone, so sketch any curve with this pattern.

For the given function,

$$
g'(x)=x^2+x-2=(x-1)(x+2),
$$

as required. Its extrema are

$$
g(-2)=-\frac83+2+4=\frac{10}{3},\qquad
g(1)=\frac13+\frac12-2=-\frac76.
$$

Thus the specific graph has a local maximum $(-2,10/3)$ and local minimum $(1,-7/6)$, matching the qualitative sketch. Any two antiderivatives of the same derivative differ by a constant, so their monotonicity and extremum locations agree while their vertical positions can differ.

**Final answer:** Increasing on $\boxed{(-\infty,-2)\text{ and }(1,\infty)}$, decreasing on $\boxed{(-2,1)}$; local maximum at $x=-2$, minimum at $x=1$; for $g$, the extrema are $\boxed{(-2,10/3)}$ and $\boxed{(1,-7/6)}$.

![Labeled sketch of g(x) with its maximum and minimum](graph.svg)