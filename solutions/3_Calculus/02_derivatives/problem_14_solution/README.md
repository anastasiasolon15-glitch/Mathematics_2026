# Problem 14: Continuity and Differentiability of a Piecewise Function

## Problem Statement

### Problem 14. Continuity and Differentiability of a Piecewise Function

Investigate the behavior at $x=0$ of

$$
f(x)=
\begin{cases}
x^2,&x\ge0, \\
ax,&x<0.
\end{cases}
$$

For which values of $a$ is the function continuous? For which values do the one-sided derivatives exist and agree? For which value of $a$ is the function differentiable? Explain why continuity alone is not sufficient.

## Solution

At zero, $f(0)=0$. The left-hand limit is $\lim_{x\to0^-}ax=0$ for every $a$, and the right-hand limit is $\lim_{x\to0^+}x^2=0$. Hence $f$ is continuous at zero for every real $a$.

The one-sided derivatives are

$$
f'_-(0)=\lim_{h\to0^-}\frac{f(h)-f(0)}h
=\lim_{h\to0^-}\frac{ah}{h}=a,
$$

$$
f'_+(0)=\lim_{h\to0^+}\frac{h^2-0}{h}
=\lim_{h\to0^+}h=0.
$$

Both one-sided derivatives exist for every $a$, and they agree exactly when $a=0$. Therefore differentiability at zero holds only for $a=0$. Continuity controls the function values, whereas differentiability additionally requires the left and right rates of change to agree.

**Final answer:** Continuity holds for $\boxed{\text{all }a\in\mathbb R}$; the one-sided derivatives agree, and $f$ is differentiable at zero, exactly when $\boxed{a=0}$.