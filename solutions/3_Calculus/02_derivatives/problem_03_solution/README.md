# Problem 3: The Product Rule — Why Is It Needed?

## Problem Statement

### Problem 3. The Product Rule — Why Is It Needed?

For

$$
f(x)=(x^2+1)e^x
$$

compute the derivative. Then compare the correct result with the incorrect idea

$$
f'(x)\stackrel{?}{=}(2x)e^x
$$

and explain which term is missing.

## Solution

Apply the product rule $(uv)'=u'v+uv'$ with $u=x^2+1$ and $v=e^x$:

$$
f'(x)=2xe^x+(x^2+1)e^x=e^x(x^2+2x+1).
$$

The proposed expression $(2x)e^x$ differentiates only the first factor and treats $e^x$ as if it were constant. It omits the second product-rule term $(x^2+1)(e^x)'=(x^2+1)e^x$.

**Final answer:** $\boxed{f'(x)=e^x(x^2+2x+1)}$; the missing term is $\boxed{(x^2+1)e^x}$.