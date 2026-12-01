# Problem 11: A Parameter and the Number of Extrema

## Problem Statement

### Problem 11. A Parameter and the Number of Extrema

For

$$
f_a(x)=x^3-3ax
$$

depending on $a$, determine the number of critical points and their character. Separate the parameter cases and justify why the structure of the graph changes.

## Solution

Differentiate:

$$
f_a'(x)=3x^2-3a=3(x^2-a).
$$

- If $a<0$, then $x^2-a>0$ for every $x$, so there are no critical points and the function is strictly increasing.
- If $a=0$, then $f'_0(x)=3x^2$ vanishes only at $x=0$ and is positive on both sides. There is one critical point, a stationary inflection point, but no extremum.
- If $a>0$, then the critical points are $x=\pm\sqrt a$. The derivative is positive outside these points and negative between them. Thus $x=-\sqrt a$ is a local maximum and $x=\sqrt a$ a local minimum:

  $$
  f_a(-\sqrt a)=2a^{3/2},\qquad f_a(\sqrt a)=-2a^{3/2}.
  $$

The graph structure changes when $a$ passes through zero: for positive $a$ the derivative has two real zeros and the graph has a max and min; at zero they merge into a stationary inflection; for negative $a$ there are no stationary points.

**Final answer:** For $a<0$: no critical points; for $a=0$: one stationary inflection at $0$; for $a>0$: two critical points, a maximum at $-\sqrt a$ and a minimum at $\sqrt a$.