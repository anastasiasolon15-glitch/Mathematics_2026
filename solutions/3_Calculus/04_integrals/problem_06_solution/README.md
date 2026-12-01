# Problem 6: When Does a Logarithm Appear from an Integral?

## Problem Statement

### Problem 6. When Does a Logarithm Appear from an Integral?

Compute

$$
\int\frac{2x}{x^2+5}\,dx.
$$

Identify the denominator as a candidate for substitution, compare the numerator with its derivative, and explain the source of the logarithm in the result.

## Solution

Let $u=x^2+5$. Then $du=2x\,dx$, exactly the numerator times $dx$. Substitution gives

$$
\int\frac{2x}{x^2+5}\,dx
=\int\frac{du}{u}
=\ln|u|+C.
$$

Since $x^2+5>0$ for every real $x$, the absolute value can be removed:

$$
\ln|u|=\ln(x^2+5).
$$

The logarithm appears because $u^{-1}$ has antiderivative $\ln|u|$; equivalently, the integrand is the derivative of its denominator divided by that denominator.

Differentiation verifies:

$$
\frac{d}{dx}\ln(x^2+5)=\frac{2x}{x^2+5}.
$$

**Final answer:** $\boxed{\ln(x^2+5)+C}$ for all real $x$.