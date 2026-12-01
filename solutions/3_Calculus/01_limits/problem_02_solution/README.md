# Problem 2: Different Growth Rates

## Problem Statement

### Exercise 2. Different Growth Rates

Compute

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4},\qquad \lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}.
$$

Compare the two cases and formulate a general observation about the degrees of the polynomials in the numerator and denominator.

## Solution

For the first limit, divide by $n^2$:

$$
\frac{3n+1}{n^2+4}
=\frac{\frac3n+\frac1{n^2}}{1+\frac4{n^2}}\longrightarrow\frac0{1}=0.
$$

For the second, divide by $n^2$:

$$
\frac{2n^3-n}{5n^2+1}
=\frac{2n-\frac1n}{5+\frac1{n^2}}.
$$

The numerator tends to $+\infty$ while the denominator tends to $5>0$, so the quotient tends to $+\infty$; more precisely, it is asymptotic to $\frac25n$.

For polynomial quotients as $n\to+\infty$, if the numerator degree is smaller than the denominator degree, the limit is $0$. If the degrees are equal, the limit is the ratio of leading coefficients. If the numerator degree is larger, the magnitude grows without bound, with sign determined by the leading terms.

**Final answers:** The limits are $\boxed{0}$ and $\boxed{+\infty}$, respectively.