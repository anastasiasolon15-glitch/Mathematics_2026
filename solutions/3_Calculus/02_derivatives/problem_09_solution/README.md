# Problem 9: A Logarithm and the Chain Rule

## Problem Statement

### Problem 9. A Logarithm and the Chain Rule

For

$$
f(x)=\ln(x^2+1)
$$

compute the derivative. Then determine the sign of $f'(x)$ for $x<0$, $x=0$, and $x>0$, and describe qualitatively how the function behaves around zero.

## Solution

The logarithm chain rule $(\ln u)'=u'/u$ applies with $u=x^2+1>0$ for every real $x$:

$$
f'(x)=\frac{2x}{x^2+1}.
$$

The denominator is always positive, so $f'(x)<0$ when $x<0$, $f'(0)=0$, and $f'(x)>0$ when $x>0$. Thus the function decreases toward $x=0$ from the left and increases to the right. Since $f(0)=\ln1=0$, it has a minimum at $(0,0)$; it is symmetric because it depends on $x^2$.

**Final answer:** $\boxed{f'(x)=\frac{2x}{x^2+1}}$; the sign is negative, zero, positive on the three requested cases, and $f$ has a minimum at $x=0$.