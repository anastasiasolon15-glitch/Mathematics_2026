# Problem 7: A Trigonometric Function

## Problem Statement

### Problem 7. A Trigonometric Function

On $[0,2\pi]$, find the intervals of monotonicity and the extrema of

$$
f(x)=\sin x+\cos x.
$$

Include the endpoints of the interval and compare the function values at the critical points and at the endpoints.

## Solution

Differentiate:

$$
f'(x)=\cos x-\sin x.
$$

Critical points satisfy $\tan x=1$, giving $x=\pi/4$ and $x=5\pi/4$ in the interval. The derivative is positive on $[0,\pi/4)$, negative on $(\pi/4,5\pi/4)$, and positive on $(5\pi/4,2\pi]$. Thus the function increases, decreases, then increases.

Evaluate the critical points and endpoints:

$$
f(0)=1,\quad f(\pi/4)=\sqrt2,\quad f(5\pi/4)=-\sqrt2,\quad f(2\pi)=1.
$$

Comparing these values shows the absolute maximum is $\sqrt2$ at $x=\pi/4$, and the absolute minimum is $-\sqrt2$ at $x=5\pi/4$. The endpoint values are both $1$ and are neither absolute extreme.

**Final answer:** Increasing on $\boxed{[0,\pi/4]\text{ and }[5\pi/4,2\pi]}$, decreasing on $\boxed{[\pi/4,5\pi/4]}$; absolute maximum $\boxed{\sqrt2}$ and minimum $\boxed{-\sqrt2}$.