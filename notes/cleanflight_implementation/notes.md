# Plan

The plan is to learn how to tune the PID controller of a generic F450 quadcopter, or any drone in general. To do this, I will use `betaflight` as opposed to rolling out my own firmware because:

- I don't want to dive that deep into drone firmware
- I want to isolate the control problem, while assuming that the sensor fusion problem is solved (betaflight solves it for us)
- betaflight already knows how to parse all the receiver's serial protocol and stuff, and all I need to understand now is the simplified control loop that betaflight uses, the different parameters that they expose, and see how we can tune it, and see whether more advanced features makes the drone more, or less stable

Most of the parts are mass produced hobby electronics, which should simply the following:

- the ESC solves the BLDC control problem, while exposing a PWM interface (while being extremely cheap)
- the F450 frame probably has some mechanical properties that shifts its resonance frequency out of the motor's natural frequency range or something
- the flight controller already has an IMU and stuff packed into it, and probably has integrated a bunch of analog electronics solutions to noise and stuff (and betaflight knows its pinout too)
- the silicon sock should also reduce mechanical vibrations to the IMU already

# Motivation

Ok let's talk about whether its inevitable that I must learn how to tune PID manually well using intuition. So, when it comes to neural networks, the previous solutions were to manually tune the weights ourselves according to human intuition in order to produce results. Then it was later found that with enough computational power, an algorithm such as gradient descent was able to iterate and converge on weights automatically that is close to optimal for matching labels to inputs that it hasn't yet seen (generalize). It seems like for most real world control problems, this method can't trivially be applied because the plant, or the system itself is difficult to mathematically model (a neural network can be designed such that its gradients can be solved for analytically and quickly). As such, for an uncertain system such as a motor or quadcopter, inverse pendulum, self-balancing robot, cruise-control this human intuition of tuning things is a lot cheaper than producing a good model and then trying to analytically solve for it?

# A simplified model of betaflight's control loop

There are generally 2 modes of control that the user can input:

- Acro mode: our control variables are $\dot{\theta_p}, \dot{\theta_r}, \dot{\theta_y}$, which are the angular velocities for the pitch, roll, and yaw respectively
- Angle mode: our control variables are $\theta_p, \theta_r, \theta_y$ instead.

Notice that the bindings like "move stick forward, drone goes forward" are all just results of this, although, I believe angle mode will also try to increase the amount of trust such that gravity gets canceled out in the vertical direction, but, we'll ignore that for now and focus on controlling our main control variables.

Now, it seems like angle mode is simply acro mode, with an extra control loop on top of it. That is, let's say that we define:

$$
\mathbf{\theta} = \begin{bmatrix}
\theta_r\\
\theta_p\\
\theta_y\\
\end{bmatrix}
$$

Also, that's in the reference frame of the drone itself. Then it seems like what we do for angle mode is say:

$$
\mathbf{\dot{\theta}} = K \left(\mathbf{\theta_\text{desired}} - \mathbf{\theta}_\text{actual}\right)
$$

Where $K$ is called "Angle strength" in Betaflight.

# Mixer

So it seems like normally, the motors of the quad spins in a way such that it's a checkerboard pattern

So, something like:

|  | Left | Right |
| --------------- | --------------- | --------------- |
| Front | CW | CCW |
| Back | CCW | CW |

Or:

|  | Left | Right |
| --------------- | --------------- | --------------- |
| Front | CCW | CW |
| Back | CW | CCW |

In theory, there are ways $2*4 = 16$ configurations, however, there are only $C(4, 2) = 6$ different configurations such that the quad copter's frame's torque is balanced when the drone's motors are exerting the same amount of torque in a fixed position, that is (other than the ones mentioned):

|  | Left | Right |
| --------------- | --------------- | --------------- |
| Front | CCW | CCW |
| Back | CW | CW |

|  | Left | Right |
| --------------- | --------------- | --------------- |
| Front | CW | CW |
| Back | CCW | CCW |

|  | Left | Right |
| --------------- | --------------- | --------------- |
| Front | CCW | CW |
| Back | CCW | CW |

|  | Left | Right |
| --------------- | --------------- | --------------- |
| Front | CW | CCW |
| Back | CW | CCW |

However, it's clear that these other configurations has a really difficult time yawing, without affecting the pitch and roll axis. Moreover, wanting pure roll or pure pitch will then be coupled to yaw, as such, the checkerboard pattern will make the control a lot more decoupled and easier to work with.

Now, let's say that we go with the following configuration:

|  | Left | Right |
| --------------- | --------------- | --------------- |
| Front | CW | CCW |
| Back | CCW | CW |

We will also enumerate the motors as follows:

|  | Left | Right |
| --------------- | --------------- | --------------- |
| Front | M4 | M2 |
| Back | M3 | M1 |

This means that we have the following, if we want positive pitch (pitch back):

- increase M4
- increase M2
- decrease M3
- decrease M1

If we want positive roll (roll left):

- decrease M4
- increase M2 
- decrease M3
- increase M1

If we want positive yaw (yaw ccw):

- increase M4
- decrease M2
- decrease M3
- increase M1

In implementation, it is possible that we simply define a singular $u_p$ or something as a control variable for pitch, and we simply state:

$$
\begin{cases}
&u_1 = \dots - u_p\\
&u_2 = \dots + u_p\\
&u_3 = \dots - u_p\\
&u_4 = \dots + u_p\\
\end{cases}
$$

Also, $u_1$, etc refers to the PWM signal (or some sort of signal using some sort of protocol) sent to the ESC of motor 1, etc (always positive).

So in total, we'd probably have something like:

$$
\begin{cases}
&u_1 = u_t - u_p + u_r + u_y\\
&u_2 = u_t + u_p + u_r - u_y\\
&u_3 = u_t - u_p - u_r - u_y \\
&u_4 = u_t + u_p - u_r + u_y\\
\end{cases}
$$

Written in matrix form:

$$
\vec{u} = 
\begin{bmatrix}
u_1\\
u_2\\
u_3\\
u_4\\
\end{bmatrix}
=
\begin{bmatrix}
1 & -1 & 1 & 1\\
1 & 1 & 1 & -1\\
1 & -1 & -1 & -1\\
1 & 1 & -1 & 1\\
\end{bmatrix}
\begin{bmatrix}
u_t\\
u_p\\
u_r\\
u_y\\
\end{bmatrix}
$$

Where:

- $u_t$ is the throttle signal
- $u_p$ is the pitch signal
- $u_r$ is the roll signal
- $u_y$ is the yaw signal

Now, in implementation, we must somehow clamp the signal, while preserving the intention of the control signal, so we can't really do something like $\text{clamp}(u_1)$ etc.

Rather, a way to preserve the shape is to define:

$$
u_\text{overshoot} = \max\left(\vec{u}\right) - u_\text{max}
$$

And then state that, we'll use:

$$
\vec{u} - \max(0, u_\text{overshoot}) \begin{bmatrix}1\\1\\1\\1\end{bmatrix}
$$

This is called desaturation.

We might also need to desaturate it in the opposite direction just in case there is a negative component.

Well, either way, dealing with clamping isn't that crucial to conceptual understanding, what matters is the mixer equation, and apparently, we just use one scalar value to ask for pitch, one scalar to ask for roll, etc.

# Clean flight's source code inspection

So, since we're relying on a pre-existing software, we gotta at least understand what it's doing on a higher level if we want to use it, debug it, and learn the concepts using it effectively. 

Right now, we will be looking at cleanflight V2.0.0.

Inside of `src/main/flight/mixer.c`:

```c
static const motorMixer_t mixerQuadX[] = {
    { 1.0f, -1.0f,  1.0f, -1.0f },          // REAR_R
    { 1.0f, -1.0f, -1.0f,  1.0f },          // FRONT_R
    { 1.0f,  1.0f,  1.0f,  1.0f },          // REAR_L
    { 1.0f,  1.0f, -1.0f, -1.0f },          // FRONT_L
};
```

and inside of `src/main/flight/mixer.h`:

```c
typedef struct motorMixer_s {
    float throttle;
    float roll;
    float pitch;
    float yaw;
} motorMixer_t;
```

So basically, it's pretty much our matrix but we swap the roll and pitch column... but it isn't...

Essentially, the signs are flipped for pitch, roll and yaw (I'm going to need to check on that in the flight controller software).

Now, for the mixing itself, inside of `src/main/flight/mixer.c` and the `mixTable` function:

```c
// ...

throttle = constrainf(throttle / currentThrottleInputRange, 0.0f, 1.0f);
    const float motorOutputRange = motorOutputMax - motorOutputMin;

    float scaledAxisPIDf[3];
    // Calculate and Limit the PIDsum
    scaledAxisPIDf[FD_ROLL] =
        constrainf((axisPID_P[FD_ROLL] + axisPID_I[FD_ROLL] + axisPID_D[FD_ROLL]) / PID_MIXER_SCALING,
        -CONVERT_PARAMETER_TO_FLOAT(pidProfile->pidSumLimit), CONVERT_PARAMETER_TO_FLOAT(pidProfile->pidSumLimit));
    scaledAxisPIDf[FD_PITCH] =
        constrainf((axisPID_P[FD_PITCH] + axisPID_I[FD_PITCH] + axisPID_D[FD_PITCH]) / PID_MIXER_SCALING,
        -CONVERT_PARAMETER_TO_FLOAT(pidProfile->pidSumLimit), CONVERT_PARAMETER_TO_FLOAT(pidProfile->pidSumLimit));
    scaledAxisPIDf[FD_YAW] =
        constrainf((axisPID_P[FD_YAW] + axisPID_I[FD_YAW]) / PID_MIXER_SCALING,
        -CONVERT_PARAMETER_TO_FLOAT(pidProfile->pidSumLimit), CONVERT_PARAMETER_TO_FLOAT(pidProfile->pidSumLimitYaw));

    // Calculate voltage compensation
    const float vbatCompensationFactor = (pidProfile->vbatPidCompensation)  ? calculateVbatPidCompensation() : 1.0f;

    // Find roll/pitch/yaw desired output
    float motorMix[MAX_SUPPORTED_MOTORS];
    float motorMixMax = 0, motorMixMin = 0;
    for (int i = 0; i < motorCount; i++) {
        motorMix[i] =
            scaledAxisPIDf[PITCH] * currentMixer[i].pitch +
            scaledAxisPIDf[ROLL]  * currentMixer[i].roll +
            scaledAxisPIDf[YAW]   * currentMixer[i].yaw * -GET_DIRECTION(mixerConfig()->yaw_motors_reversed);

        if (vbatCompensationFactor > 1.0f) {
            motorMix[i] *= vbatCompensationFactor;  // Add voltage compensation
        }

        if (motorMix[i] > motorMixMax) {
            motorMixMax = motorMix[i];
        } else if (motorMix[i] < motorMixMin) {
            motorMixMin = motorMix[i];
        }
    }

    motorMixRange = motorMixMax - motorMixMin;

    if (motorMixRange > 1.0f) {
        for (int i = 0; i < motorCount; i++) {
            motorMix[i] /= motorMixRange;
        }
        // Get the maximum correction by setting offset to center when airmode enabled
        if (isAirmodeActive()) {
            throttle = 0.5f;
        }
    } else {
        if (isAirmodeActive()) {  // Only automatically adjust throttle during airmode scenario
            float throttleLimitOffset = motorMixRange / 2.0f;
            throttle = constrainf(throttle, 0.0f + throttleLimitOffset, 1.0f - throttleLimitOffset);
        }
    }

// ...
```

throttle seems to be added later:

```c
//...

    // Now add in the desired throttle, but keep in a range that doesn't clip adjusted
    // roll/pitch/yaw. This could move throttle down, but also up for those low throttle flips.
    uint32_t i = 0;
    for (i = 0; i < motorCount; i++) {
        motor[i] = motorOutputMin + lrintf(motorOutputRange * (motorMix[i] + (throttle * currentMixer[i].throttle)));

        // Dshot works exactly opposite in lower 3D section.
        if (mixerInversion) {
            motor[i] = motorOutputMin + (motorOutputMax - motor[i]);
        }

        if (failsafeIsActive()) {
            if (isMotorProtocolDshot())
                motor[i] = (motor[i] < motorOutputMin) ? disarmMotorOutput : motor[i]; // Prevent getting into special reserved range

            motor[i] = constrain(motor[i], disarmMotorOutput, motorOutputMax);
        } else {
            motor[i] = constrain(motor[i], motorOutputMin, motorOutputMax);
        }

        // Motor stop handling
        if (feature(FEATURE_MOTOR_STOP) && ARMING_FLAG(ARMED) && !feature(FEATURE_3D) && !isAirmodeActive()) {
            if (((rcData[THROTTLE]) < rxConfig()->mincheck)) {
                motor[i] = disarmMotorOutput;
            }
        }
    }

//...
```
