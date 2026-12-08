# Problem 12: A Function with an Absolute Value

## Problem Statement

### Problem 12. A Function with an Absolute Value

Analyze

$$
f(x)=|x^2-4|.
$$

First sketch $x^2-4$, then explain the effect of the absolute value. Indicate the points where the derivative does not exist and justify the reason geometrically.

## Solution

The graph of $q(x)=x^2-4$ is an upward-opening parabola with vertex $(0,-4)$ and zeros $x=\pm2$. Taking the absolute value leaves the portions with $q(x)\ge0$ unchanged and reflects the portion below the $x$-axis upward. Therefore

$$
f(x)=
\begin{cases}
x^2-4,&|x|\ge2,\\
4-x^2,&|x|<2.
\end{cases}
$$

For $x<-2$ and $x>2$, $f'(x)=2x$; for $-2<x<2$, $f'(x)=-2x$. At $x=-2$, the left derivative is $-4$ and the right derivative is $4$. At $x=2$, the left derivative is $-4$ and the right derivative is $4$. Since the one-sided slopes disagree, the derivative does not exist at either point; geometrically each is a sharp corner where the reflected and unchanged pieces meet.

The zeros $(-2,0)$ and $(2,0)$ are minima, and the middle reflected arc has a local maximum $(0,4)$.

**Final answer:** $f$ is piecewise as above and is not differentiable at $\boxed{x=\pm2}$ because of corners.

![Labeled sketch of the absolute-value parabola with corners and extrema](graph.svg)