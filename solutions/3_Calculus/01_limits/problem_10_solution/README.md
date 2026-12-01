# Problem 10: Continuity of a Piecewise Function

## Problem Statement

### Exercise 10. Continuity of a Piecewise Function

Find $a$ so that

$$
f(x)=
\begin{cases}
ax+1,&x<2, \\
x^2-1,&x\ge2
\end{cases}
$$

is continuous at $x=2$. Explicitly compare the left-hand limit, right-hand limit, and function value.

## Solution

For $x<2$, the left-hand limit is

$$
\lim_{x\to2^-}(ax+1)=2a+1.
$$

For $x\ge2$, the right-hand limit and the function value are

$$
\lim_{x\to2^+}(x^2-1)=3,\qquad f(2)=2^2-1=3.
$$

Continuity requires the left limit to equal the right limit and the function value:

$$
2a+1=3\quad\Longrightarrow\quad a=1.
$$

For this value, all three quantities are $3$.

**Final answer:** $\boxed{a=1}$; the left-hand limit, right-hand limit, and function value at $2$ are all $3$.