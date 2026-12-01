# Problem 9: Minimizing the Material Used for a Can

## Problem Statement

### Problem 9. Minimizing the Material Used for a Can

A closed cylinder has fixed volume $V$.

1. Write the volume constraint.
2. Eliminate one of the variables.
3. Express the surface area as a function of the radius $r$.
4. Find the relation between the height $h$ and the radius $r$ for which the material usage is minimal.

Interpret the obtained relation geometrically.

## Solution

1. A cylinder of radius $r>0$ and height $h>0$ has volume

   $$
   \pi r^2h=V.
   $$

2. Solve the constraint for $h$:

   $$
   h=\frac{V}{\pi r^2}.
   $$

3. The closed cylinder has two circular ends and a lateral area, so

   $$
   S=2\pi r^2+2\pi rh
   =2\pi r^2+\frac{2V}{r},\qquad r>0.
   $$

4. Differentiate:

   $$
   S'(r)=4\pi r-\frac{2V}{r^2}.
   $$

   Setting $S'(r)=0$ gives $4\pi r^3=2V$, or $V=2\pi r^3$. Substituting into the constraint yields $h=2r$. Also,

   $$
   S''(r)=4\pi+\frac{4V}{r^3}>0,
   $$

   so this critical point is a local minimum. As $S(r)\to\infty$ when $r\to0^+$ or $r\to\infty$, it is the global minimum. Geometrically, the optimal height equals the diameter.

**Final answer:** Material use is minimized when $\boxed{h=2r}$.