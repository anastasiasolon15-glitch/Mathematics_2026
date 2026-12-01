# Problem 3: A Box Made from Cardboard

## Problem Statement

### Problem 3. A Box Made from Cardboard

From a $30\,\mathrm{cm}\times40\,\mathrm{cm}$ sheet, squares of side length $x$ are cut from the corners and the edges are folded up to form an open box.

Write the volume as a function of $x$, determine the physically meaningful domain, and find the value of $x$ for which the volume is greatest.

## Solution

Cutting out squares of side $x$ leaves base dimensions $30-2x$ and $40-2x$, and the folded height is $x$. Hence

$$
V(x)=x(30-2x)(40-2x)
=4x^3-140x^2+1200x\quad\mathrm{cm}^3.
$$

For all three dimensions to be positive, $x>0$, $30-2x>0$, and $40-2x>0$, so the physically meaningful domain is $0<x<15$.

Differentiate:

$$
V'(x)=12x^2-280x+1200=4(3x^2-70x+300).
$$

The critical points solve $3x^2-70x+300=0$:

$$
x=\frac{70\pm\sqrt{1300}}6
=\frac{35\pm5\sqrt{13}}3.
$$

The smaller root $x_*=(35-5\sqrt{13})/3\approx5.66$ is in $(0,15)$; the larger root is greater than $15$ and is outside the domain. Since $V'$ is positive near $0$ and negative after $x_*$ throughout the rest of the physical domain, $V$ increases then decreases. Also $V$ tends to zero at both domain endpoints, so $x_*$ gives the global maximum.

Substituting this value gives a maximum volume of approximately $3032.30\ \mathrm{cm}^3$.

**Final answer:** The volume is $\boxed{V(x)=x(30-2x)(40-2x)}$ on $(0,15)$, and it is greatest when $\boxed{x=(35-5\sqrt{13})/3\ \mathrm{cm}\approx5.66\ \mathrm{cm}}$ (maximum volume approximately $\boxed{3032.30\ \mathrm{cm}^3}$).