# Problem 11: Derivative from the Definition

## Problem Statement

### Problem 11. Derivative from the Definition

Using only

$$
f'(x)=\lim_{h\to0}\frac{f(x+h)-f(x)}h,
$$

find the derivative of $f(x)=x^2$. Compare the result with the power rule and indicate where the limit is used in the calculation.

## Solution

Substitute $f(x)=x^2$ into the definition. For $h\ne0$,

$$
\frac{f(x+h)-f(x)}h
=\frac{(x+h)^2-x^2}{h}
=\frac{2xh+h^2}{h}
=2x+h.
$$

Now take the limit as $h\to0$:

$$
f'(x)=\lim_{h\to0}(2x+h)=2x.
$$

The limit is used after simplifying the difference quotient and canceling $h$ (valid for $h\ne0$ in the limit). This agrees with the power rule $(x^2)'=2x$.

**Final answer:** $\boxed{f'(x)=2x}$.