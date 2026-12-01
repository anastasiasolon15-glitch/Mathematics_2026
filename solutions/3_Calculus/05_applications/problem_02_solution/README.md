# Problem 2: Maximum Area of a Rectangle

## Problem Statement

### Problem 2. Maximum Area of a Rectangle

A rectangle has perimeter $40$.

1. Write its area as a function of the length of one side.
2. Determine the domain of this function resulting from the geometry of the problem.
3. Find the dimensions that give the maximum area.
4. Justify that the point found actually gives a maximum.

## Solution

Let one side have length $x$. If the other side is $y$, then $2x+2y=40$, so $y=20-x$. The area function is

$$
A(x)=x(20-x)=20x-x^2.
$$

For a nondegenerate rectangle both sides must be positive, so $0<x<20$. Differentiate:

$$
A'(x)=20-2x.
$$

The only critical point in the domain is $x=10$, giving $y=10$. Since

$$
A''(x)=-2<0,
$$

the area function is strictly concave down and the critical point is a maximum. Equivalently, $A(x)=100-(x-10)^2$.

**Final answer:** A $10\times10$ square gives the maximum area $\boxed{100}$ square units.