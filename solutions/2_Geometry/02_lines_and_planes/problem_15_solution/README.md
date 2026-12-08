# Exercise 15: Complete Classification of a Line Relative to a Plane

## Problem Statement

**Given:** A line and plane in vector form,

$$
L:p+tv,\qquad \Pi:n\cdot x=d.
$$

**Required:** State the conditions for the line to have exactly one intersection point with the plane, be parallel to it with no common points, or lie entirely in it. Give a numerical example of each case.

## Solution

Let

$$
L:p+tv,\qquad \Pi:n\cdot x=d.
$$

Substitute $x=p+tv$ into the plane equation:

$$
n\cdot(p+tv)=d
$$

and expand the dot product:

$$
n\cdot p+t(n\cdot v)=d.
$$

Rearranging gives the substitution equation

$$
t(n\cdot v)=d-n\cdot p.
$$

The classifications are:

- **One intersection point:** $n\cdot v\neq0$. Then

$$
t=\frac{d-n\cdot p}{n\cdot v}.
$$

- **Parallel with no common points:** $n\cdot v=0$ and $d-n\cdot p\neq0$, so the substitution equation becomes the contradiction $0=d-n\cdot p$.
- **Line contained in the plane:** $n\cdot v=0$ and $d-n\cdot p=0$, so every point on the line satisfies the plane equation.

## Numerical examples

### One intersection

Let

$$
p=(0,0,0),\quad v=(1,0,0),
$$

and let the plane be $x=2$. Then $n=(1,0,0)$, so $n\cdot v=1\neq0$, and the intersection is $(2,0,0)$.

### Parallel with no common point

Keep $v=(0,1,0)$ and take $p=(0,0,0)$ with the plane $x=2$. Then $n\cdot v=0$ and $d-n\cdot p=2\neq0$, so substitution gives the contradiction $0=2$. The line has coordinates $(0,t,0)$ and never reaches $x=2$.

### Contained in the plane

Let

$$
p=(0,0,0),\quad v=(0,1,0),
$$

and take the plane $x=0$. Here $n\cdot v=0$ and $d-n\cdot p=0$, so every point $(0,t,0)$ lies in the plane.
