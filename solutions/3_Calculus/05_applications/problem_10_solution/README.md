# Problem 10: A Cable Through Water and Land

## Problem Statement

### Problem 10. A Cable Through Water and Land

Point $A$ lies on one bank of a river of width $100$ m, and point $B$ lies on the other bank, $500$ m along the bank from the point directly opposite $A$.

The cost per meter of cable underwater is twice the cost per meter of cable on land.

Build a cost function depending on the point where the cable comes out of the water, determine the domain, and find the solution that minimizes the cost.

## Solution

Interpret the cable as running straight underwater from $A$ to the opposite bank, then along that bank to $B$. Let $x$ be the distance along the opposite bank from the point directly across from $A$ to the exit point, measured toward $B$. Let $c>0$ be the land cost per meter; the underwater cost per meter is $2c$.

The underwater segment has length $\sqrt{100^2+x^2}$ by the Pythagorean theorem, and the remaining land segment has length $500-x$. For an exit point between the point opposite $A$ and $B$, the domain is $0\le x\le500$. The total cost is

$$
C(x)=2c\sqrt{10000+x^2}+c(500-x).
$$

For interior points,

$$
C'(x)=c\left(\frac{2x}{\sqrt{10000+x^2}}-1\right).
$$

Set $C'(x)=0$:

$$
2x=\sqrt{10000+x^2}
\quad\Longrightarrow\quad
4x^2=10000+x^2
\quad\Longrightarrow\quad
x=\frac{100}{\sqrt3}\ \mathrm m.
$$

The positive root is in the domain. Also,

$$
C''(x)=\frac{20000c}{(10000+x^2)^{3/2}}>0,
$$

so this point minimizes the cost on the interval. The corresponding minimum cost is

$$
C\left(\frac{100}{\sqrt3}\right)
=c\left(500+100\sqrt3\right).
$$

**Final answer:** The optimal exit point is $\boxed{100/\sqrt3\ \mathrm m\approx57.7\ \mathrm m}$ along the opposite bank from the point directly across from $A$; the minimum cost is $\boxed{c(500+100\sqrt3)}$.