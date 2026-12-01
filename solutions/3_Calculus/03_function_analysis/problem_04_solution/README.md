# Problem 4: A Function with Two Vertical Asymptotes

## Problem Statement

### Problem 4. A Function with Two Vertical Asymptotes

Analyze

$$
f(x)=\frac1{x^2-1}.
$$

Determine the domain, asymptotes, sign, and monotonicity on the intervals of the domain. Explain why each interval must be analyzed separately.

## Solution

The denominator is zero at $x=\pm1$, so the domain is $\mathbb R\setminus\{-1,1\}$. These points are vertical asymptotes. Since $f(x)\to0$ as $x\to\pm\infty$, the horizontal asymptote is $y=0$.

The denominator $(x-1)(x+1)$ is positive for $x<-1$ and $x>1$, and negative for $-1<x<1$. Thus $f$ is positive on the outer intervals and negative on the middle interval.

Differentiate:

$$
f'(x)=-\frac{2x}{(x^2-1)^2}.
$$

The denominator is positive wherever defined, so $f'>0$ for $x<0$ and $f'<0$ for $x>0$. Therefore it increases on $(-\infty,-1)$ and $(-1,0)$, then decreases on $(0,1)$ and $(1,\infty)$. At $x=0$, $f(0)=-1$ is a local maximum. The intervals must be treated separately because the function is undefined at $-1$ and $1$, and its limits change across these vertical asymptotes.

**Final answer:** Domain $\boxed{\mathbb R\setminus\{-1,1\}}$; vertical asymptotes $x=\pm1$, horizontal asymptote $y=0$; positive outside $[-1,1]$, negative inside; monotonicity as listed above.