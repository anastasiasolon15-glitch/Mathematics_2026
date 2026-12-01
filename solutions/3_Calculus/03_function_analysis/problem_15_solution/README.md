# Problem 15: Find the Error in the Monotonicity Analysis

## Problem Statement

### Problem 15. Find the Error in the Monotonicity Analysis

For the function

$$
f(x)=x^3-3x
$$

the derivative was correctly computed as

$$
f'(x)=3(x-1)(x+1).
$$

However, a student wrote the following conclusion:

> The derivative is positive between its zeros and negative outside them. Therefore, the function is decreasing on $(-\infty,-1)\cup(1,\infty)$, increasing on $(-1,1)$, has a local minimum at $x=-1$, and a local maximum at $x=1$.

1. Without differentiating again, explain why merely identifying the zeros of the derivative does not justify the stated sign chart, and find the error in the student's reasoning.
2. Construct the correct sign chart for $f'(x)$.
3. Give the correct intervals of monotonicity and the character of the extrema.
4. In each of the three intervals, choose one simple test point and show that the sign of the derivative confirms your classification.

## Solution

The zeros of $f'$ split the real line into intervals, but they do not by themselves determine the sign on those intervals; the sign of the factors must be checked. Here $f'(x)=3(x-1)(x+1)$ is positive outside its roots and negative between them. The student's sign pattern is reversed.

The sign chart is

| Interval | Test point | $f'(x)$ there | Sign |
|---|---:|---:|:---:|
| $(-\infty,-1)$ | $-2$ | $3(-3)(-1)=9$ | $+$ |
| $(-1,1)$ | $0$ | $3(-1)(1)=-3$ | $-$ |
| $(1,\infty)$ | $2$ | $3(1)(3)=9$ | $+$ |

Therefore $f$ increases on $(-\infty,-1)$, decreases on $(-1,1)$, and increases on $(1,\infty)$. At $x=-1$, the derivative changes from positive to negative, so there is a local maximum; $f(-1)=2$. At $x=1$, it changes from negative to positive, so there is a local minimum; $f(1)=-2$.

**Final answer:** Correct signs are $\boxed{+,-,+}$; $f$ increases, decreases, then increases, with local maximum $\boxed{(-1,2)}$ and local minimum $\boxed{(1,-2)}$.