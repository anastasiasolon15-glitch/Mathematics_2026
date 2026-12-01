# Problem 3: Recognizing Basic Antiderivatives

## Problem Statement

### Problem 3. Recognizing Basic Antiderivatives

Compute

$$
\int\left(2e^x+3\cos x-4\sin x\right)\,dx.
$$

Match each term with a known derivative and verify the entire result with one differentiation.

## Solution

Use $(e^x)'=e^x$, $(\sin x)'=\cos x$, and $(\cos x)'=-\sin x$. By linearity, integrate each term:

$$
\int\left(2e^x+3\cos x-4\sin x\right)\,dx
=2e^x+3\sin x+4\cos x+C.
$$

The last term has a positive sign because $(4\cos x)'=-4\sin x$. Differentiate the full result:

$$
(2e^x+3\sin x+4\cos x+C)'
=2e^x+3\cos x-4\sin x.
$$

**Final answer:** $\boxed{2e^x+3\sin x+4\cos x+C}$.
