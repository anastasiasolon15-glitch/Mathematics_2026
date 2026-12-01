# Problem 1: Antiderivative and Verification

## Problem Statement

### Problem 1. Antiderivative and Verification

For

$$
f(x)=3x^2-4x+5
$$

find one antiderivative $F(x)$. Write the entire family of antiderivatives, verify the result by differentiation, and explain the meaning of the constant $C$.

## Solution

Integrate term by term using the power rule $\int x^n\,dx=x^{n+1}/(n+1)+C$ for $n\ne-1$:

$$
F(x)=x^3-2x^2+5x
$$

is one antiderivative. The entire family is

$$
F(x)=x^3-2x^2+5x+C,\qquad C\in\mathbb R.
$$

Differentiate to verify:

$$
F'(x)=3x^2-4x+5=f(x).
$$

The constant is arbitrary because its derivative is zero; any two antiderivatives of the same function on an interval differ by a constant.

**Final answer:** $\boxed{F(x)=x^3-2x^2+5x+C,\ C\in\mathbb R}$.
