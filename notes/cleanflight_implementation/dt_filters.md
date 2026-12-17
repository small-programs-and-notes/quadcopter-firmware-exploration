


# First order low pass filter

In CT, the first order low pass filter is govern the following equation:

$$
H(\omega j) = \frac{1}{1 + \frac{\omega}{\omega_c}j}
$$

Which basically, our transfer function, if we're talking about operators:

$$
H(D) = \frac{1}{1 + \frac{D}{\omega_c}}
$$

We first use Tustin's approximation:

$$
D y = \frac{2}{T} \frac{1 - R}{1 + R} y[n]
$$

So, we can replace, essentially:

$$
H(R) = \frac{\omega_c}{\omega_c + \frac{2}{T} \frac{1 - R}{1 + R}}
$$

$$
H(R) = \frac{\omega_c (1 + R) }{\omega_c (1 + R) + \frac{2}{T} (1 - R)}
$$

$$
H(R) = \frac{T \omega_c (1 + R) }{T \omega_c + T \omega_c R + 2 - 2R)}
$$

$$
H(R) = \frac{T \omega_c (1 + R) }{(T \omega_c + 2) + (T \omega_c - 2) R)}
$$

Now, we essentially have a difference equation:

$$
y[n] = \frac{T \omega_c (1 + R) }{(T \omega_c + 2) + (T \omega_c - 2) R)} x[n]
$$

$$
((T \omega_c + 2) + (T \omega_c - 2)R)y[n] = T \omega_c (1 + R) x[n]
$$

$$
(T \omega_c + 2) y[n] = T \omega_c (1 + R) x[n] - (T \omega_c - 2)y[n - 1]
$$

$$
y[n] = \frac{T \omega_c (x[n] + x[n - 1])}{T \omega_c + 2} - \frac{T \omega_c - 2}{T \omega_c + 2} y[n - 1]
$$

Now, if we look at cleanflight's implementation, we see a totally different low-pass filter, something a little simpler actually.


```c
void pt1FilterInit(pt1Filter_t *filter, uint8_t f_cut, float dT)
{
    filter->RC = 1.0f / ( 2.0f * M_PI_FLOAT * f_cut );
    filter->dT = dT;
    filter->k = filter->dT / (filter->RC + filter->dT);
}

float pt1FilterApply(pt1Filter_t *filter, float input)
{
    filter->state = filter->state + filter->k * (input - filter->state);
    return filter->state;
}
```

If we make all of the substitutions, we essentially get:

$$
y[n] = y[n - 1] + \frac{T}{\frac{1}{\omega_c} + T} (x[n] - y[n - 1])
$$

Essentially, it seems like cleanflight is doing a backward Euler substitution instead.

Backward Euler simply states:

$$
D y \approx \frac{(1 - R)}{T} y
$$

So, if we had the first low pass filter:

$$
H(D) = \frac{1}{1 + \frac{D}{\omega_c}}
$$

We just replace:

$$
H(R) = \frac{1}{1 + \frac{(1 - R)}{T\omega_c}}
$$

We'll get a difference equation:

$$
y[n] = \frac{1}{1 + \frac{(1 - R)}{T\omega_c}} x[n]
$$

$$
(1 + \frac{(1 - R)}{T\omega_c})y[n] = x[n]
$$

$$
((T\omega_c + 1) - R)y[n] = T\omega_c x[n]
$$

$$
(T\omega_c + 1) y[n] - y[n - 1] = T\omega_c x[n]
$$

$$
(T\omega_c + 1) y[n] = y[n - 1] + T\omega_c x[n]
$$

$$
y[n] = \frac{1}{(T\omega_c + 1)}y[n - 1] + \frac{T\omega_c}{T\omega_c + 1} x[n]
$$

$$
y[n] = y[n - 1] - \frac{T\omega_c}{(T\omega_c + 1)}y[n - 1] + \frac{T\omega_c}{T\omega_c + 1} x[n]
$$

$$
y[n] = y[n - 1] + \frac{T\omega_c}{T\omega_c + 1}(x[n] - y[n - 1])
$$

# Bi-quad

Cleanflight's Bi-quad filter implementation (inside of `filters.c`):

```c
void biquadFilterInitLPF(biquadFilter_t *filter, float filterFreq, uint32_t refreshRate)
{
    biquadFilterInit(filter, filterFreq, refreshRate, BIQUAD_Q, FILTER_LPF);
}

void biquadFilterInit(biquadFilter_t *filter, float filterFreq, uint32_t refreshRate, float Q, biquadFilterType_e filterType)
{
    // setup variables
    const float omega = 2.0f * M_PI_FLOAT * filterFreq * refreshRate * 0.000001f;
    const float sn = sin_approx(omega);
    const float cs = cos_approx(omega);
    const float alpha = sn / (2.0f * Q);

    float b0 = 0, b1 = 0, b2 = 0, a0 = 0, a1 = 0, a2 = 0;

    switch (filterType) {
    case FILTER_LPF:
        b0 = (1 - cs) * 0.5f;
        b1 = 1 - cs;
        b2 = (1 - cs) * 0.5f;
        a0 = 1 + alpha;
        a1 = -2 * cs;
        a2 = 1 - alpha;
        break;
    case FILTER_NOTCH:
        b0 =  1;
        b1 = -2 * cs;
        b2 =  1;
        a0 =  1 + alpha;
        a1 = -2 * cs;
        a2 =  1 - alpha;
        break;
    case FILTER_BPF:
        b0 = alpha;
        b1 = 0;
        b2 = -alpha;
        a0 = 1 + alpha;
        a1 = -2 * cs;
        a2 = 1 - alpha;
        break;
    }

    // precompute the coefficients
    filter->b0 = b0 / a0;
    filter->b1 = b1 / a0;
    filter->b2 = b2 / a0;
    filter->a1 = a1 / a0;
    filter->a2 = a2 / a0;

    // zero initial samples
    filter->x1 = filter->x2 = 0;
    filter->y1 = filter->y2 = 0;
}

/* Computes a biquadFilter_t filter in direct form 2 on a sample (higher precision but can't handle changes in coefficients */
float biquadFilterApply(biquadFilter_t *filter, float input)
{
    const float result = filter->b0 * input + filter->x1;
    filter->x1 = filter->b1 * input - filter->a1 * result + filter->x2;
    filter->x2 = filter->b2 * input - filter->a2 * result;
    return result;
}
```

So apparently, cleanflight doesn't use CT -> DT filters, rather, they can just implement a digital filter. But, you still need to have omega as a parameter. How are you going to analyze the frequency and the cutoff frequencies when you start straight in the DT world?

No, essentially, they're using something out of the [audio EQ cookbook](https://www.w3.org/TR/audio-eq-cookbook).

$$
H(\omega j) = \frac{\omega_n^2}{\omega_n^2 - \omega^2 + 2 \omega_n \zeta \omega j}
$$

For some reason, they started with the transfer function:

$$
H(s) = \frac{1}{s^2 + \frac{s}{Q} + 1}
$$

Now, instead of using Tustin, they use some even more complicated stuff called pre-warping. But apparently, if you just use pre-warping, and start from the same equation, you should get the same coefficients as the audio EQ cookbook's result.

# Notch filter

As for the notch filter:

To get the Q value, cleanflight implemented (inside of `filters.c`):

```c
float filterGetNotchQ(uint16_t centerFreq, uint16_t cutoff) {
    float octaves = log2f((float) centerFreq  / (float) cutoff) * 2;
    float x = powf(2, octaves);
    float y = sqrtf(x);
    return y / (x - 1);
}
```

This is quite convoluted, and we can really just simplify it into some stuff we derived in [ct_filters.md](./ct_filters.md).

Essentially, we had:

$$
w_1 w_2 = w_c^2
$$

and also:

$$
Q = \frac{w_c}{w_1 - w_2}
$$

So, if we only specified $w_c$ and $w_1$:

$$
Q = \frac{w_c}{w_1 - \frac{w_c^2}{w_1}}
$$

So:

$$
Q = \frac{w_c w_1}{w_1^2 - w_c^2}
$$

In fact, there's actually another version of the same function:

```c
// not exactly correct, but very very close and much much faster
#define filterGetNotchQApprox(centerFreq, cutoff)   ((float)(cutoff * centerFreq) / ((float)(centerFreq - cutoff) * (float)(centerFreq + cutoff)))
```

I'm pretty sure that this is exactly correct, not just an approximation.

So in the DT world, the transfer function for both the biquad filter and the notch filter is of the same form, and all you really have to do is change the coefficients, which is why the biquad function was defined the way it was earlier.

Inside of `pid.c`:

```c
biquadFilterInit(dtermFilterNotch[axis], dTermNotchHz, targetPidLooptime, notchQ, FILTER_NOTCH);
```

So, if we want a notch filter, we just use a different coefficient.
