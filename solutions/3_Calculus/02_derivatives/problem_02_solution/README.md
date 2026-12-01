# Problem 2: Powers, Roots, and the Domain

## Problem Statement

### Problem 2. Powers, Roots, and the Domain

For

$$
f(x)=2\sqrt{x}-\frac{3}{x^2}+x^{3/2}
$$

1. rewrite the function using powers,
2. determine the domain,
3. compute the derivative,
4. compare the domain of the function with the domain of its derivative.

## Solution

1. Write radicals and the denominator as powers:

   $$
   f(x)=2x^{1/2}-3x^{-2}+x^{3/2}.
   $$

2. The square root requires $x\ge0$, while $-3/x^2$ excludes $x=0$. Thus the function domain is $(0,\infty)$.

3. On this domain, apply the power rule to each term:

   $$
   f'(x)=x^{-1/2}+6x^{-3}+\frac32x^{1/2}
   =\frac1{\sqrt{x}}+\frac6{x^3}+\frac32\sqrt{x}.
   $$

4. Every derivative term is defined for $x>0$, so the derivative domain is also $(0,\infty)$. In this case the two domains agree; the original function already excludes $0$ because of the reciprocal term.

**Final answer:** The function and its derivative both have domain $\boxed{(0,\infty)}$, and $f'(x)=\boxed{x^{-1/2}+6x^{-3}+\frac32x^{1/2}}$.