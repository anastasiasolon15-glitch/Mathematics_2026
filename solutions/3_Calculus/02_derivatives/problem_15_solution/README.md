# Problem 15: The Difference Quotient as a Check of the Derivative

## Problem Statement

### Problem 15. The Difference Quotient as a Check of the Derivative

Choose one function from the problem set and a point $x_0$ at which the derivative exists. Compute $f'(x_0)$ exactly, and then calculate

$$
\frac{f(x_0+h)-f(x_0)}h
$$

for $h=1$, $0.1$, and $0.01$. Compare the values with $f'(x_0)$ and explain why the difference quotient approaching a single number is consistent with the definition of the derivative, while a few computations do not replace a limit argument.

## Solution

Choose $f(x)=x^2$ and $x_0=1$. By the power rule, $f'(x)=2x$, so $f'(1)=2$ exactly. The difference quotient is

$$
\frac{f(1+h)-f(1)}h
=\frac{(1+h)^2-1}{h}
=2+h,\qquad h\ne0.
$$

Thus its values are $3$ for $h=1$, $2.1$ for $h=0.1$, and $2.01$ for $h=0.01$. They approach $2$ as $h\to0$, agreeing with the derivative defined as the limit of the difference quotient.

These three samples illustrate but do not prove the limit: proof requires showing that the quotient approaches $2$ for every sufficiently small nonzero $h$. Here the exact expression $2+h$ supplies that argument.

**Final answer:** $f'(1)=\boxed2$; the requested quotients are $\boxed{3,\ 2.1,\ 2.01}$.