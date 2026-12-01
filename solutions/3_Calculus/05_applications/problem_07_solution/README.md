# Problem 7: Exponential Growth

## Problem Statement

### Problem 7. Exponential Growth

Assume the model

$$
N(t)=N_0e^{kt},\qquad k>0.
$$

1. Verify by differentiation that the model satisfies the relation $N'(t)=kN(t)$.
2. Find the population doubling time.
3. Explain why the doubling time does not depend on $N_0$.

## Solution

1. Differentiate using the chain rule:

   $$
   N'(t)=kN_0e^{kt}=kN(t).
   $$

2. Assuming $N_0>0$, doubling occurs when $N(t)=2N_0$. Solve:

   $$
   N_0e^{kt}=2N_0
   \quad\Longrightarrow\quad e^{kt}=2
   \quad\Longrightarrow\quad
   t_{\mathrm{double}}=\frac{\ln2}{k}.
   $$

3. The factor $N_0$ cancels when setting the population equal to twice its initial value, so the doubling time depends only on the proportional growth rate $k$.

**Final answer:** The model satisfies $N'=kN$, and the doubling time is $\boxed{\ln2/k}$.