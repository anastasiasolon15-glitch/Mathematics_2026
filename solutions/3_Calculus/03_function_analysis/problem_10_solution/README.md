# Problem 10: Complete Function Analysis

## Problem Statement

### Problem 10. Complete Function Analysis

Perform a complete analysis of

$$
f(x)=\frac{x}{x^2+1}.
$$

Include the domain, symmetry, zeros, limits, monotonicity, extrema, and convexity. Finally, produce a sketch based only on this information.

## Solution

The denominator is always positive, so the domain is $\mathbb R$. Since $f(-x)=-f(x)$, the function is odd; its only zero is $x=0$. Its end limits are

$$
\lim_{x\to\infty}f(x)=0^+,\qquad
\lim_{x\to-\infty}f(x)=0^-,
$$

so $y=0$ is a horizontal asymptote.

The first derivative is

$$
f'(x)=\frac{1-x^2}{(x^2+1)^2}.
$$

It is negative for $|x|>1$ and positive for $|x|<1$. Thus $f$ decreases on $(-\infty,-1)$, increases on $(-1,1)$, and decreases on $(1,\infty)$. It has a minimum $f(-1)=-1/2$ and maximum $f(1)=1/2$.

For convexity, differentiate again:

$$
f''(x)=\frac{2x(x^2-3)}{(x^2+1)^3}.
$$

The denominator is positive. The inflection abscissae are $-\sqrt3,0,\sqrt3$, where the numerator changes sign. The function is concave down on $(-\infty,-\sqrt3)$ and $(0,\sqrt3)$, and concave up on $(-\sqrt3,0)$ and $(\sqrt3,\infty)$. The inflection points are

$$
\left(-\sqrt3,-\frac{\sqrt3}{4}\right),\quad (0,0),\quad
\left(\sqrt3,\frac{\sqrt3}{4}\right).
$$

**Sketch description:** Use odd symmetry about the origin, the horizontal asymptote $y=0$, the minimum $(-1,-1/2)$, the maximum $(1,1/2)$, and the three inflection points to draw the curve rising through the origin and approaching zero at both ends.

**Final answer:** Domain $\mathbb R$, odd, zero at $0$, horizontal asymptote $y=0$, extrema $(-1,-1/2)$ and $(1,1/2)$, with convexity and inflection points as listed.

![Labeled complete-function sketch with extrema and inflection points](graph.svg)