# Problem 8: The Second Derivative

## Problem Statement

### Problem 8. The Second Derivative

For

$$
f(x)=x^4-4x^2
$$

find the local extrema, intervals of convexity and concavity, and inflection points. Sketch the graph and mark all the identified features on it.

## Solution

Differentiate:

$$
f'(x)=4x^3-8x=4x(x^2-2).
$$

Critical points are $x=-\sqrt2,0,\sqrt2$. The derivative signs are negative, positive, negative, positive across the four intervals determined by these points. Thus there are local minima at $x=\pm\sqrt2$, where $f=-4$, and a local maximum at $x=0$, where $f=0$.

The second derivative is

$$
f''(x)=12x^2-8=4(3x^2-2).
$$

It is positive when $|x|>\sqrt{2/3}$ and negative when $|x|<\sqrt{2/3}$. Therefore the graph is convex (concave upward) on $(-\infty,-\sqrt{2/3})$ and $(\sqrt{2/3},\infty)$, and concave downward on $(-\sqrt{2/3},\sqrt{2/3})$. At each change of sign, the function has an inflection point:

$$
\left(-\sqrt{\frac23},-\frac{20}{9}\right),\qquad
\left(\sqrt{\frac23},-\frac{20}{9}\right).
$$

For the sketch, use even symmetry, the two minima at $(\pm\sqrt2,-4)$, the central maximum $(0,0)$, and the inflection points above. Since $f(x)\to+\infty$ at both ends, the graph has a W shape.

**Final answer:** Local minima $(\pm\sqrt2,-4)$; local maximum $(0,0)$; inflection points $\boxed{(\pm\sqrt{2/3},-20/9)}$; convex outside and concave downward between them.

![Labeled sketch of the quartic with extrema and inflection points](graph.svg)