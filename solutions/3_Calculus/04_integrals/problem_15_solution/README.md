# Problem 15: Recovering a Function from Its Derivative and a Condition

## Problem Statement

### Problem 15. Recovering a Function from Its Derivative and a Condition

The function $F$ satisfies

$$
F'(x)=2xe^{x^2}
$$

and

$$
F(0)=3.
$$

1. Recognize the method needed to find the function $F$.
2. Determine the entire family of functions with the given derivative.
3. Use the condition $F(0)=3$ to determine the correct constant.
4. Verify the final result by differentiation and substitution of $x=0$.

## Solution

1. The factor $2x$ is the derivative of the inner expression $x^2$, so use substitution, which reverses the chain rule.
2. Let $u=x^2$, so $du=2x\,dx$. Then

   $$
   F(x)=\int2xe^{x^2}\,dx=e^{x^2}+C.
   $$

3. Apply the initial condition:

   $$
   3=F(0)=e^0+C=1+C,
   $$

   hence $C=2$.

4. Check the derivative and initial value:

   $$
   (e^{x^2}+2)'=2xe^{x^2}=F'(x),\qquad F(0)=1+2=3.
   $$

**Final answer:** $\boxed{F(x)=e^{x^2}+2}$.