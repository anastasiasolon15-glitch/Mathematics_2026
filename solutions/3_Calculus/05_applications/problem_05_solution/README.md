# Problem 5: Distance from Velocity

## Problem Statement

### Problem 5. Distance from Velocity

The velocity of a car during the first five seconds is described by the function

$$
v(t)=4t+2\quad [\mathrm{m/s}].
$$

Compute the distance traveled and explain why the integral of velocity gives the change in position.

Then answer what would have to be changed in the reasoning if the velocity also took negative values.

## Solution

On $0\le t\le5$, $v(t)=4t+2>0$, so the car never reverses direction. Its distance traveled equals its displacement:

$$
\int_0^5v(t)\,dt
=\int_0^5(4t+2)\,dt
=\left[2t^2+2t\right]_0^5
=50+10=60\ \mathrm m.
$$

Velocity is the derivative of position, so by the Fundamental Theorem of Calculus its integral over time is the net change in position. If velocity can be negative, the signed integral still gives displacement, but distance must be computed as $\int |v(t)|\,dt$, splitting the interval at any times where $v$ changes sign.

**Final answer:** The distance during the first five seconds is $\boxed{60\ \mathrm m}$.