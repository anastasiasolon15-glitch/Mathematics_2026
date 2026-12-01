# Problem 8: Number of Requests Handled by a Server

## Problem Statement

### Problem 8. Number of Requests Handled by a Server

The rate at which requests arrive at a server during the first 5 minutes is described by the function

$$
r(t)=100+20t\quad [\mathrm{requests/min}],\qquad 0\le t\le5.
$$

1. Compute the total number of requests that arrived during this time.
2. Compute the average rate of incoming requests over this interval.
3. Compare the average rate with the values $r(0)$ and $r(5)$.

## Solution

The total accumulated number is the integral of the rate:

$$
\int_0^5(100+20t)\,dt
=\left[100t+10t^2\right]_0^5
=500+250=750\ \mathrm{requests}.
$$

The average rate over a five-minute interval is total requests divided by elapsed time:

$$
r_{\mathrm{avg}}=\frac{750\ \mathrm{requests}}{5\ \mathrm{min}}
=150\ \mathrm{requests/min}.
$$

The endpoint rates are $r(0)=100$ requests/min and $r(5)=200$ requests/min. The average $150$ lies between them; since the rate increases linearly, it equals the midpoint of the endpoint rates.

**Final answers:** $\boxed{750\ \mathrm{requests}}$ arrived, and the average rate is $\boxed{150\ \mathrm{requests/min}}$, between $100$ and $200$ requests/min.