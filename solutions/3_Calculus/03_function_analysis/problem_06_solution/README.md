# Problem 6: A Logarithmic Function

## Problem Statement

### Problem 6. A Logarithmic Function

Analyze the domain, zero, and monotonicity of

$$
f(x)=\ln x-x+1.
$$

Explain why the analysis must begin with the domain.

## Solution

The logarithm requires $x>0$, so the domain is $(0,\infty)$. Establishing this first matters because all subsequent limits, derivatives, and monotonicity intervals must be restricted to where the function exists.

The zero satisfies $\ln x=x-1$. The standard inequality $\ln x\le x-1$ for $x>0$, with equality only at $x=1$, shows the unique zero is $x=1$.

Differentiate on the domain:

$$
f'(x)=\frac1x-1=\frac{1-x}{x}.
$$

Because $x>0$, $f'>0$ on $(0,1)$ and $f'<0$ on $(1,\infty)$. Thus $f$ increases to $f(1)=0$ and then decreases; this is a global maximum. Also $f(x)\to-\infty$ as $x\to0^+$ and as $x\to\infty$.

**Final answer:** Domain $\boxed{(0,\infty)}$, unique zero $\boxed{x=1}$, increasing on $(0,1)$, decreasing on $(1,\infty)$, with maximum $f(1)=0$.