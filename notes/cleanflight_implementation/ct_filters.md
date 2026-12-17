# First order low pass filters

I think it's best to build a low pass filter from a model of a real physical system to build some intuition. The most common analogy people use is to consider an RC filter.

Essentially, if we have a circuit consisting of an input voltage, a capacitor with capacitance $C$ and a resistor with resistance $R$, we can use Kirchhoff's voltage law to state:

$$
V_\text{in} - V_R - V_C = 0
$$

For a capacitor, we have the following relation:

$$
Q = CV_C
$$

Where for some reason, the charge that the capacitor holds increases linearly to the voltage across the capacitor.

$$
I = C \frac{d V_C}{dt}
$$

From there:

$$
V_\text{in} - RC\frac{d V_C}{dt} - V_C = 0
$$

And:

$$
RC\frac{d V_C}{dt} + V_C = V_\text{in}
$$

Essentially, the intuition is that the capacitor acts as a reservoir that can damp high frequency components, but allow low frequency oscillations to pass, thus, fulfilling the role of a low pass filter.

We can generalize this type of system to arbitrary input signals as such (since we're designing a filter):

$$
\tau \dot{y} + y = x
$$

If we're looking at this system qualitatively, we can try to see why this system might exhibit a low pass behavior, although, when doing qualitative analysis of a differential equation, you tend to run into a chicken or egg problem:

- x is slowly varying, perhaps it's also the case that the output might be slowly varying (we don't know for sure without analysis), thus $\dot{y} \approx 0$, meaning that the output system simply responds similar to the input
- if x changes rapidly, perhaps we can also assume that y responds a bit more rapidly too, however, we see that now, our value of $x$ gets distributed to both $\dot{y}$ (which will be high), causing $y$ to be lower.

If we were to rearrange the equation, perhaps the interpretation would get somewhat clearer.

$$
\dot{y} = \frac{x - y}{\tau}
$$

We're essentially saying, if x get really far from y, move in the direction such that the error is minimized.

Well, either way, we can only really kinda understand it fully if we quantitatively analyze why this system exhibits a low pass behavior.

We exert a complex exponential of the form $x = e^{\omega t j}$ into the system. We can then say that since this is an eigenfunction of the derivative operator, we simply get:

$$
\tau \omega j y + y = e^{\omega t j}
$$

$$
y = \frac{1}{1 + \tau \omega j}e^{\omega t j}
$$

So essentially, the output really depends on how the "transfer function":

$$
H(\omega j) = \frac{1}{1 + \tau\omega j}
$$

Scales our input, and phase shifts our input.

Let's first talk about the magnitude.

$$
|H(\omega j)| = \left|\frac{1}{1 + \tau\omega j}\right|
$$

I'll derive a useful property of complex number, that is:

$$
|z_1 z_2| = |z_1| |z_2|
$$

It is known that any complex number can be written as such:

$$
z = |z| e^{\phi}
$$

With $|e^{\phi}| = 1$

So essentially:

$$
z_1 z_2 = |z_1| e^{\phi_1} |z_2| e^{\phi_2}
$$

Therefore:

$$
z_1 z_2 = |z_1||z_2| e^{\phi_1 + \phi_2}
$$

In that form, it is clear that:

$$
|z_1 z_2| = |z_1||z_2|
$$

Through a similar line of reasoning, it can also be seen that:

$$
\left|\frac{z_1}{z_2}\right| = \frac{|z_1|}{|z_2|}
$$

So essentially, for our first order low pass filter, the magnitude can be expressed as such:

$$
|H(\omega j)| = \frac{1}{|1 + \tau \omega j|}
$$

Meaning:

$$
|H(\omega j)| = \frac{1}{\sqrt(1 + (\tau \omega)^2)}
$$

Using a bode plot on a log-log scale, that is, setting $y = \ln(|H(\omega j)|)$ and setting $x = \ln(\omega)$ gives us:

$$
y = \ln |H(\omega j)| = - \frac{1}{2} \ln (1 + \tau^2 e^{2x})
$$

It can be said that this function asymptomatically approaches $-\frac{1}{2} \ln (\tau^2 e^{2x}) = \ln \tau - x$, which can be proven if we were to take:

$$
\begin{aligned}
\lim_{x \rightarrow +\infty} {y - (-\frac{1}{2} \ln (\tau^2 e^{2x}))} & = \lim_{x \rightarrow +\infty}(-\frac{1}{2} \ln (\frac{1 + \tau^2 e^{2x}}{\tau^2 e^{2x}}))\\
& = \lim_{x \rightarrow +\infty}(-\frac{1}{2} \ln (\frac{1}{\tau^2 e^{2x}} + 1))\\
& = 0
\end{aligned}
$$

Notice that this line crosses the x-axis at $y = 0$, thus, at:

$$
-\ln \tau - x = 0
$$

Meaning:

$$
x = -\ln\tau
$$

![low pass filter bode plot](https://i.postimg.cc/JzXpzwwH/image.png)

And perhaps we would use that determine the value of tau to specify the cutoff frequency.

Essentially, if we say that $x_c = \ln(\omega_c)$, then:

$$
\omega_c = \frac{1}{\tau}
$$

Now, how we would interpret the bode-plot is that, on the y-axis, we're measuring the multiplier $e^{-y}$ in which will be multiplied to our original signal. If we're using base 10, that is, if we were to set $y = \log_{10} H(\omega j)$ instead, then we would say that input signal will have a magnitude that is $10^{-y}$ bigger. At low frequencies, y is around 0, so, we multiply by $10^0 = 1$. At higher and higher frequencies, we would say that the signal would fall off, and $y$ would then measure, for instance, at $y = -1$, a division by $10$, at $y = -2$, a division by $100$, etc.

In the domain of quad's gyro data, the data tends to only go to perhaps around $1000 Hz$. Now, actually, we don't actually use $y = \log_{10}$, rather, we use the decibels scale, which uses the transformation $y = 20 \log_{10}(|H(\omega j)|)$, which is still logarithmic, but can't be interpreted as before. And for the x-axis, we use: $x = \log_{10}(\omega)$.

In that sense, we would find that our bode-plot will have an asymptote:

$$
-20 \log_{10} \tau - 20 x
$$

That is to say, it falls off at $-20dB/\text{decade}$

Now, it should be mentally interpreted that:

| $x$ | $\log_{10}(x)$ | $20\log_{10}(x)$ (dB) |
| --------------- | --------------- | --------------- |
| 1 | 0 | 0 |
| 10 | 1 | 20 |
| 100 | 2 | -40|
| -0.1 | -1 | -20 |

Etc... So, we say that our low-pass filter decreases signals linearly at $-20dB\text{decade}$

Now, here's the interesting part. Let's consider our drone gyro data. Let's say that we want to filter out the signals beyond 50Hz. After one decade, that is, at $500Hz$, we would multiplied our previous signal by $-20dB$, that is, multiplied our signal by $0.1$, which is a 10x decrease. But considering that $500Hz$ is pretty far from $50Hz$, and that the scaling decreases logarithmically if we say that the frequencies are linear, low pass filtering isn't that efficient at eliminating noise, just attenuation. Using low-pass filters in combination with notch filters is therefore kinda necessary.

Another way to see what the first order low pass filter is doing is to plot the denominator of the "transfer function" on a plane.

Currently, what we have is:

$$
H(\omega j) = \frac{1}{1 + \frac{\omega}{\omega_c}j}
$$

So, essentially, we have:

$$
|H(\omega j)| = \frac{1}{|1 + \frac{\omega}{\omega_c}j}
$$

So, consider the distance between the origin to the point $1 + \frac{\omega}{\omega_c}j$. As $\omega_c$ increases, the magnitude will go towards 1, thus, the scaling will be $1/1 = 1$. Now as $\omega_c$ decreases, the magnitude will increase, thus, $|H(\omega j)|$ will decreases, making the signal smaller.

# Bi-quad filter

So let's start with a physical mass-spring-dashpot system.

$$
m \ddot{y} + b \dot{y} + k y = x
$$

Since we're inputting a complex exponential:

$$
y = \frac{1}{m r^2 + b r + k 1} e^{rt}
$$

If we normalize by $m$:

$$
y = \frac{\frac{1}{m}}{r^2 + \frac{b}{m} r + \frac{k}{m}} e^{rt}
$$

We choose a damping ratio of $\zeta = \frac{1}{\sqrt{2}}$ for a Butterworth filter. Let's set $m = 1$ and let's first construct the idea of the damping ratio first.

$$
y = \frac{1}{r^2 + b r^2 + k} e^{rt}
$$

Normally, the idea of the damping ratio is motivated by unit impulse, that is, since the poles corresponds to the arguments in the exponential components in the closed form behavior, we can say that if there are imaginary components, then there's some oscillatory behavior, etc. In this case, this kinda won't really be helpful I think. Well, there's no issue with transforming this into another form.

Essentially, we have the discriminant:

$$
\Delta = b^2 - 4 mk
$$

We know that:

$$
\begin{cases}
\Delta < 0 \text{underdamped due to existance of imaginary components}\\
\Delta = 0 \text{critically damped}\\
\Delta > 0 \text{overdamped damped}\\
\end{cases}
$$

As such, we can say:

$$
b^2 - 4mk < 0
$$

$$
b^2 < 4mk
$$

$$
\frac{b^2}{4mk} < 1
$$

$$
\frac{b}{2\sqrt{mk}} < 1
$$

Is underdamped, and the same logic goes for critically damped, and overdamped.

So, it is natural that we define:

$$
\zeta = \frac{b}{2\sqrt{mk}}
$$

As for the natural frequency, we take the derivative of the transfer function and set its derivative to zero to find the local maximum (let's just assume we know that it's a local maximum).

We have:

$$
H(\omega j) = \frac{1}{m(\omega j)^2 + b\omega j + k}
$$

So:

$$
|H(\omega j)| = \frac{1}{|(k - m\omega^2) + b \omega j|}
$$

$$
|H(\omega j)| = \frac{1}{\sqrt{(k - m\omega^2)^2 + (b \omega)^2}}
$$

Perhaps, without even taking its derivative, it is already clear that $|H(\omega j)|$ will be biggest if we minimize $(k - m\omega^2)^2 + (b \omega)^2$. And perhaps it could be conjectured that we'll achieve it at:

$$
k - m \omega_n^2 = 0
$$

or:

$$
\omega_n = \sqrt{\frac{k}{m}}
$$

Let's see, so, we have:

$$
f(\omega) = (k - m\omega^2)^2 + (b \omega)^2
$$

Taking its derivative with respect to omega:

$$
f'(\omega) = - 4 m \omega (k - m \omega^2) + 2 b^2 \omega
$$

Setting $f'(\omega) = 0$ gives us:

$$
-4 m \omega (k - m \omega^2) + 2 b^2 \omega = 0
$$

so:

$$
\omega (-4mk + 4m^2 \omega^2 + 2 b^2) = 0
$$

so:

$$
\omega = \pm \sqrt{\frac{4mk - 2b^2}{4 m^2}}
$$

$$
\omega = \pm \sqrt{\frac{k}{m} - \frac{b^2}{2m^2}}
$$

So our conjecture is wrong. We say that $\omega_n = \sqrt{\frac{k}{m}}$ is the natural frequency for an undamped system, that is, in teh special case when $b = 0$.

So we make the following substitution:

$$
\omega_n = \sqrt{\frac{k}{m}}
$$

and

$$
\zeta = \frac{b}{2\sqrt{mk}}
$$

And we substitute it into:

$$
H(\omega j) = \frac{1}{m(\omega j)^2 + b\omega j + k}
$$

Setting $m = 1$:

$$
H(\omega j) = \frac{1}{\omega_n^2 - \omega^2 + 2\omega_n\zeta\omega j }
$$

So $\omega_n$ is going to be our parameter as to where we're going to place the cutoff frequency. We're now going to try to justify the reason why we want to use the damping ratio of $\zeta = \frac{1}{\sqrt{2}}$.

Essentially, we want $|H(\omega j)| \leq 1$ for a low-pass filter. When placing that restriction, we're essentially saying that the denominator needs to have a magnitude greater than 1.

We've already derived that we will get the minimum $\omega$ at:

$$
\omega = \pm \sqrt{\frac{k}{m} - \frac{b^2}{2m^2}}
$$

Or, if we only consider positive $\omega$:

$$
\omega = \sqrt{\omega_n^2 - 2(\omega_n \zeta)^2}
$$

$$
\omega_r = \omega_n \sqrt{1 - 2\zeta^2}
$$

We'll call this the resonant frequency.

We want:

$$
(\omega_n^2 - \omega_r^2)^2 + (2\omega_n\zeta\omega_r)^2 \geq 1
$$

Need to normalize this for it to become a low-pass filter...

So in fact, rather than using what we had for $H(\omega j)$ which was inspired by the mass-spring-dashpot system, we will now scale the filter such that its DC gain, that is, $H(0) = 1$

When setting constraint for something generic like:

$$
H(\omega j) = \frac{A}{\omega_n^2 - \omega^2 + 2 \omega_n \zeta \omega j}
$$

We simply get:

$$
H(0) = \frac{A}{\omega_n^2} = 1
$$

which then implies that:

$$
A = (\omega_n)^2
$$

So, in fact, the full form of our bi-quadratic low-pass is:

$$
H(\omega j) = \frac{\omega_n^2}{\omega_n^2 - \omega^2 + 2 \omega_n \zeta \omega j}
$$

So now, the constraint is that:

$$
| H(\omega j)| \leq 1
$$

Meaning that:

$$
|\omega_n^2 - \omega^2 + 2 \omega_n \zeta \omega j| \geq \omega_n^2
$$

Expanding that out:

$$
(\omega_n^2 - \omega^2)^2 + (2 \omega_n \zeta \omega)^2 \geq \omega_n^4
$$

We substitute $\omega$ for $\omega_r$ because that's when the peak of the gain will happen.

$$
(\omega_n^2 - \omega_n^2(1 - 2 \zeta^2))^2 + (2 \omega_n \zeta \omega_n)^2 (1 - 2 \zeta^2) \geq \omega_n^4
$$

$$
(2 \zeta^2))^2 + (2 \zeta)^2 - ((4 \zeta)^2) (2 \zeta^2) \geq 1
$$

$$
4 \zeta^4 + 4 \zeta^2 - 8 \zeta^4 \geq 1
$$

$$
4 \zeta^2 - 4 \zeta^4 \geq 1
$$

$$
4 \zeta^2 - 4 \zeta^4 \geq 1
$$

Now, instead of solving this through the quadratic equation, we can guess that $\zeta = \frac{1}{\sqrt{2}}$

$$
4 \left(\frac{1}{\sqrt{2}}\right)^2 - 4 (\frac{1}{\sqrt{2}})^4 = 2 - \frac{4}{4} = 1
$$

So in fact, that value of zeta satisfies the boundary of the inequality, therefore, if we want to choose the maximum value of $\zeta$ in order for the gain at the resonance frequency to be amplified, we choose $\zeta = \frac{1}{\sqrt{2}}$.

Ok, so essentially, now i believe that value of $\omega_n$ will be our cutoff frequency.

Let's first analyze the asymptotic behavior of the gain of this filter.

We currently have:

$$
|H(\omega j)| = \frac{\omega_n^2}{\sqrt{(\omega_n^2 - \omega^2)^2 + (2 \omega_n \zeta \omega)^2}}
$$

When plotting this on the log-log scale:

$$
y = 20 \log_{10} (|H(\omega j)) = 20 \log_{10} \left(\frac{\omega_n^2}{\sqrt{(\omega_n^2 - \omega^2)^2 + (2 \omega_n \zeta \omega)^2}}\right)
$$

$$
y = 20 \log_{10}(\omega_n^2) - 10 \log_{10} {\left((\omega_n^2 - 10^{2x})^2 + (2 \omega_n \zeta 10^x)^2\right)}
$$

$$
y = 20 \log_{10}(\omega_n^2) - 10 \log_{10} {\left((\omega_n^2 - 10^{2x})^2 + 2 \omega_n^2 10^{2x})\right)}
$$

$$
y = 20 \log_{10}(\omega_n^2) - 10 \log_{10} {\left(\omega_n^4 - 2 \omega_n^2 10^{2x} +  10^{4x} + 2 \omega_n^2 10^{2x})\right)}
$$

So it seems like it has an asymptote with line:

$$
y = 20 \log_{10}(\omega_n^2) - 40 x
$$

![second order low pass filter bode plot](https://i.postimg.cc/J7NXbnh5/image.png)

Check that when $y = 0$:

$$
40 x = 40 \log_{10}(\omega_n)
$$

So:

$$
x = \log_{10}(\omega_n)
$$

So it seems almost like a coincidence that $\omega_n$ is again where the line of asymptote meets with the x-axis.

# Notch filters

Ok, so now, we move on to the second order notch filter. I believe the notch filter has a similar form 

Ok wait, if we look at things in the s-plane, essentially, our $omega$ is on the imaginary axis. Our transfer function will be multiplied by the distance between $omega$ and the $omega_0$ (the center of the notch), but still somehow have the total magnitude be canceled out by the denominator, or the poles. How might we design such a thing...

So it seems like it's quite hard to get a physical representation of a notch filter, or even have a system that naturally behaves like a notch filter.

So the standard transfer function for the notch filter is:

$$
H(s) = \frac{s^2 + \omega_0^2}{s^2 + \frac{\omega_0}{Q} s + \omega_0^2}
$$

Notice that the denominator isn't quite the same as our bi-quadratic low pass filter, where we had $\frac{1}{Q} = 2 \zeta$ instead. Why would we do such a thing? How do you intuitively and quantitatively reason about the $Q$ value? How would you relate the $Q$ value to the starting frequency seen in cleanflight?

But it just makes more sense to get the Q value as a function of the width. So how would you define that transformation?

Cleanflight uses:

```c
float filterGetNotchQ(uint16_t centerFreq, uint16_t cutoff) {
    float octaves = log2f((float) centerFreq  / (float) cutoff) * 2;
    float x = powf(2, octaves);
    float y = sqrtf(x);
    return y / (x - 1);
}
```

So when cleanflight specifies the starting frequency, it's saying that it wants the lower half of the frequency such that the signal gets attenuated by $\frac{1}{\sqrt{2}}$, which is also again, around $-3dB$.

Why does -3dB appear so often when specifying cutoff frequencies?

It seems like somehow, if we're talking about an nth order low pass Butterworth filter, evaluating $\omega$ at the $\omega_c$ will usually give you $|H(\omega j)| = \frac{1}{\sqrt{2}}$

And when transforming it to decibels:

$$
y = 20 \log_{10}{\frac{1}{\sqrt{2}}} = - 3. 01 dB
$$

For the notch filter, we define that we specify the $\omega_L$ and $\omega_H$ to be when the gain $|H(\omega j)| = \frac{1}{\sqrt{2}}$, or when $|H(\omega j)|^2 = \frac{1}{2}$.

So if the low pass filter is inspired by RC filters, what are notch filters inspired by?

Qualitatively, we essentially want a filter that:

- has $|H(\omega j)| \approx 1$ when $\omega$ goes far from $\omega_0$
- has $|H(\omega j)| = 0$ when $\omega$ is at $\omega_0$

So to satisfy the second condition, we perhaps can use:

$$
H(s) = \frac{s^2 + \omega_c^2}{\cdots}
$$

As for the denominator, we could perhaps use:

$$
H(s) = \frac{s^2 + \omega_c^2}{s^2 + \omega_c^2}
$$

But that would just make the transfer function eternally 1. As such, we perhaps need to add a parameter to that to make it vary a bit more.

$$
H(s) = \frac{s^2 + \omega_c^2}{s^2 + \frac{\omega_c s}{Q} + \omega_c^2}
$$

Ok, let's just say that we have the following. Essentially, when $s = \omega_c j$, $|H(s)| = 0$, meanwhile, when $\omega j$ is a lot bigger, $\frac{\omega_c s}{Q}$ perhaps become negligible, thus, $|H(s)| \rightarrow 1$. Or we could say, because because the middle term is the only imaginary component, and the real component scales quadratically with increasing $\omega$, while the real component scales linearly with increasing $\omega$, that means that perhaps as $\omega$ gets very big, the real component gets negligible compared to the $s^2 + \omega_c^2$ term.

Either way, we can do a bode plot and it will all make sense... I'm not going to try to solve for asymptotes or anything, because there probably isn't one.

We only use $s = \omega j$:

$$
H(\omega j) = \frac{\omega_c^2 - \omega^2}{\omega_c^2 - \omega^2 + \frac{\omega_c \omega}{Q} j}
$$

So, the magnitude:

$$
|H(\omega j)| = \frac{|\omega_c^2 - \omega^2|}{\sqrt{(\omega_c^2 - \omega^2)^2 + \left(\frac{\omega_c \omega}{Q}\right)^2}}
$$

We can just perform the standard log-log transformation, and just plot it (I'm not going to simplify this any further).

To get the value of $Q$ as a function of $\omega_l$ or $\omega_h$, we can set:

$$
\frac{(\omega_c^2 - \omega^2)^2}{(\omega_c^2 - \omega^2)^2 + \left(\frac{\omega_c \omega}{Q}\right)^2} = \frac{1}{2}
$$

and solve for $\omega$

we essentially get:

$$
2 (\omega_c^2 - \omega^2)^2 = (\omega_c^2 - \omega^2)^2 + \left(\frac{\omega_c \omega}{Q}\right)
$$

$$
(\omega_c^2 - \omega^2)^2 = \left(\frac{\omega_c \omega}{Q}\right)^2
$$ 

$$
(\omega_c^2 - \omega^2)^2 - \left(\frac{\omega_c \omega}{Q}\right)^2 = 0
$$ 

Instead of using difference of squares, we shall do this in a different manner. Set $u = \omega^2$

$$
(\omega_c^2 - u)^2 - \left(\frac{\omega_c}{Q}\right)^2 u = 0
$$

$$
\omega_c^4 - 2 \omega_c^2 u + u^2 - \left(\frac{\omega_c}{Q}\right)^2 u  = 0
$$

$$
u^2 - \left(2 \omega_c^2 + \left(\frac{\omega_c}{Q}\right)^2\right) u + \omega_c^4 = 0
$$

So, using the sum of roots and product of roots:

$$
u_1 \cdot u_2 = \omega_c^4
$$

We can state that:

$$
w_1 w_2 = \omega_c^2
$$

Since we only really care about positive frequencies.

And:

$$
u_1 + u_2 = 2 \omega_c^2 + \left(\frac{\omega_c}{Q}\right)^2
$$

That is to say:

$$
w_1^2 + w_2^2 = 2 \omega_c^2 + \left(\frac{\omega_c}{Q}\right)^2
$$

but using the previous relation:

$$
w_1^2 - 2 w_1 w_2 + w_2^2 = \left(\frac{\omega_c}{Q}\right)^2
$$

Meaning:

$$
(w_1 - w_2)^2 = \left(\frac{\omega_c}{Q}\right)^2
$$

Thus:

$$
w_1 - w_2 = \frac{\omega_c}{Q}
$$

Meaning:

$$
Q = \frac{\omega_c}{w_1 - w_2}
$$

Meaning that given a lower frequency $w_1$ and the center frequency $w_c$, wen can already calculate the $Q$ factor.
