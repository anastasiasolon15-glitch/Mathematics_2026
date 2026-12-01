# Problem 13: A Logarithm and an Asymptote

## Problem Statement

### Problem 13. A Logarithm and an Asymptote

Perform a complete analysis of

$$
f(x)=\frac{\ln x}{x},\qquad x>0.
$$

Find the maximum and the behavior at the ends of the domain. Explain which information is necessary for a correct sketch.

## Solution

The domain is $(0,\infty)$. The zero is $x=1$. At the left endpoint,

$$
\lim_{x\to0^+}\frac{\ln x}{x}=-\infty
$$

because $\ln x\to-\infty$ and $1/x\to+\infty$. At infinity, apply l'Hôpital's rule to the $\infty/\infty$ form $\ln x/x$; both functions are differentiable for $x>0$ and the denominator derivative is nonzero:

$$
\lim_{x\to\infty}\frac{\ln x}{x}
=\lim_{x\to\infty}\frac{1/x}{1}=0^+.
$$

Thus $x=0$ is a vertical boundary asymptote and $y=0$ is a horizontal asymptote at $+\infty$.

Differentiate:

$$
f'(x)=\frac{1-\ln x}{x^2}.
$$

Since $x^2>0$, the derivative is positive for $x<e$, zero at $e$, and negative for $x>e$. The global maximum is $f(e)=1/e$. For additional shape information,

$$
f''(x)=\frac{2\ln x-3}{x^3},
$$

so there is an inflection point at $x=e^{3/2}$, with value $3/(2e^{3/2})$; the graph is concave down before it and concave up after it.

For a correct sketch, include the domain, zero, endpoint limits/asymptotes, increasing/decreasing intervals, maximum, and concavity change.

**Final answer:** Domain $(0,\infty)$; zero $1$; maximum $\boxed{(e,1/e)}$; limits $-\infty$ at $0^+$ and $0^+$ at $+\infty$.