# Dynamic K_i

So if we look at the way K_i is calculated in `pid.c`:

```c
// -----calculate I component
        const float ITerm = axisPID_I[axis];
        const float ITermNew = constrainf(ITerm + Ki[axis] * errorRate * dT * dynKi * itermAccelerator, -itermLimit, itermLimit);
        const bool outputSaturated = mixerIsOutputSaturated(axis, errorRate);
        if (outputSaturated == false || ABS(ITermNew) < ABS(ITerm)) {
            // Only increase ITerm if output is not saturated
            axisPID_I[axis] = ITermNew;
        }
```

Either way, it seems like we multiply it using 2 additional gains, the `dynKi` term and also the `itermAccelerator`.

Dynamic K_i:

```c
const float dynKi = MIN((1.0f - motorMixRange) * ITermWindupPointInv, 1.0f);
```

`ITermWindupPointInv` is defined as such:

```c
ITermWindupPointInv = 1.0f / (1.0f - ITermWindupPoint);
```

```c
const float ITermWindupPoint = (float)pidProfile->itermWindupPointPercent / 100.0f;
```

And inside of cleanflight-configurator, there does doesn't seem to be a setting to enter the ITermWindupPoint.

The default is as such:

```c
void resetPidProfile(pidProfile_t *pidProfile)
{
    RESET_CONFIG(const pidProfile_t, pidProfile,
        .pid = {
            [PID_ROLL] =  { 40, 40, 30 },
            [PID_PITCH] = { 58, 50, 35 },
            [PID_YAW] =   { 70, 45, 20 },
            [PID_ALT] =   { 50, 0, 0 },
            [PID_POS] =   { 15, 0, 0 },     // POSHOLD_P * 100, POSHOLD_I * 100,
            [PID_POSR] =  { 34, 14, 53 },   // POSHOLD_RATE_P * 10, POSHOLD_RATE_I * 100, POSHOLD_RATE_D * 1000,
            [PID_NAVR] =  { 25, 33, 83 },   // NAV_P * 10, NAV_I * 100, NAV_D * 1000
            [PID_LEVEL] = { 50, 50, 75 },
            [PID_MAG] =   { 40, 0, 0 },
            [PID_VEL] =   { 55, 55, 75 }
        },

        .pidSumLimit = PIDSUM_LIMIT,
        .pidSumLimitYaw = PIDSUM_LIMIT_YAW,
        .yaw_lpf_hz = 0,
        .dterm_lpf_hz = 100,    // filtering ON by default
        .dterm_notch_hz = 260,
        .dterm_notch_cutoff = 160,
        .dterm_filter_type = FILTER_BIQUAD,
        .itermWindupPointPercent = 50,
        .vbatPidCompensation = 0,
        .pidAtMinThrottle = PID_STABILISATION_ON,
        .levelAngleLimit = 55,
        .setpointRelaxRatio = 100,
        .dtermSetpointWeight = 0,
        .yawRateAccelLimit = 100,
        .rateAccelLimit = 0,
        .itermThrottleThreshold = 350,
        .itermAcceleratorGain = 1000,
        .crash_time = 500,          // ms
        .crash_delay = 0,           // ms
        .crash_recovery_angle = 10, // degrees
        .crash_recovery_rate = 100, // degrees/second
        .crash_dthreshold = 50,     // degrees/second/second
        .crash_gthreshold = 400,    // degrees/second
        .crash_setpoint_threshold = 350, // degrees/second
        .crash_recovery = PID_CRASH_RECOVERY_OFF, // off by default
        .horizon_tilt_effect = 75,
        .horizon_tilt_expert_mode = false,
        .crash_limit_yaw = 200,
        .itermLimit = 150
    );
}
```

So it's default is:

```
.itermWindupPointPercent = 50,
```

and it's probably going to stay so forever.

seems like `itermAccelerator` is always going to be a constant 1 also...

```c
static float itermAccelerator = 1.0f;
```

So essentially, their windup mechanisms consists of clamping when mixer is saturated, and also the dynamic reduction of i gains. the iterm accelerator seems to be a feature that doesn't really get used.

```c
        const float ITerm = axisPID_I[axis];
        const float ITermNew = constrainf(ITerm + Ki[axis] * errorRate * dT * dynKi * itermAccelerator, -itermLimit, itermLimit);
        const bool outputSaturated = mixerIsOutputSaturated(axis, errorRate);
        if (outputSaturated == false || ABS(ITermNew) < ABS(ITerm)) {
            // Only increase ITerm if output is not saturated
            axisPID_I[axis] = ITermNew;
        }
```

Ok, so there seems to be many different mechanisms to deal with the fact that our motors doesn't have infinite thrust, and that plant changes somewhat when the net throttle increases. Is this the only thing cleanflight implements? There are probably other mechanisms to try to preserve the shape of the flight controller inputs, or limit the throttle such that it still has room left for corrections. Are there simpler ways to preserve the shape?

To detect saturation:

```c
bool mixerIsOutputSaturated(int axis, float errorRate)
{
    if (axis == FD_YAW && (currentMixerMode == MIXER_TRI || currentMixerMode == MIXER_CUSTOM_TRI)) {
        return errorRate > TRICOPTER_ERROR_RATE_YAW_SATURATED;
    } else {
        return motorMixRange >= 1.0f;
    }
    return false;
}
```

Ok, so I guess we'll now need to understand what the mixer is doing.
