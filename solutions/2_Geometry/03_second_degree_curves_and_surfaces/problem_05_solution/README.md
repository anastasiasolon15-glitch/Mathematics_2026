# Problem 5: Hyperbola and Asymptotes

## Problem Statement

### Exercise 5. Hyperbola and Asymptotes

For

$$
\frac{x^2}{16}-\frac{y^2}{9}=1,
$$

find the intercepts with the $x$-axis, the asymptotes, and make a sketch. Explain why the asymptotes describe the behavior of the curve far from the center.

## Solution

For the $x$-intercepts, set $y=0$:

$$
\frac{x^2}{16}=1 \quad\Longrightarrow\quad x=\pm4.
$$

The intercepts are $(4,0)$ and $(-4,0)$.

For a hyperbola $\frac{x^2}{a^2}-\frac{y^2}{b^2}=1$, the asymptotes are $y=\pm\frac ba x$. Here $a=4$ and $b=3$, so

$$
y=\frac34x,\qquad y=-\frac34x.
$$

**Sketch:** Draw the two asymptotes through the origin, mark the vertices $(\pm4,0)$, then draw the two branches opening left and right, approaching the corresponding asymptotes.

To see why these lines describe the curve far from the center, write the equation as

$$
y^2=\frac{9}{16}x^2-9.
$$

For large $|x|$, the constant $-9$ is small relative to the $x^2$ term, so $y$ is approximately $\pm\frac34x$. More precisely, the difference between each branch and its corresponding asymptote tends to zero as $|x|\to\infty$.

**Final answer:** The $x$-intercepts are $(\pm4,0)$ and the asymptotes are $y=\pm\frac34x$.

![Labeled graph of the horizontal hyperbola and its asymptotes](graph.svg)