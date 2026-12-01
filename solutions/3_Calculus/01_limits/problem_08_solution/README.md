# Problem 8: A Square Root in a Function Limit

## Problem Statement

### Exercise 8. A Square Root in a Function Limit

Compute

$$
\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}
$$

by rationalizing the numerator. Compare the idea with Exercise 3 involving a sequence.

## Solution

Direct substitution gives $0/0$. Multiply by the conjugate of the numerator:

$$
\frac{\sqrt{x}-2}{x-4}
\cdot\frac{\sqrt{x}+2}{\sqrt{x}+2}
=\frac{x-4}{(x-4)(\sqrt{x}+2)}
=\frac1{\sqrt{x}+2},
\quad x\ne4.
$$

Thus

$$
\lim_{x\to4}\frac1{\sqrt{x}+2}=\frac14.
$$

As in Exercise 3, conjugation changes a difference of square roots into a difference of squares and removes the indeterminate form. Here it is applied to a function limit at a finite point rather than to a sequence at infinity.

**Final answer:** $\boxed{\frac14}$.