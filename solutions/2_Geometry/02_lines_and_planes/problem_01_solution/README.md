# Exercise 1: Line Through Two Points

## Problem Statement

**Given:** The points $A=(1,2)$ and $B=(4,-1)$.

**Required:** Find the line through $A$ and $B$ in parametric and general form, identify a direction vector and a normal vector, and verify that both points satisfy the resulting equation.

## Solution

The direction vector is

$$
\vec{AB}=B-A=(4-1,-1-2)=(3,-3).
$$

A parametrization is

$$
(x,y)=(1,2)+t(3,-3).
$$

Thus $x=1+3t$ and $y=2-3t$. Eliminating $t$ gives

$$
x+y=3.
$$

This is the general form. A normal vector is $(1,1)$.

Checks:

$$
A=(1,2):\ 1+2=3,\qquad B=(4,-1):\ 4-1=3.
$$
