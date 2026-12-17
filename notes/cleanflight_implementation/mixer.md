So in theory, we already know how the motor commands get mixed for a quad x architecture, the only problem is that we don't know what kind of values cleanflight's using to mix and get the desired angular velocity or something.

So we'll probably encounter 2 things:

- the RC curve
- distributing that command to each motor
- clamping if necessary, while trying to preserve the shape
- dealing with really high rate commands, when the drone is too bulky to keep up (probably the integral windup will indirectly deal with this).

It's important to distinguish which stage should deal with what though.

The first step is generating the desired angular velocity based on the RC stick input. In Acro mode, at the end of this stage, we just get something like `desiredRate` for each pitch, roll, and yaw axis.

Now, the next step is for it to go into the PID stage. The PID stage kinda handles I-term windup, which indirectly also needs to deal with the fact that if the drone is bulky and too slow, the error shouldn't accumulate to the point where the response gets super slow. (in fact, we kinda had first hand experience with this with encoder motor control, where for an input in some range, the control is fine, but if i command something like move 10 meters or something, the accumulation is just too much. Something like leaky integration, or just a simple clamp is what we normally use to handle this). 

Throttle PID Attenuation (TPA), and dynamic Ki sorts of lessen the impact of the fact that we don't have infinite thrust, but isn't the primary mechanism to fully reduce it.

It seems like how we deal with it is now, mixing.

After the PID stage, we get something like:

- $u_p$
- $u_r$
- $u_y$

where $u_p$ kinda measures the amount of "effort", although, this is quite vague. According to the PID function explored in [pid.md](./pid.md), we saw that for the P-gain and the D-gain that we don't have any additional clamping as seen in the I-gain.

Notice that the `pidController` function mutates and stores the calculated PID result (i guess, called PID sum in blackbox):

```c
axisPID_P[axis]
axisPID_I[axis]
axisPID_D[axis]
```

So, the mixer now needs to take that and do its best to try and produce the desired "effort" that the PID gave it.

So we'll now try to explore the different mechanisms that the mixer needs to do in cleanflight.

The mixer matrix for a quad x architecture is defined as such:


```c
static const motorMixer_t mixerQuadX[] = {
    { 1.0f, -1.0f,  1.0f, -1.0f },          // REAR_R
    { 1.0f, -1.0f, -1.0f,  1.0f },          // FRONT_R
    { 1.0f,  1.0f,  1.0f,  1.0f },          // REAR_L
    { 1.0f,  1.0f, -1.0f, -1.0f },          // FRONT_L
};
```

The first step I guess, is to find the endpoints. In `mixer.c`:

```c
void calculateThrottleAndCurrentMotorEndpoints(void)
{
    static uint16_t rcThrottlePrevious = 0;   // Store the last throttle direction for deadband transitions
    float currentThrottleInputRange = 0;

    if(feature(FEATURE_3D)) {
        if (!ARMING_FLAG(ARMED)) {
            rcThrottlePrevious = rxConfig()->midrc; // When disarmed set to mid_rc. It always results in positive direction after arming.
        }

        if(rcCommand[THROTTLE] <= rcCommand3dDeadBandLow) {
            // INVERTED
            motorRangeMin = motorOutputLow;
            motorRangeMax = deadbandMotor3dLow;
            if(isMotorProtocolDshot()) {
                motorOutputMin = motorOutputLow;
                motorOutputRange = deadbandMotor3dLow - motorOutputLow;
            } else {
                motorOutputMin = deadbandMotor3dLow;
                motorOutputRange = motorOutputLow - deadbandMotor3dLow;
            }
            motorOutputMixSign = -1;
            rcThrottlePrevious = rcCommand[THROTTLE];
            throttle = rcCommand3dDeadBandLow - rcCommand[THROTTLE];
            currentThrottleInputRange = rcCommandThrottleRange3dLow;
        } else if(rcCommand[THROTTLE] >= rcCommand3dDeadBandHigh) {
            // NORMAL
            motorRangeMin = deadbandMotor3dHigh;
            motorRangeMax = motorOutputHigh;
            motorOutputMin = deadbandMotor3dHigh;
            motorOutputRange = motorOutputHigh - deadbandMotor3dHigh;
            motorOutputMixSign = 1;
            rcThrottlePrevious = rcCommand[THROTTLE];
            throttle = rcCommand[THROTTLE] - rcCommand3dDeadBandHigh;
            currentThrottleInputRange = rcCommandThrottleRange3dHigh;
        } else if((rcThrottlePrevious <= rcCommand3dDeadBandLow &&
                !isModeActivationConditionPresent(BOX3DONASWITCH)) || 
                isMotorsReversed()) {
            // INVERTED_TO_DEADBAND
            motorRangeMin = motorOutputLow;
            motorRangeMax = deadbandMotor3dLow;
            if(isMotorProtocolDshot()) {
                motorOutputMin = motorOutputLow;
                motorOutputRange = deadbandMotor3dLow - motorOutputLow;
            } else {
                motorOutputMin = deadbandMotor3dLow;
                motorOutputRange = motorOutputLow - deadbandMotor3dLow;
            }
            motorOutputMixSign = -1;
            throttle = 0;
            currentThrottleInputRange = rcCommandThrottleRange3dLow;
        } else {
            // NORMAL_TO_DEADBAND
            motorRangeMin = deadbandMotor3dHigh;
            motorRangeMax = motorOutputHigh;
            motorOutputMin = deadbandMotor3dHigh;
            motorOutputRange = motorOutputHigh - deadbandMotor3dHigh;
            motorOutputMixSign = 1;
            throttle = 0;
            currentThrottleInputRange = rcCommandThrottleRange3dHigh;
        }
    } else {
        throttle = rcCommand[THROTTLE] - rxConfig()->mincheck;
        currentThrottleInputRange = rcCommandThrottleRange;
        motorRangeMin = motorOutputLow;
        motorRangeMax = motorOutputHigh;
        motorOutputMin = motorOutputLow;
        motorOutputRange = motorOutputHigh - motorOutputLow;
        motorOutputMixSign = 1;
    }

    throttle = constrainf(throttle / currentThrottleInputRange, 0.0f, 1.0f);
}
```

So essentially, we're not doing 3d mode, and doing normal flying mode, so we're left with:

```c
        throttle = rcCommand[THROTTLE] - rxConfig()->mincheck;
        currentThrottleInputRange = rcCommandThrottleRange;
        motorRangeMin = motorOutputLow;
        motorRangeMax = motorOutputHigh;
        motorOutputMin = motorOutputLow;
        motorOutputRange = motorOutputHigh - motorOutputLow;
        motorOutputMixSign = 1;
    }

    throttle = constrainf(throttle / currentThrottleInputRange, 0.0f, 1.0f);

```

Where `rcCommand[4]` is a float array defined in `rc_controls.h`, but mostly mutated in `fc_rc.c`.

Throttle RC curve is generated as such:

```c
void generateThrottleCurve(void)
{
    for (int i = 0; i < THROTTLE_LOOKUP_LENGTH; i++) {
        const int16_t tmp = 10 * i - currentControlRateProfile->thrMid8;
        uint8_t y = 1;
        if (tmp > 0)
            y = 100 - currentControlRateProfile->thrMid8;
        if (tmp < 0)
            y = currentControlRateProfile->thrMid8;
        lookupThrottleRC[i] = 10 * currentControlRateProfile->thrMid8 + tmp * (100 - currentControlRateProfile->thrExpo8 + (int32_t) currentControlRateProfile->thrExpo8 * (tmp * tmp) / (y * y)) / 10;
        lookupThrottleRC[i] = PWM_RANGE_MIN + (PWM_RANGE_MAX - PWM_RANGE_MIN) * lookupThrottleRC[i] / 1000; // [MINTHROTTLE;MAXTHROTTLE]
    }
}
```

Essentially, it's recommended to make the throttle curve linear anyway, so this doesn't really matter.

I believe this is how rates are applied:

```c
static void calculateSetpointRate(int axis)
{
    uint8_t rcExpo;
    float rcRate;
    if (axis != YAW) {
        rcExpo = currentControlRateProfile->rcExpo8;
        rcRate = currentControlRateProfile->rcRate8 / 100.0f;
    } else {
        rcExpo = currentControlRateProfile->rcYawExpo8;
        rcRate = currentControlRateProfile->rcYawRate8 / 100.0f;
    }
    if (rcRate > 2.0f) {
        rcRate += RC_RATE_INCREMENTAL * (rcRate - 2.0f);
    }

    // scale rcCommandf to range [-1.0, 1.0]
    float rcCommandf = rcCommand[axis] / 500.0f;
    rcDeflection[axis] = rcCommandf;
    const float rcCommandfAbs = ABS(rcCommandf);
    rcDeflectionAbs[axis] = rcCommandfAbs;

    if (rcExpo) {
        const float expof = rcExpo / 100.0f;
        rcCommandf = rcCommandf * power3(rcCommandfAbs) * expof + rcCommandf * (1-expof);
    }

    float angleRate = 200.0f * rcRate * rcCommandf;
    if (currentControlRateProfile->rates[axis]) {
        const float rcSuperfactor = 1.0f / (constrainf(1.0f - (rcCommandfAbs * (currentControlRateProfile->rates[axis] / 100.0f)), 0.01f, 1.00f));
        angleRate *= rcSuperfactor;
    }

    DEBUG_SET(DEBUG_ANGLERATE, axis, angleRate);

    setpointRate[axis] = constrainf(angleRate, -SETPOINT_RATE_LIMIT, SETPOINT_RATE_LIMIT); // Rate limit protection (deg/sec)
}
```

So, I can assume that `rcCommand` contains integers from -500 to 500, which make sense since servo "PWM" signals normally 1000 micro seconds to 2000 micro seconds, so they must have subtracted 500 or something, to make it symmetric.

To parse this, there's something expo, which gets applied into some sort of cubic:

```c
rcCommandf = rcCommandf * power3(rcCommandfAbs) * expof + rcCommandf * (1-expof);
```

You essentially blend normal, linear curve with the cubic curve.

Now, it will get scaled with the rcRate, but it will also get scaled again with the super rates, which essentially makes it so that the rates are kinda like normal expo around center, but gets way steeper. Either way, at the end, you get a `setPointRate`, which I assume will contain our desired angular velocity.

So, we're working backwards a bit, but to write the signal to the motor control:

```c
static void applyMixToMotors(float motorMix[MAX_SUPPORTED_MOTORS]) {
  // Now add in the desired throttle, but keep in a range that doesn't clip
  // adjusted roll/pitch/yaw. This could move throttle down, but also up for
  // those low throttle flips.
  for (uint32_t i = 0; i < motorCount; i++) {
    float motorOutput =
        motorOutputMin +
        (motorOutputRange * (motorOutputMixSign * motorMix[i] +
                             throttle * currentMixer[i].throttle));

    if (failsafeIsActive()) {
      if (isMotorProtocolDshot()) {
        motorOutput =
            (motorOutput < motorRangeMin)
                ? disarmMotorOutput
                : motorOutput; // Prevent getting into special reserved range
      }
      motorOutput = constrain(motorOutput, disarmMotorOutput, motorRangeMax);
    } else {
      motorOutput = constrain(motorOutput, motorRangeMin, motorRangeMax);
    }

    // Motor stop handling
    if (feature(FEATURE_MOTOR_STOP) && ARMING_FLAG(ARMED) &&
        !feature(FEATURE_3D) && !isAirmodeActive()) {
      if (((rcData[THROTTLE]) < rxConfig()->mincheck)) {
        motorOutput = disarmMotorOutput;
      }
    }
    motor[i] = motorOutput;
  }

  // Disarmed mode
  if (!ARMING_FLAG(ARMED)) {
    for (int i = 0; i < motorCount; i++) {
      motor[i] = motor_disarmed[i];
    }
  }
}
```

so i'm assuming that this whole:

```c
(motorOutputMixSign * motorMix[i] +
                             throttle * currentMixer[i].throttle)
```

Calculation will give a normalized output, because, we're multiplying it with the throttle range.

```c
void mixTable(uint8_t vbatPidCompensation) {
  if (isFlipOverAfterCrashMode()) {
    applyFlipOverAfterCrashModeToMotors();
    return;
  }

  // Find min and max throttle based on conditions. Throttle has to be known
  // before mixing
  calculateThrottleAndCurrentMotorEndpoints();

  // Calculate and Limit the PIDsum
  float scaledAxisPidRoll =
      constrainf(axisPID_P[FD_ROLL] + axisPID_I[FD_ROLL] + axisPID_D[FD_ROLL],
                 -currentPidProfile->pidSumLimit,
                 currentPidProfile->pidSumLimit) /
      PID_MIXER_SCALING;
  float scaledAxisPidPitch =
      constrainf(
          axisPID_P[FD_PITCH] + axisPID_I[FD_PITCH] + axisPID_D[FD_PITCH],
          -currentPidProfile->pidSumLimit, currentPidProfile->pidSumLimit) /
      PID_MIXER_SCALING;
  float scaledAxisPidYaw = constrainf(axisPID_P[FD_YAW] + axisPID_I[FD_YAW],
                                      -currentPidProfile->pidSumLimitYaw,
                                      currentPidProfile->pidSumLimitYaw) /
                           PID_MIXER_SCALING;
  if (!mixerConfig()->yaw_motors_reversed) {
    scaledAxisPidYaw = -scaledAxisPidYaw;
  }

  // Calculate voltage compensation
  const float vbatCompensationFactor =
      (vbatPidCompensation) ? calculateVbatPidCompensation() : 1.0f;

  // Find roll/pitch/yaw desired output
  float motorMix[MAX_SUPPORTED_MOTORS];
  float motorMixMax = 0, motorMixMin = 0;
  for (int i = 0; i < motorCount; i++) {
    float mix = scaledAxisPidRoll * currentMixer[i].roll +
                scaledAxisPidPitch * currentMixer[i].pitch +
                scaledAxisPidYaw * currentMixer[i].yaw;

    mix *= vbatCompensationFactor; // Add voltage compensation

    if (mix > motorMixMax) {
      motorMixMax = mix;
    } else if (mix < motorMixMin) {
      motorMixMin = mix;
    }
    motorMix[i] = mix;
  }

  motorMixRange = motorMixMax - motorMixMin;

  if (motorMixRange > 1.0f) {
    for (int i = 0; i < motorCount; i++) {
      motorMix[i] /= motorMixRange;
    }
    // Get the maximum correction by setting offset to center when airmode
    // enabled
    if (isAirmodeActive()) {
      throttle = 0.5f;
    }
  } else {
    if (isAirmodeActive() ||
        throttle >
            0.5f) { // Only automatically adjust throttle when airmode enabled.
                    // Airmode logic is always active on high throttle
      const float throttleLimitOffset = motorMixRange / 2.0f;
      throttle = constrainf(throttle, 0.0f + throttleLimitOffset,
                            1.0f - throttleLimitOffset);
    }
  }

  // Apply the mix to motor endpoints
  applyMixToMotors(motorMix);
}
```

So you just constraint it with a pid sum limit, and like, that's kinda it... The shape gets preserved, when the correction range is above 1, meaning that it doesn't fit in the normalized values.

Now I still have a couple of issues with this

- `motorOutputRange` is from the min throttle and the max throttle `motorOutputLow = motorConfig()->minthrottle;` etc
- `motorMix` basically, has a maximum output of 1 (theoretically)
- we also add throttle to it, meaning that our sum might still exceed what can be commaneded

```c
float motorOutput =
  motorOutputMin +
  (motorOutputRange * (motorOutputMixSign * motorMix[i] +
  throttle * currentMixer[i].throttle));

if (failsafeIsActive()) {
  if (isMotorProtocolDshot()) {
    motorOutput =
      (motorOutput < motorRangeMin)
      ? disarmMotorOutput
      : motorOutput; // Prevent getting into special reserved range
  }
  motorOutput = constrain(motorOutput, disarmMotorOutput, motorRangeMax);
} else {
  motorOutput = constrain(motorOutput, motorRangeMin, motorRangeMax);
}

```

When they're doing this, when we're getting the `motorOutput` constraint, we're actually, kinda ruining the shape.

It seems like this is kinda something they're willing to accept, because, it's so far out of the normal operating range, and also, even with the throttle at 100%, you can still control the pitch, yaw and roll through the negative sign, even tho the positive sign will get clipped in this scenario.

