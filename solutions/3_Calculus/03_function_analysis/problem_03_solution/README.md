# Problem 3: A Rational Function

## Problem Statement

### Problem 3. A Rational Function

Analyze the domain, zeros, asymptotes, and monotonicity of

$$
f(x)=\frac{x+1}{x-2}.
$$

Finally, sketch a graph consistent with all the information obtained.

## Solution

The denominator vanishes at $x=2$, so the domain is $\mathbb R\setminus\{2\}$. The numerator vanishes at $x=-1$, giving the zero $(-1,0)$; also $f(0)=-1/2$.

Rewrite by division:

$$
f(x)=1+\frac3{x-2}.
$$

Thus $x=2$ is a vertical asymptote, and $y=1$ is a horizontal asymptote. The one-sided limits at $2$ are $-\infty$ from the left and $+\infty$ from the right; as $x\to\pm\infty$, $f(x)\to1$.

The quotient rule gives

$$
f'(x)=\frac{(x-2)-(x+1)}{(x-2)^2}
=-\frac3{(x-2)^2}<0.
$$

So the function is decreasing on each domain interval $(-\infty,2)$ and $(2,\infty)$. For the sketch, draw the left branch crossing $(-1,0)$ and approaching $y=1$ from below at $-\infty$, then falling to $-\infty$ near $2^-$. Draw the right branch rising from $+\infty$ near $2^+$ and approaching $y=1$ from above.

**Final answer:** Domain $\boxed{\mathbb R\setminus\{2\}}$, zero $x=-1$, asymptotes $x=2$ and $y=1$, decreasing on both domain intervals.

![Labeled graph of the rational function with asymptotes and zero](graph.svg)