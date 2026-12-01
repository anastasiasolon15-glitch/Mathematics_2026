# Problem 8: Choosing the Factors in Integration by Parts

## Problem Statement

### Problem 8. Choosing the Factors in Integration by Parts

Compute

$$
\int x\cos x\,dx.
$$

Before calculating, justify why it is convenient to differentiate $x$ and integrate $\cos x$, rather than the other way around.

## Solution

Choose $u=x$ and $dv=\cos x\,dx$. Then $du=dx$ and $v=\sin x$. Integration by parts gives

$$
\int x\cos x\,dx=x\sin x-\int\sin x\,dx
=x\sin x+\cos x+C.
$$

This choice is convenient because differentiating $x$ reduces it to $1$, simplifying the remaining integral. Reversing the roles would require integrating $x$ to $x^2/2$ and differentiating $\cos x$, producing a more complicated integral involving $x^2\sin x$.

Check by differentiation:

$$
(x\sin x+\cos x+C)'=\sin x+x\cos x-\sin x=x\cos x.
$$

**Final answer:** $\boxed{x\sin x+\cos x+C}$.