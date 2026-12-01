# Problem 9: Ellipsoid and Its Cross-Sections

## Problem Statement

### Exercise 9. Ellipsoid and Its Cross-Sections

Consider

$$
\frac{x^2}{9}+\frac{y^2}{4}+\frac{z^2}{16}=1.
$$

Give the semiaxis lengths, describe the cross-section $z=0$, and explain how the cross-sections $z=c$ change for $|c|<4$.

## Solution

The ellipsoid is centered at the origin and has semiaxis lengths $3$ along $x$, $2$ along $y$, and $4$ along $z$.

At $z=0$ its equation becomes

$$
\frac{x^2}{9}+\frac{y^2}{4}=1,
$$

an ellipse with semiaxes $3$ and $2$.

At $z=c$, substitute $z=c$:

$$
\frac{x^2}{9}+\frac{y^2}{4}=1-\frac{c^2}{16}.
$$

For $|c|<4$, the right-hand side is positive. Equivalently,

$$
\frac{x^2}{9(1-c^2/16)}+\frac{y^2}{4(1-c^2/16)}=1.
$$

Thus each cross-section is an ellipse with semiaxes $3\sqrt{1-c^2/16}$ and $2\sqrt{1-c^2/16}$. At $c=0$ it is largest; as $|c|$ increases toward $4$, both semiaxes decrease toward zero. At $c=\pm4$ the section is a single point, and for $|c|>4$ it is empty.

**Final answer:** Semiaxes are $3,2,4$; the $z=0$ section has equation $\frac{x^2}{9}+\frac{y^2}{4}=1$, and the $z=c$ sections shrink by the common factor $\sqrt{1-c^2/16}$ for $|c|<4$.