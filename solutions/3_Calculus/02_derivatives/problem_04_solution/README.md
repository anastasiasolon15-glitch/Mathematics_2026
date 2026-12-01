# Problem 4: A Quotient and Domain Control

## Problem Statement

### Problem 4. A Quotient and Domain Control

For

$$
f(x)=\frac{x^2+1}{x-1}
$$

determine the domain, compute the derivative, simplify the result, and explain why the restriction $x\neq1$ remains important.

## Solution

The denominator cannot be zero, so the domain is $\mathbb R\setminus\{1\}$. Apply the quotient rule:

$$
f'(x)=\frac{(2x)(x-1)-(x^2+1)(1)}{(x-1)^2}
=\frac{x^2-2x-1}{(x-1)^2}.
$$

This is also expressible as

$$
f'(x)=1-\frac{2}{(x-1)^2},\qquad x\ne1.
$$

The restriction remains because the original function is undefined at $x=1$; algebraic simplification of the derivative formula does not fill that hole or define $f$ there. The derivative domain is likewise $\mathbb R\setminus\{1\}$.

**Final answer:** Domain $\boxed{\mathbb R\setminus\{1\}}$ and derivative $\boxed{\frac{x^2-2x-1}{(x-1)^2}}$ on that domain.