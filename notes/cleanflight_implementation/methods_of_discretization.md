So there are many ways to turn a CT system into a DT system. When we're talking about turning a CT system into a DT system, we're talking about changing not only the function that is represented, but also the operator.

# Backward Euler

The backward Euler method is probably the simplest way of turning a CT system into a DT system. It states as such:

$$
D y \approx \frac{y[n] - y[n - 1]}{T}
$$

where $T$ is the sample period.

That is to say, when we set it as equal:

$$
D y = \frac{y[n] - R (y[n])}{T}
$$

Or:

$$
D y = \frac{1 - R}{T} y[n]
$$

This approach is simple, but isn't commonly used because of some sort of property it has.

# Tustin method

The Tustin method states that instead of specifying that it is the derivative at that exact moment, we specify that it is the average of the derivative at n and n - 1.

$$
\frac{D y + R D y}{2} = \frac{1 - R}{T} y[n]
$$

which gives us:

$$
\frac{(1 + R) D y}{2} = \frac{1 - R}{T} y[n]
$$

So:

$$
D y = \frac{2}{T} \frac{1 - R}{1 + R} y[n]
$$

We will use the Tustin substitution to derive the first order low pass, second order bi-quadratic low pass, and the notch filter from CT to DT.

The only real problem i have with this is the division by $1 + R$. I mean, when we're talking about backward Euler, we're literally saying, given a continuous differential equation, just replace every $D y$ with $\frac{y[n] - y[n - 1]}{T}$, and honestly, that kinda makes perfect sense.

But when we say, replace it with $\frac{2}{T} \frac{1 - R}{1 + R} y[n]$, there's like some sort of feedback or something, like, it isn't a straight forward substitution.


