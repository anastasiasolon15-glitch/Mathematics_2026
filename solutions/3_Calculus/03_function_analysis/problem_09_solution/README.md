# Problem 9: An Oblique Asymptote

## Problem Statement

### Problem 9. An Oblique Asymptote

Analyze the asymptotes of

$$
f(x)=\frac{x^2+1}{x-1}.
$$

Perform polynomial division and explain why the remainder term vanishes for large $|x|$.

## Solution

Divide $x^2+1$ by $x-1$:

$$
x^2+1=(x-1)(x+1)+2,
\qquad
f(x)=x+1+\frac2{x-1}.
$$

The domain excludes $x=1$, and the term $2/(x-1)$ becomes unbounded there, so $x=1$ is a vertical asymptote. As $|x|\to\infty$,

$$
f(x)-(x+1)=\frac2{x-1}\longrightarrow0.
$$

Therefore the oblique asymptote is $y=x+1$. The remainder term vanishes because its denominator grows without bound while its numerator is fixed.

**Final answer:** Vertical asymptote $\boxed{x=1}$ and oblique asymptote $\boxed{y=x+1}$.