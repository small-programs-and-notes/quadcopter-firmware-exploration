# Angle mode PID

Inside of `src/main/flight/pid.c`:

```c
static float pidLevel(int axis, const pidProfile_t *pidProfile, const rollAndPitchTrims_t *angleTrim, float currentPidSetpoint) {
    // calculate error angle and limit the angle to the max inclination
    // rcDeflection is in range [-1.0, 1.0]
    float angle = pidProfile->levelAngleLimit * getRcDeflection(axis);
#ifdef GPS
    angle += GPS_angle[axis];
#endif
    angle = constrainf(angle, -pidProfile->levelAngleLimit, pidProfile->levelAngleLimit);
    const float errorAngle = angle - ((attitude.raw[axis] - angleTrim->raw[axis]) / 10.0f);
    if (FLIGHT_MODE(ANGLE_MODE)) {
        // ANGLE mode - control is angle based
        currentPidSetpoint = errorAngle * levelGain;
    } else {
        // HORIZON mode - mix of ANGLE and ACRO modes
        // mix in errorAngle to currentPidSetpoint to add a little auto-level feel
        const float horizonLevelStrength = calcHorizonLevelStrength();
        currentPidSetpoint = currentPidSetpoint + (errorAngle * horizonGain * horizonLevelStrength);
    }
    return currentPidSetpoint;
}
```

This is clanflight's calculation of angle for angle mode. So, `levelGain`, i've checked, is pretty much the "angle strength", which is just a K_p for the  controller (although, divided by 10).

As for the `attitude` variables, inside of `imu.c`:

```c
STATIC_UNIT_TESTED void imuUpdateEulerAngles(void){
    quaternionProducts buffer;

    if (FLIGHT_MODE(HEADFREE_MODE)) {
       imuQuaternionComputeProducts(&headfree, &buffer);

       attitude.values.roll = lrintf(atan2_approx((+2.0f * (buffer.wx + buffer.yz)), (+1.0f - 2.0f * (buffer.xx + buffer.yy))) * (1800.0f / M_PIf));
       attitude.values.pitch = lrintf(((0.5f * M_PIf) - acos_approx(+2.0f * (buffer.wy - buffer.xz))) * (1800.0f / M_PIf));
       attitude.values.yaw = lrintf((-atan2_approx((+2.0f * (buffer.wz + buffer.xy)), (+1.0f - 2.0f * (buffer.yy + buffer.zz))) * (1800.0f / M_PIf)));
    } else {
       attitude.values.roll = lrintf(atan2_approx(rMat[2][1], rMat[2][2]) * (1800.0f / M_PIf));
       attitude.values.pitch = lrintf(((0.5f * M_PIf) - acos_approx(-rMat[2][0])) * (1800.0f / M_PIf));
       attitude.values.yaw = lrintf((-atan2_approx(rMat[1][0], rMat[0][0]) * (1800.0f / M_PIf)));
    }

    if (attitude.values.yaw < 0)
        attitude.values.yaw += 3600;

    /* Update small angle state */
    if (rMat[2][2] > smallAngleCosZ) {
        ENABLE_STATE(SMALL_ANGLE);
    } else {
        DISABLE_STATE(SMALL_ANGLE);
    }
}
```

And the definition of the `attitude` struct:

```c
typedef union {
    int16_t raw[XYZ_AXIS_COUNT];
    struct {
        // absolute angle inclination in multiple of 0.1 degree    180 deg = 1800
        int16_t roll;
        int16_t pitch;
        int16_t yaw;
    } values;
} attitudeEulerAngles_t;
#define EULER_INITIALIZE  { { 0, 0, 0 } }

extern attitudeEulerAngles_t attitude;
```

So now we need to find `rMat`.

Here's when data is written into `rMat`:

```c
STATIC_UNIT_TESTED void imuComputeRotationMatrix(void){
    imuQuaternionComputeProducts(&q, &qP);

    rMat[0][0] = 1.0f - 2.0f * qP.yy - 2.0f * qP.zz;
    rMat[0][1] = 2.0f * (qP.xy + -qP.wz);
    rMat[0][2] = 2.0f * (qP.xz - -qP.wy);

    rMat[1][0] = 2.0f * (qP.xy - -qP.wz);
    rMat[1][1] = 1.0f - 2.0f * qP.xx - 2.0f * qP.zz;
    rMat[1][2] = 2.0f * (qP.yz + -qP.wx);

    rMat[2][0] = 2.0f * (qP.xz + -qP.wy);
    rMat[2][1] = 2.0f * (qP.yz - -qP.wx);
    rMat[2][2] = 1.0f - 2.0f * qP.xx - 2.0f * qP.yy;

#if defined(SIMULATOR_BUILD) && defined(SKIP_IMU_CALC) && !defined(SET_IMU_FROM_EULER)
    rMat[1][0] = -2.0f * (qP.xy - -qP.wz);
    rMat[2][0] = -2.0f * (qP.xz + -qP.wy);
#endif
}
```

Seems like this is where the sensor fusion happens:

```c
static void imuMahonyAHRSupdate(float dt, float gx, float gy, float gz,
                                bool useAcc, float ax, float ay, float az,
                                bool useMag, float mx, float my, float mz,
                                bool useYaw, float yawError)
{
    static float integralFBx = 0.0f,  integralFBy = 0.0f, integralFBz = 0.0f;    // integral error terms scaled by Ki

    // Calculate general spin rate (rad/s)
    const float spin_rate = sqrtf(sq(gx) + sq(gy) + sq(gz));

    // Use raw heading error (from GPS or whatever else)
    float ez = 0;
    if (useYaw) {
        while (yawError >  M_PIf) yawError -= (2.0f * M_PIf);
        while (yawError < -M_PIf) yawError += (2.0f * M_PIf);

        ez += sin_approx(yawError / 2.0f);
    }

    // Use measured magnetic field vector
    float ex = 0, ey = 0;
    float recipNorm = sq(mx) + sq(my) + sq(mz);
    if (useMag && recipNorm > 0.01f) {
        // Normalise magnetometer measurement
        recipNorm = invSqrt(recipNorm);
        mx *= recipNorm;
        my *= recipNorm;
        mz *= recipNorm;

        // For magnetometer correction we make an assumption that magnetic field is perpendicular to gravity (ignore Z-component in EF).
        // This way magnetic field will only affect heading and wont mess roll/pitch angles

        // (hx; hy; 0) - measured mag field vector in EF (assuming Z-component is zero)
        // (bx; 0; 0) - reference mag field vector heading due North in EF (assuming Z-component is zero)
        const float hx = rMat[0][0] * mx + rMat[0][1] * my + rMat[0][2] * mz;
        const float hy = rMat[1][0] * mx + rMat[1][1] * my + rMat[1][2] * mz;
        const float bx = sqrtf(hx * hx + hy * hy);

        // magnetometer error is cross product between estimated magnetic north and measured magnetic north (calculated in EF)
        const float ez_ef = -(hy * bx);

        // Rotate mag error vector back to BF and accumulate
        ex += rMat[2][0] * ez_ef;
        ey += rMat[2][1] * ez_ef;
        ez += rMat[2][2] * ez_ef;
    }

    // Use measured acceleration vector
    recipNorm = sq(ax) + sq(ay) + sq(az);
    if (useAcc && recipNorm > 0.01f) {
        // Normalise accelerometer measurement
        recipNorm = invSqrt(recipNorm);
        ax *= recipNorm;
        ay *= recipNorm;
        az *= recipNorm;

        // Error is sum of cross product between estimated direction and measured direction of gravity
        ex += (ay * rMat[2][2] - az * rMat[2][1]);
        ey += (az * rMat[2][0] - ax * rMat[2][2]);
        ez += (ax * rMat[2][1] - ay * rMat[2][0]);
    }

    // Compute and apply integral feedback if enabled
    if (imuRuntimeConfig.dcm_ki > 0.0f) {
        // Stop integrating if spinning beyond the certain limit
        if (spin_rate < DEGREES_TO_RADIANS(SPIN_RATE_LIMIT)) {
            const float dcmKiGain = imuRuntimeConfig.dcm_ki;
            integralFBx += dcmKiGain * ex * dt;    // integral error scaled by Ki
            integralFBy += dcmKiGain * ey * dt;
            integralFBz += dcmKiGain * ez * dt;
        }
    }
    else {
        integralFBx = 0.0f;    // prevent integral windup
        integralFBy = 0.0f;
        integralFBz = 0.0f;
    }

    // Calculate kP gain. If we are acquiring initial attitude (not armed and within 20 sec from powerup) scale the kP to converge faster
    const float dcmKpGain = imuRuntimeConfig.dcm_kp * imuGetPGainScaleFactor();

    // Apply proportional and integral feedback
    gx += dcmKpGain * ex + integralFBx;
    gy += dcmKpGain * ey + integralFBy;
    gz += dcmKpGain * ez + integralFBz;

    // Integrate rate of change of quaternion
    gx *= (0.5f * dt);
    gy *= (0.5f * dt);
    gz *= (0.5f * dt);

    quaternion buffer;
    buffer.w = q.w;
    buffer.x = q.x;
    buffer.y = q.y;
    buffer.z = q.z;

    q.w += (-buffer.x * gx - buffer.y * gy - buffer.z * gz);
    q.x += (+buffer.w * gx + buffer.y * gz - buffer.z * gy);
    q.y += (+buffer.w * gy - buffer.x * gz + buffer.z * gx);
    q.z += (+buffer.w * gz + buffer.x * gy - buffer.y * gx);

    // Normalise quaternion
    recipNorm = invSqrt(sq(q.w) + sq(q.x) + sq(q.y) + sq(q.z));
    q.w *= recipNorm;
    q.x *= recipNorm;
    q.y *= recipNorm;
    q.z *= recipNorm;

    // Pre-compute rotation matrix from quaternion
    imuComputeRotationMatrix();
}
```

So they seem to be using some sort of Mahogany filter. This seems quite complicated because this is quite a sophisticated firmware already, but we can do this with a simple complementary filter.

```c
levelGain = pidProfile->pid[PID_LEVEL].P / 10.0f;
```

So, we inherently divide by 10 internally.

We also need to take note of the scaling (inside of `pid.h`):

```c
// Scaling factors for Pids for better tunable range in configurator for betaflight pid controller. The scaling is based on legacy pid controller or previous float
#define PTERM_SCALE 0.032029f
#define ITERM_SCALE 0.244381f
#define DTERM_SCALE 0.000529f
```

As for the PID profile struct:

```c
typedef struct pidProfile_s {
    pid8_t  pid[PID_ITEM_COUNT];

    uint16_t yaw_lpf_hz;                    // Additional yaw filter when yaw axis too noisy
    uint16_t dterm_lpf_hz;                  // Delta Filter in hz
    uint16_t dterm_notch_hz;                // Biquad dterm notch hz
    uint16_t dterm_notch_cutoff;            // Biquad dterm notch low cutoff
    uint8_t dterm_filter_type;              // Filter selection for dterm
    uint8_t itermWindupPointPercent;        // Experimental ITerm windup threshold, percent motor saturation
    uint16_t pidSumLimit;
    uint16_t pidSumLimitYaw;
    uint8_t vbatPidCompensation;            // Scale PIDsum to battery voltage
    uint8_t pidAtMinThrottle;               // Disable/Enable pids on zero throttle. Normally even without airmode P and D would be active.
    uint8_t levelAngleLimit;                // Max angle in degrees in level mode

    uint8_t horizon_tilt_effect;            // inclination factor for Horizon mode
    uint8_t horizon_tilt_expert_mode;       // OFF or ON

    // Betaflight PID controller parameters
    uint16_t itermThrottleThreshold;        // max allowed throttle delta before iterm accelerated in ms
    uint16_t itermAcceleratorGain;          // Iterm Accelerator Gain when itermThrottlethreshold is hit
    uint8_t setpointRelaxRatio;             // Setpoint weight relaxation effect
    uint8_t dtermSetpointWeight;            // Setpoint weight for Dterm (0= measurement, 1= full error, 1 > aggressive derivative)
    uint16_t yawRateAccelLimit;             // yaw accel limiter for deg/sec/ms
    uint16_t rateAccelLimit;                // accel limiter roll/pitch deg/sec/ms
    uint16_t crash_dthreshold;              // dterm crash value
    uint16_t crash_gthreshold;              // gyro crash value
    uint16_t crash_setpoint_threshold;      // setpoint must be below this value to detect crash, so flips and rolls are not interpreted as crashes
    uint16_t crash_time;                    // ms
    uint16_t crash_delay;                   // ms
    uint8_t crash_recovery_angle;           // degrees
    uint8_t crash_recovery_rate;            // degree/second
    pidCrashRecovery_e crash_recovery;      // off, on, on and beeps when it is in crash recovery mode
    uint16_t crash_limit_yaw;               // limits yaw errorRate, so crashes don't cause huge throttle increase
    uint16_t itermLimit;
} pidProfile_t;
```

# Acro mode PID

The full PID controller function is inside of `pid.c`:

```c
void pidController(const pidProfile_t *pidProfile,
                   const rollAndPitchTrims_t *angleTrim,
                   timeUs_t currentTimeUs) {
  static float previousRateError[2];
  const float tpaFactor = getThrottlePIDAttenuation();
  const float motorMixRange = getMotorMixRange();
  static timeUs_t crashDetectedAtUs;

  // Dynamic ki component to gradually scale back integration when above windup
  // point
  const float dynKi = MIN((1.0f - motorMixRange) * ITermWindupPointInv, 1.0f);

  // ----------PID controller----------
  for (int axis = FD_ROLL; axis <= FD_YAW; axis++) {
    float currentPidSetpoint = getSetpointRate(axis);
    if (maxVelocity[axis]) {
      currentPidSetpoint = accelerationLimit(axis, currentPidSetpoint);
    }
    // Yaw control is GYRO based, direct sticks control is applied to rate PID
    if ((FLIGHT_MODE(ANGLE_MODE) || FLIGHT_MODE(HORIZON_MODE)) && axis != YAW) {
      currentPidSetpoint =
          pidLevel(axis, pidProfile, angleTrim, currentPidSetpoint);
    }

    // -----calculate error rate
    const float gyroRate =
        gyro.gyroADCf[axis]; // Process variable from gyro output in deg/sec
    float errorRate = currentPidSetpoint - gyroRate; // r - y

    if (inCrashRecoveryMode &&
        cmpTimeUs(currentTimeUs, crashDetectedAtUs) > crashTimeDelayUs) {
      if (pidProfile->crash_recovery == PID_CRASH_RECOVERY_BEEP) {
        BEEP_ON;
      }
      if (axis == FD_YAW) {
        errorRate = constrainf(errorRate, -crashLimitYaw, crashLimitYaw);
      } else {
        // on roll and pitch axes calculate currentPidSetpoint and errorRate to
        // level the aircraft to recover from crash
        if (sensors(SENSOR_ACC)) {
          // errorAngle is deviation from horizontal
          const float errorAngle =
              -(attitude.raw[axis] - angleTrim->raw[axis]) / 10.0f;
          currentPidSetpoint = errorAngle * levelGain;
          errorRate = currentPidSetpoint - gyroRate;
        }
      }
      // reset ITerm, since accumulated error before crash is now meaningless
      // and ITerm windup during crash recovery can be extreme, especially on
      // yaw axis
      axisPID_I[axis] = 0.0f;
      if (cmpTimeUs(currentTimeUs, crashDetectedAtUs) > crashTimeLimitUs ||
          (motorMixRange < 1.0f &&
           ABS(gyro.gyroADCf[FD_ROLL]) < crashRecoveryRate &&
           ABS(gyro.gyroADCf[FD_PITCH]) < crashRecoveryRate &&
           ABS(gyro.gyroADCf[FD_YAW]) < crashRecoveryRate)) {
        if (sensors(SENSOR_ACC)) {
          // check aircraft nearly level
          if (ABS(attitude.raw[FD_ROLL] - angleTrim->raw[FD_ROLL]) <
                  crashRecoveryAngleDeciDegrees &&
              ABS(attitude.raw[FD_PITCH] - angleTrim->raw[FD_PITCH]) <
                  crashRecoveryAngleDeciDegrees) {
            inCrashRecoveryMode = false;
            BEEP_OFF;
          }
        } else {
          inCrashRecoveryMode = false;
          BEEP_OFF;
        }
      }
    }

    // --------low-level gyro-based PID based on 2DOF PID controller. ----------
    // 2-DOF PID controller with optional filter on derivative term.
    // b = 1 and only c (dtermSetpointWeight) can be tuned (amount derivative on
    // measurement or error).

    // -----calculate P component and add Dynamic Part based on stick input
    axisPID_P[axis] = Kp[axis] * errorRate * tpaFactor;
    if (axis == FD_YAW) {
      axisPID_P[axis] = ptermYawFilterApplyFn(ptermYawFilter, axisPID_P[axis]);
    }

    // -----calculate I component
    const float ITerm = axisPID_I[axis];
    const float ITermNew =
        constrainf(ITerm + Ki[axis] * errorRate * dT * dynKi * itermAccelerator,
                   -itermLimit, itermLimit);
    const bool outputSaturated = mixerIsOutputSaturated(axis, errorRate);
    if (outputSaturated == false || ABS(ITermNew) < ABS(ITerm)) {
      // Only increase ITerm if output is not saturated
      axisPID_I[axis] = ITermNew;
    }

    // -----calculate D component
    if (axis != FD_YAW) {
      // apply filters
      float gyroRateFiltered =
          dtermNotchFilterApplyFn(dtermFilterNotch[axis], gyroRate);
      gyroRateFiltered =
          dtermLpfApplyFn(dtermFilterLpf[axis], gyroRateFiltered);

      float dynC = 0;
      if ((pidProfile->dtermSetpointWeight > 0) && (!flightModeFlags)) {
        dynC = dtermSetpointWeight *
               MIN(getRcDeflectionAbs(axis) * relaxFactor, 1.0f);
      }
      const float rD = dynC * currentPidSetpoint - gyroRateFiltered; // cr - y
      // Divide rate change by dT to get differential (ie dr/dt)
      float delta = (rD - previousRateError[axis]) / dT;

      previousRateError[axis] = rD;

      // if crash recovery is on and accelerometer enabled and there is no gyro
      // overflow, then check for a crash no point in trying to recover if the
      // crash is so severe that the gyro overflows
      if (pidProfile->crash_recovery && !gyroOverflowDetected()) {
        if (ARMING_FLAG(ARMED)) {
          if (motorMixRange >= 1.0f && !inCrashRecoveryMode &&
              ABS(delta) > crashDtermThreshold &&
              ABS(errorRate) > crashGyroThreshold &&
              ABS(getSetpointRate(axis)) < crashSetpointThreshold) {
            inCrashRecoveryMode = true;
            crashDetectedAtUs = currentTimeUs;
          }
          if (inCrashRecoveryMode &&
              cmpTimeUs(currentTimeUs, crashDetectedAtUs) < crashTimeDelayUs &&
              (ABS(errorRate) < crashGyroThreshold ||
               ABS(getSetpointRate(axis)) > crashSetpointThreshold)) {
            inCrashRecoveryMode = false;
            BEEP_OFF;
          }
        } else if (inCrashRecoveryMode) {
          inCrashRecoveryMode = false;
          BEEP_OFF;
        }
      }
      axisPID_D[axis] = Kd[axis] * delta * tpaFactor;
    }

    // Disable PID control if at zero throttle or if gyro overflow detected
    if (!pidStabilisationEnabled || gyroOverflowDetected()) {
      axisPID_P[axis] = 0;
      axisPID_I[axis] = 0;
      axisPID_D[axis] = 0;
    }
  }
}
```

Essentially:

- When we're in angle mode, the `currentPidSetpoint` is determined by a P controller using angle error
- Now, in acro mode, we're dealing with rates error.

We calculate the error rate:

```c
float errorRate = currentPidSetpoint - gyroRate; // r - y
```

The P term calculation is almost textbook PID:

```c
axisPID_P[axis] = Kp[axis] * errorRate * tpaFactor;
```

We just have this extra `tpaFactor` variable.

```c
// -----calculate P component and add Dynamic Part based on stick input
const float tpaFactor = getThrottlePIDAttenuation();
```

Not quite sure what this does...

Inside of `fc_rc.c`:

```c
float getThrottlePIDAttenuation(void)
{
    return throttlePIDAttenuation;
}
```

```c
void updateRcCommands(void)
{
    // PITCH & ROLL only dynamic PID adjustment,  depending on throttle value
    int32_t prop;
    if (rcData[THROTTLE] < currentControlRateProfile->tpa_breakpoint) {
        prop = 100;
        throttlePIDAttenuation = 1.0f;
    } else {
        if (rcData[THROTTLE] < 2000) {
            prop = 100 - (uint16_t)currentControlRateProfile->dynThrPID * (rcData[THROTTLE] - currentControlRateProfile->tpa_breakpoint) / (2000 - currentControlRateProfile->tpa_breakpoint);
        } else {
            prop = 100 - currentControlRateProfile->dynThrPID;
        }
        throttlePIDAttenuation = prop / 100.0f;
    }

    for (int axis = 0; axis < 3; axis++) {
        // non coupled PID reduction scaler used in PID controller 1 and PID controller 2.

        int32_t tmp = MIN(ABS(rcData[axis] - rxConfig()->midrc), 500);
        if (axis == ROLL || axis == PITCH) {
            if (tmp > rcControlsConfig()->deadband) {
                tmp -= rcControlsConfig()->deadband;
            } else {
                tmp = 0;
            }
            rcCommand[axis] = tmp;
        } else {
            if (tmp > rcControlsConfig()->yaw_deadband) {
                tmp -= rcControlsConfig()->yaw_deadband;
            } else {
                tmp = 0;
            }
            rcCommand[axis] = tmp * -GET_DIRECTION(rcControlsConfig()->yaw_control_reversed);
        }
        if (rcData[axis] < rxConfig()->midrc) {
            rcCommand[axis] = -rcCommand[axis];
        }
    }

    int32_t tmp;
    if (feature(FEATURE_3D)) {
        tmp = constrain(rcData[THROTTLE], PWM_RANGE_MIN, PWM_RANGE_MAX);
        tmp = (uint32_t)(tmp - PWM_RANGE_MIN);
        if (getLowVoltageCutoff()->enabled) {
            tmp = tmp * getLowVoltageCutoff()->percentage / 100;
        }
    } else {
        tmp = constrain(rcData[THROTTLE], rxConfig()->mincheck, PWM_RANGE_MAX);
        tmp = (uint32_t)(tmp - rxConfig()->mincheck) * PWM_RANGE_MIN / (PWM_RANGE_MAX - rxConfig()->mincheck);
        if (getLowVoltageCutoff()->enabled) {
            tmp = tmp * getLowVoltageCutoff()->percentage / 100;
        }
    }

    rcCommand[THROTTLE] = rcLookupThrottle(tmp);

    if (feature(FEATURE_3D) && IS_RC_MODE_ACTIVE(BOX3DDISABLE) && !failsafeIsActive()) {
        fix12_t throttleScaler = qConstruct(rcCommand[THROTTLE] - 1000, 1000);
        rcCommand[THROTTLE] = rxConfig()->midrc + qMultiply(throttleScaler, PWM_RANGE_MAX - rxConfig()->midrc);
    }

    if (feature(FEATURE_3D) && isModeActivationConditionPresent(BOX3DONASWITCH) && !failsafeIsActive()) {
        if (IS_RC_MODE_ACTIVE(BOX3DONASWITCH)) {
            reverseMotors = true;
            fix12_t throttleScaler = qConstruct(rcCommand[THROTTLE] - 1000, 1000);
            rcCommand[THROTTLE] = rxConfig()->midrc + qMultiply(throttleScaler, PWM_RANGE_MIN - rxConfig()->midrc);
        }
        else {
            reverseMotors = false;
            fix12_t throttleScaler = qConstruct(rcCommand[THROTTLE] - 1000, 1000);
            rcCommand[THROTTLE] = rxConfig()->midrc + qMultiply(throttleScaler, PWM_RANGE_MAX - rxConfig()->midrc);
        }
    }
    if (FLIGHT_MODE(HEADFREE_MODE)) {
        static t_fp_vector_def  rcCommandBuff;

        rcCommandBuff.X = rcCommand[ROLL];
        rcCommandBuff.Y = rcCommand[PITCH];
        if ((!FLIGHT_MODE(ANGLE_MODE)&&(!FLIGHT_MODE(HORIZON_MODE)))) {
            rcCommandBuff.Z = rcCommand[YAW];
        } else {
            rcCommandBuff.Z = 0;
        }
        imuQuaternionHeadfreeTransformVectorEarthToBody(&rcCommandBuff);
        rcCommand[ROLL] = rcCommandBuff.X;
        rcCommand[PITCH] = rcCommandBuff.Y;
        if ((!FLIGHT_MODE(ANGLE_MODE)&&(!FLIGHT_MODE(HORIZON_MODE)))) {
            rcCommand[YAW] = rcCommandBuff.Z;
        }
    }
}
```

So essentially, after `tpa_breakpoint`, we ramp down linearly.

the I term is also almost textbook but has some anti-windup, safety checks, and also, some sort of dynamic Ki and some sort if iterm accelerator.


```c
// -----calculate I component
const float ITerm = axisPID_I[axis];
const float ITermNew =
    constrainf(ITerm + Ki[axis] * errorRate * dT * dynKi * itermAccelerator,
                -itermLimit, itermLimit);
const bool outputSaturated = mixerIsOutputSaturated(axis, errorRate);
if (outputSaturated == false || ABS(ITermNew) < ABS(ITerm)) {
  // Only increase ITerm if output is not saturated
  axisPID_I[axis] = ITermNew;
}
```

D term is also pretty much textbook PID with some error checking and a low pass filter before it:

```c

// -----calculate D component
if (axis != FD_YAW) {
  // apply filters
  float gyroRateFiltered =
      dtermNotchFilterApplyFn(dtermFilterNotch[axis], gyroRate);
  gyroRateFiltered =
      dtermLpfApplyFn(dtermFilterLpf[axis], gyroRateFiltered);

  float dynC = 0;
  if ((pidProfile->dtermSetpointWeight > 0) && (!flightModeFlags)) {
    dynC = dtermSetpointWeight *
            MIN(getRcDeflectionAbs(axis) * relaxFactor, 1.0f);
  }
  const float rD = dynC * currentPidSetpoint - gyroRateFiltered; // cr - y
  // Divide rate change by dT to get differential (ie dr/dt)
  float delta = (rD - previousRateError[axis]) / dT;

  previousRateError[axis] = rD;

  // if crash recovery is on and accelerometer enabled and there is no gyro
  // overflow, then check for a crash no point in trying to recover if the
  // crash is so severe that the gyro overflows
  if (pidProfile->crash_recovery && !gyroOverflowDetected()) {
    if (ARMING_FLAG(ARMED)) {
      if (motorMixRange >= 1.0f && !inCrashRecoveryMode &&
          ABS(delta) > crashDtermThreshold &&
          ABS(errorRate) > crashGyroThreshold &&
          ABS(getSetpointRate(axis)) < crashSetpointThreshold) {
        inCrashRecoveryMode = true;
        crashDetectedAtUs = currentTimeUs;
      }
      if (inCrashRecoveryMode &&
          cmpTimeUs(currentTimeUs, crashDetectedAtUs) < crashTimeDelayUs &&
          (ABS(errorRate) < crashGyroThreshold ||
            ABS(getSetpointRate(axis)) > crashSetpointThreshold)) {
        inCrashRecoveryMode = false;
        BEEP_OFF;
      }
    } else if (inCrashRecoveryMode) {
      inCrashRecoveryMode = false;
      BEEP_OFF;
    }
  }
  axisPID_D[axis] = Kd[axis] * delta * tpaFactor;
}
```

Now, the scaling is applied to the Kp, Ki and Kd terms directly (this is inside of the `pidInitConfig` function)

```c
for (int axis = FD_ROLL; axis <= FD_YAW; axis++) {
  Kp[axis] = PTERM_SCALE * pidProfile->pid[axis].P;
  Ki[axis] = ITERM_SCALE * pidProfile->pid[axis].I;
  Kd[axis] = DTERM_SCALE * pidProfile->pid[axis].D;
}
```

Yeah, that's pretty much it.

But I still need to look into:

- dynamic Ki and some sort if iterm accelerator
- and also cleanflight's clipping throttle shape problem.

I also need to know how to determine this:

```c
// Scaling factors for Pids for better tunable range in configurator for betaflight pid controller. The scaling is based on legacy pid controller or previous float
#define PTERM_SCALE 0.032029f
#define ITERM_SCALE 0.244381f
#define DTERM_SCALE 0.000529f
```

Like, they can't just be arbitrary right? Why so much precision just to make the "feel" of tuning gains in the settings similar in scale?

the fact is, cleanflight already knows the approximate rarnge, because in the settings, you can only enter integer values, and also, your values probably range from 0 to like 100 or something, meaning that they must have known that for all drones, the PID gains can be reduced to a search space such that:

$$
\begin{case}
k_p \in 0.032 [0, 100]\\
k_d \in 0.000529 [0, 100]\\
k_i \in 0.244381 [0, 100]\\
\end{cases}
$$

So how? How can you generalize that for most drones, 5 inch, 10 inch, tiny whoops, even agricultural drones must have k_p, k_i and k_d in this approximate range?

I don't know. I guess trial and error? Nicholas-Ziegler could help... who knows...
