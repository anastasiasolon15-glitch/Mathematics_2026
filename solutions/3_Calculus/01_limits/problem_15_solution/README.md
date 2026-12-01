# Problem 15: Observation Versus Proof

## Problem Statement

### Exercise 15. Observation Versus Proof

Choose one sequence and one function from this set. For the sequence, compute several values for increasingly large $n$. For the function, prepare a table of values with arguments approaching the limit point from the left and right. Sketch the behavior of both objects.

Compare the observation with the analytical result and explain why a finite number of calculations or a sketch does not constitute a proof that the limit exists.

## Solution

Choose the sequence from Exercise 1,

$$
a_n=\frac{4n^2-3n+1}{2n^2+5n-7},
$$

whose limit is $2$. Sample terms are:

| $n$ | $a_n$ |
|---:|---:|
| 2 | 1 |
| 5 | $86/68\approx1.2647$ |
| 20 | $1541/893\approx1.7256$ |
| 100 | $39701/20493\approx1.9373$ |
| 1000 | $3997001/2004993\approx1.9935$ |

These terms approach $2$.

For a function, choose the one from Exercise 7:

$$
g(x)=\frac{x^2-4x+3}{x-3},\qquad x\ne3.
$$

For $x\ne3$, factoring gives $g(x)=x-1$, so $\lim_{x\to3}g(x)=2$. Values from both sides are:

| $x$ | side of $3$ | $g(x)$ |
|---:|:---:|---:|
| 2.9 | left | 1.9 |
| 2.99 | left | 1.99 |
| 3.01 | right | 2.01 |
| 3.1 | right | 2.1 |

**Sketch descriptions:** Plot the sequence as isolated points $(n,a_n)$; the plotted values rise toward the horizontal level $y=2$. The function graph is the line $y=x-1$ with a removable hole at $(3,2)$, so the left- and right-hand traces approach that missing point.

The numerical observations agree with the analytical limits, but finitely many values cannot control all sufficiently large $n$ or all real $x$ sufficiently close to $3$. A proof must establish the required behavior for every value in an appropriate tail or punctured neighborhood.

**Final answers:** The selected sequence has limit $\boxed{2}$ and the selected function has limit $\boxed{2}$ as $x\to3$.