# Problem 5: An Exponential Function with a Maximum

## Problem Statement

### Problem 5. An Exponential Function with a Maximum

Analyze the monotonicity and extrema of

$$
f(x)=xe^{-x}.
$$

Also examine the behavior as $x\to\infty$ and explain how the limit affects the shape of the graph on the right-hand side.

## Solution

The domain is all real numbers. By the product and chain rules,

$$
f'(x)=e^{-x}-xe^{-x}=e^{-x}(1-x).
$$

Since $e^{-x}>0$, the derivative is positive for $x<1$ and negative for $x>1$. Thus the function increases on $(-\infty,1)$ and decreases on $(1,\infty)$, with a global maximum at

$$
f(1)=e^{-1}=\frac1e.
$$

The zero is $x=0$. As $x\to\infty$, $xe^{-x}=x/e^x\to0^+$ (for example, l'Hôpital's rule applies to the $\infty/\infty$ form and gives $1/e^x\to0$). Consequently the right-hand branch decreases toward the horizontal asymptote $y=0$ from above. As $x\to-\infty$, $xe^{-x}\to-\infty$.

**Final answer:** Increasing on $\boxed{(-\infty,1)}$, decreasing on $\boxed{(1,\infty)}$, with global maximum $\boxed{(1,1/e)}$ and right-hand limit $0^+$.