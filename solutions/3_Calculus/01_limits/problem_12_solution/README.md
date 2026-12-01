# Problem 12: Exponential Function Limit

## Problem Statement

### Exercise 12. Exponential Function Limit

Compute

$$
\lim_{x\to0}(1+3x)^{1/x}.
$$

Connect the result with the limit from Exercise 5 and show the appropriate transformation.

## Solution

For $x$ sufficiently close to $0$, $1+3x>0$, so logarithms are defined. Let $y=(1+3x)^{1/x}$. Then

$$
\ln y=\frac{\ln(1+3x)}x
=3\frac{\ln(1+3x)}{3x}.
$$

Using the fundamental limit $\lim_{u\to0}\ln(1+u)/u=1$ with $u=3x$, we get $\ln y\to3$. By continuity of the exponential function, $y\to e^3$.

Equivalently, with $u=3x$,

$$
(1+3x)^{1/x}
=\left((1+u)^{1/u}\right)^3,
$$

which is the classical limit from Exercise 5 raised to the third power.

**Final answer:** $\boxed{e^3}$.