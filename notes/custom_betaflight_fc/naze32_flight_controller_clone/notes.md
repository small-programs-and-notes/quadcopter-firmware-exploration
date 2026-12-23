We're attempting to wire up a generic STM32 bluepill development board + MPU6050 + IBUS receiver to see whether we can manage to create a custom flight controller for cheap.

First of all, the firmware is [here](https://github.com/betaflight/betaflight/releases/download/v3.2.5/betaflight_3.2.5_NAZE.hex)

The pinout is stated here:

```
https://betaflight.com/docs/wiki/boards/legacy/NAZE32
```

Video tutorial [here](https://youtu.be/0APV-4ixZtM?si=qbnk1EGg-OZHqjvq).

Here are a few thigns to note:

In the repository (betaflight version 3.2.5, commit tag `6e69ff00c`), notice that in directory

```
cd betaflight/src/main/target/NAZE
```

If you look in `target.h`, we have:

```
#define USE_I2C
#define USE_I2C_DEVICE_2
#define I2C_DEVICE              (I2CDEV_2)
```

so it seems like we're using I2C 2, rather than I2C 1, so connect it to I2C 2 instead.

We can configure the STM32 bluepill as follows:

When we set `BOOT0 = 0`, `BOOT1 = anything`, we essentially just run the program normally.

When we set `BOOT0 = 1`, `BOOT1 = 0`, now we're in bootloader or something mode

Now we connect

We can now check using `stm32flash` program:

```
❯ stm32flash /dev/ttyUSB0
stm32flash 0.7

http://stm32flash.sourceforge.net/

Interface serial_posix: 57600 8E1
Version      : 0x10
Option 1     : 0x00
Option 2     : 0x00
Device ID    : 0x0410 (STM32F10xxx Medium-density)
- RAM        : Up to 20KiB  (512b reserved by bootloader)
- Flash      : Up to 128KiB (size first sector: 4x1024)
- Option RAM : 16b
- System RAM : 2KiB
```

In order to flash, go the `betaflight-configurator` (download the version 10.6.0), load the firmware you downloaded, and set the baudrate to manual at `57600` baud per second.

After flashing set the boot pins back to `BOOT0 = 0` and `BOOT1 = 0` and connect using `115200` and configure as usual!

For serial, just connect to UART2, (look at stm32 bluepill pinout for TX2 and RX2)

For motor pins, notice that in `target.c`:

```
DEF_TIM(TIM1, CH1, PA8,  TIM_USE_MOTOR,             1), // PWM9 - OUT1
DEF_TIM(TIM1, CH4, PA11, TIM_USE_MOTOR,             1), // PWM10 - OUT2
DEF_TIM(TIM4, CH1, PB6,  TIM_USE_MOTOR,             1), // PWM11 - OUT3
DEF_TIM(TIM4, CH2, PB7,  TIM_USE_MOTOR,             1), // PWM12 - OUT4
DEF_TIM(TIM4, CH3, PB8,  TIM_USE_MOTOR,             1), // PWM13 - OUT5
DEF_TIM(TIM4, CH4, PB9,  TIM_USE_MOTOR,             1)  // PWM14 - OUT6
```

So let's connect PA8 to an esc.

For VBAT:

```
#define USE_ADC
#define CURRENT_METER_ADC_PIN   PB1
#define VBAT_ADC_PIN            PA4
#define RSSI_ADC_PIN            PA1
#define EXTERNAL1_ADC_PIN       PA5
```

So use `PA4` for battery voltage

To configure betaflight, we will need an older version of betaflight-configurator, namely, version `10.6.0` which can be found [here](https://github.com/betaflight/betaflight-app/releases/tag/10.6.0)

We can also flash manually using `stm32flash`

```
stm32flash -w firmware.bin -v -g 0x08000000 /dev/ttyUSB0
```
