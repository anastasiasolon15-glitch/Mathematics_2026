# Problem 13: A Multi-Layer Composition

## Problem Statement

### Problem 13. A Multi-Layer Composition

For

$$
f(x)=e^{\sin(x^2)}
$$

compute the derivative. First write the layers

$$
x\longrightarrow x^2\longrightarrow \sin(x^2)\longrightarrow e^{\sin(x^2)}
$$

and explain why differentiation moves through them in the reverse order.

## Solution

The composition has inner-to-outer layers

$$
x\longrightarrow x^2\longrightarrow \sin(x^2)\longrightarrow e^{\sin(x^2)}.
$$

The chain rule differentiates the outermost layer first, multiplying by the derivative of its input, and continues inward:

$$
\frac{d}{dx}e^{\sin(x^2)}
=e^{\sin(x^2)}\cdot\cos(x^2)\cdot2x.
$$

Each factor is the derivative of one layer: $(e^u)'=e^u$, $(\sin v)'=\cos v$, and $(x^2)'=2x$.

**Final answer:** $\boxed{f'(x)=2x\cos(x^2)e^{\sin(x^2)}}$.