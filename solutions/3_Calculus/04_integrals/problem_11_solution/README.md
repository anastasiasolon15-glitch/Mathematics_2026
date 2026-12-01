# Problem 11: Choose the Method First

## Problem Statement

### Problem 11. Choose the Method First

For each integral, first write which method you choose and how you recognize it, and then compute:

1. $\int\sin(3x)\,dx$,
2. $\int x\ln x\,dx$,
3. $\int\frac{x}{\sqrt{x^2+1}}\,dx$.

## Solution

1. **Substitution:** the inner function $3x$ has constant derivative $3$. Let $u=3x$, $du=3dx$:

   $$
   \int\sin(3x)\,dx
   =-\frac13\cos(3x)+C.
   $$

   Differentiating gives $\sin(3x)$.

2. **Integration by parts:** the product $x\ln x$ simplifies when differentiating $\ln x$. For $x>0$, set $u=\ln x$, $dv=x\,dx$; then $du=dx/x$, $v=x^2/2$:

   $$
   \int x\ln x\,dx
   =\frac{x^2}{2}\ln x-\frac12\int x\,dx
   =\frac{x^2}{2}\ln x-\frac{x^2}{4}+C.
   $$

   Differentiation gives $x\ln x+\frac{x}{2}-\frac{x}{2}=x\ln x$.

3. **Substitution:** the numerator is a constant multiple of the derivative of the expression under the square root. Set $u=x^2+1$, $du=2x\,dx$:

   $$
   \int\frac{x}{\sqrt{x^2+1}}\,dx
   =\frac12\int u^{-1/2}\,du
   =\sqrt{u}+C
   =\sqrt{x^2+1}+C.
   $$

   Its derivative is $x/\sqrt{x^2+1}$. This integrand is defined for every real $x$ because $x^2+1>0$.

**Final answers:** $\boxed{-\frac13\cos(3x)+C}$; $\boxed{\frac{x^2}{2}\ln x-\frac{x^2}{4}+C}$ for $x>0$; and $\boxed{\sqrt{x^2+1}+C}$.