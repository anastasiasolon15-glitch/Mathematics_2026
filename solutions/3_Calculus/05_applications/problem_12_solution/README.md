# Problem 12: Complete Model and Computer Verification

## Problem Statement

### Problem 12. Complete Model and Computer Verification

A museum wants to create a rectangular exhibition room next to an existing straight wall. The side along the wall does not need to be built. The remaining three sides are to be constructed to two different standards: the two sides perpendicular to the wall cost $300\ \mathrm{PLN/m}$ each, while the side parallel to the wall costs $500\ \mathrm{PLN/m}$. The budget is $30\,000\ \mathrm{PLN}$.

Build a model that maximizes the area of the room and prepare a complete analysis containing:

- definition of variables and units,
- mathematical model,
- domain resulting from the problem statement,
- computation of the derivative,
- determination and verification of the optimum,
- interpretation of the result,
- graph of the objective function,
- numerical verification of several values near the optimum found.

Finally, indicate which part of the solution required modeling the problem and which part was only the execution of the calculation. Produce the graph and computer calculations only after completing the mathematical solution, and treat them as verification.

## Solution

Let $x$ be the room depth perpendicular to the wall, in meters, and $y$ the side parallel to the wall that must be built, in meters. The room area is $A=xy$ square meters. The construction cost is $300x+300x+500y$, so the budget constraint is

$$
600x+500y\le30\,000.
$$

The area increases with either positive side length, so any maximum uses the full budget. Thus $y=60-\frac65x$. Requiring $x>0$ and $y>0$ gives the physical domain $0<x<50$. The one-variable objective is

$$
A(x)=x\left(60-\frac65x\right)=60x-\frac65x^2\quad\mathrm{m}^2.
$$

Differentiate:

$$
A'(x)=60-\frac{12}{5}x.
$$

The only critical point is $x=25$ m, giving $y=60-\frac65(25)=30$ m. Since

$$
A''(x)=-\frac{12}{5}<0,
$$

the objective is strictly concave down and this critical point is its unique maximum. The area is $A(25)=750\ \mathrm{m}^2$. The wall-side length is $30$ m and the depth is $25$ m. The two perpendicular sides cost $2(300)(25)=15\,000$ PLN and the third side costs $(500)(30)=15\,000$ PLN, exactly exhausting the budget.

The graph is a downward-opening parabola on $(0,50)$, with limiting zeros at $x=0$ and $x=50$ and vertex $(25,750)$. Numerical checks near the vertex agree:

![Graph of the area objective on 0 < x < 50, with open endpoint limits and maximum at (25,750)](graph.svg)

| Depth $x$ (m) | Length $y=60-\frac65x$ (m) | Area $A(x)$ ($\mathrm{m}^2$) |
|---:|---:|---:|
| 24 | 31.2 | 748.8 |
| 25 | 30 | 750 |
| 26 | 28.8 | 748.8 |

These values verify the peak locally; the derivative and second derivative provide the mathematical proof. Modeling consisted of choosing $x,y$, translating the unequal construction rates into $600x+500y\le30\,000$, and deriving the area. Differentiating and solving the resulting quadratic/linear equations were the calculation steps.

**Final answer:** The maximum-area room has depth $\boxed{25\ \mathrm m}$ and wall-parallel built side $\boxed{30\ \mathrm m}$, with area $\boxed{750\ \mathrm{m}^2}$.