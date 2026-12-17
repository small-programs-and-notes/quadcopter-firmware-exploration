- ![pid tuning guide video (acro-mode)](https://www.youtube.com/watch?v=YNzqTGEl2xQ)

So basically, cleanflight has already narrowed down the list of good PID values from $\mathbb{R}^3$ to just:

$$
\begin{cases}
k_p \in s_p [0, 100]\\
k_i \in s_i [0, 100]\\
k_d \in s_d [0, 100]\\
\end{cases}
$$

With $s_p$, $s_i$ and $s_d$ being the scaling factor defined as such (in the source code, in `pid.h`):

```c
// Scaling factors for Pids for better tunable range in configurator for betaflight pid controller. The scaling is based on legacy pid controller or previous float
#define PTERM_SCALE 0.032029f
#define ITERM_SCALE 0.244381f
#define DTERM_SCALE 0.000529f
```

# P tuning

![when p is really low, like around 10 or 20 with no k_i and k_d terms](https://i.postimg.cc/bw99Mhb8/image.png)

Essentially, the response was really bad (and this was in angle mode).

And in acro-mode, the response was really slow, and really hard to control.

The highest i went with the P gains were 50 (in cleanflight settings, which translates to around 1.5 in actual P gain. also set tpa = 1 always since setpoint is 2000).

![P term at 50. Basicaly, the pose hold isn't that stable, might be because of filter settings, maybe can solve with I gain, need to check with the default PID values that worked well](https://i.postimg.cc/CxZpwchK/image.png).

Of course, in angle mode, it actually works quite well, because, any drift will be caught, and will be corrected accordingly, so honestly, angle mode flys quite well.

So it seems like, if we want to completely eliminate the steady state error, we need the I gain.

So here's what we'll do

- see whether the default PID angle mode with decent k_p, k_i, k_d values produce any kind of steady state error
- see when P value is so high it starts oscillating
- see when I value is good that it doesn't drift
