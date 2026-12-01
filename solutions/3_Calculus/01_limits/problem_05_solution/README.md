# Problem 5: The Classical Limit Leading to the Number $e$

## Problem Statement

### Exercise 5. The Classical Limit Leading to the Number $e$

Compute

$$
\lim_{n\to\infty}\left(1+\frac1n\right)^n.
$$

Calculate several values for increasing $n$ and compare the observed behavior with the value of the limit. Explain why a few values do not constitute a proof.

## Solution

Let $a_n=(1+1/n)^n$. Taking logarithms gives

$$
\ln a_n=n\ln\left(1+\frac1n\right)
=\frac{\ln(1+u)}{u},\qquad u=\frac1n.
$$

As $u\to0$, $\ln(1+u)/u\to1$ (for example, by the standard logarithm limit, or the squeeze $u/(1+u)\le\ln(1+u)\le u$ for $u>0$). Thus $\ln a_n\to1$. Continuity of the exponential function yields $a_n\to e$.

Some values are:

| $n$ | $(1+1/n)^n$ | comparison with $e\approx2.71828$ |
|---:|---:|---|
| 1 | 2 | below |
| 2 | 2.25 | below |
| 5 | 2.48832 | below |
| 10 | 2.59374 | below |
| 100 | 2.70481 | below |

These values illustrate approach toward $e$, but a finite table checks only finitely many terms. It cannot establish the behavior of all terms for arbitrarily large $n$; that requires a limit argument.

**Final answer:** $\boxed{\displaystyle\lim_{n\to\infty}(1+1/n)^n=e}$.