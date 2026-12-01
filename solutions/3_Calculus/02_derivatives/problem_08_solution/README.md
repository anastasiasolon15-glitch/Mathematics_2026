# Problem 8: Two Exponential Functions

## Problem Statement

### Problem 8. Two Exponential Functions

For

$$
f(x)=e^{2x-3}+5^x
$$

compute the derivative. Explain why the factor $2$ appears in the first term and why $\ln5$ appears in the second.

## Solution

For the first term, apply the chain rule to $e^{u}$ with $u=2x-3$:

$$
\frac{d}{dx}e^{2x-3}=e^{2x-3}\cdot2.
$$

For the second, use $\frac{d}{dx}a^x=a^x\ln a$ for $a>0$:

$$
\frac{d}{dx}5^x=5^x\ln5.
$$

Therefore

$$
f'(x)=2e^{2x-3}+(\ln5)5^x.
$$

The factor $2$ is the derivative of the exponent $2x-3$; $\ln5$ is the factor in the derivative rule for an exponential with base $5$ (equivalently, $5^x=e^{x\ln5}$).

**Final answer:** $\boxed{f'(x)=2e^{2x-3}+(\ln5)5^x}$.