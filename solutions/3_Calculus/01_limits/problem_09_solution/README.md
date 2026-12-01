# Problem 9: One-Sided Limits and an Asymptote

## Problem Statement

### Exercise 9. One-Sided Limits and an Asymptote

Analyze the left-hand and right-hand limits of

$$
f(x)=\frac1{x-2}
$$

as $x\to2$. Does the two-sided limit exist? Interpret the result on a sketch of the graph and identify the vertical asymptote.

## Solution

As $x\to2^-$, the denominator $x-2$ is negative and approaches zero, so

$$
\lim_{x\to2^-}\frac1{x-2}=-\infty.
$$

As $x\to2^+$, the denominator is positive and approaches zero, so

$$
\lim_{x\to2^+}\frac1{x-2}=+\infty.
$$

The one-sided limits are unequal (and unbounded in opposite directions), so the two-sided limit does not exist as a finite real number. The graph is a reciprocal curve shifted right by $2$: the left branch falls to $-\infty$ near $x=2$, and the right branch rises to $+\infty$. The vertical asymptote is

$$
x=2.
$$

**Final answer:** The left-hand limit is $-\infty$, the right-hand limit is $+\infty$, the two-sided limit does not exist, and the vertical asymptote is $\boxed{x=2}$.