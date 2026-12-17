# To design a custom drone firmware

The main things to look out for:

- Proper fail-safe, disarm, disaster prevention
- Gyro filtering
- Good PID implementation
- Good mixing
- Good clamping

# Extras

- Good logging
- Good debugging
- Good configuring (configurations should stay in eeprom)
- Multi-tasking
- Precise polling for IMU

As for how cleanflight's control loop seems like:

- the RC stick and the RC rates will at the end, provide desired throttle, desired angular velocity in all 3 directions
- we take the gyro data to get the actual angular velocity, get the error, and then take that to supply to the PID calculation

The PID calculation will take (when ignoring tpa, and when multiplying with the scaling factor):

Given:

$$
\epsilon = \dot{\theta_p} - \dot{theta_p_a}
$$

$$
u_p = K_p (\epsilon(n)) + K_d (\frac{\epsilon(n) - \epsilon(n - 1)}{T}) + K_i \sum_{i = 0}^{n}T \times (\epsilon(n))
$$

With anti-windup on the integral term, which uses a clamp if it reaches the highest that $k_i$ can be.

This is also applied to the roll and yaw direction.

We will then get something like: $u_p, u_r, u_y$. Now, this also goes into an extra clamping function.

Now, we go into the mixer stage. For a quad X, if we have the mixing matrix $M$, we state that:

$$
\mathbf{m} = \begin{bmatrix}
m_1\\
m_2\\
m_3\\
m_4
\end{bmatrix} =
M\begin{bmatrix}
t\\
u_r\\
u_p\\
u_y
\end{bmatrix}
$$

But, here's the thing, i believe we expect the motor matrix to be somewhat normalize, and basically, we're saying that the amount of corrections we can make is from 0 to 1.

This is why, when it's not in that range, that is, we find $\text{max}(\mathbf{m}) - \text{min}(\mathbf{m}) > 1$, we'll scale it by dividing $m$ by that value.

Now, we essentially just scale that normalized value by what the value that should be fed into the ESC, in cleanflight, it's `motorOutputRange`, and you also add `motorOutputMin` into it.

We finally, take that and clamp it by the minimum motor command and the maximum motor command, and feed that to the ESC.

> [!NOTE]
> perhaps we should also implement dynamic k_i because, if our motor is giving our all, and the desiring angular velocity can't be reached, perhaps it would be best to try not let the error terms accumulate. Basically, we let k_i decrease linearly, similar to tpa implementation, and we speicfy the setpoint at which we start linearly decreasing
