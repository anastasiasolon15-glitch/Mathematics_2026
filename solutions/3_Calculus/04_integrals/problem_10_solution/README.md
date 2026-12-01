# Problem 10: Definite Integral and Checking the Result

## Problem Statement

### Problem 10. Definite Integral and Checking the Result

Before carrying out the exact calculation, estimate the possible range of values of the integral

$$
\int_0^2(x^2+1)\,dx,
$$

using

$$
1\le x^2+1\le5
$$

on $[0,2]$. Only then compute the integral exactly, compare the result with the earlier estimate, and explain what type of computational error such a check can detect.

## Solution

First use the integral comparison property: integrating $1\le x^2+1\le5$ across an interval of length $2$ gives

$$
2\le\int_0^2(x^2+1)\,dx\le10.
$$

Now compute using the antiderivative $x^3/3+x$:

$$
\int_0^2(x^2+1)\,dx
=\left[\frac{x^3}{3}+x\right]_0^2
=\frac83+2=\frac{14}{3}.
$$

Since $2\le14/3\le10$, the exact value is consistent with the estimate. The bound can detect gross errors such as a negative result or a result outside this interval, though it cannot detect every arithmetic or antiderivative error.

**Final answer:** $\boxed{\frac{14}{3}}$, which lies in the estimated range $[2,10]$.