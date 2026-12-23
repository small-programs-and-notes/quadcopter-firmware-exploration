We will now try to compile the Betaflight firmware to a custom target.

The reason why we're doing is:

- we want to build cheap flight controllers because modules are kinda cheap, because of economy of mass
- we want to learn more about how you would be able to compile to a custom target
- learn some patterns on making embedded code that can be used across multiple boards (of the same architecture for now, but it will probably apply to multi-architecture board)

So because we're interested in compiling for the `f1` target, we'll be in an older commit of Betaflight, namely, commit `6e69ff00c`.

We'll try to follow [this tutorial](https://betaflight.com/docs/development/Customized-Version).

So that tutorial links us to this [builid guide for arch linux](https://betaflight.com/docs/development/building/Building-in-Arch-Linux).

So to make a particular target:

```
cd src
git clone git@github.com:betaflight/betaflight.git
cd betaflight
make configs
make MATEKF411
```

The compiled stuff will be in the `obj` directory:

> [!NOTE]
> So since this is like really old, we're going to need an older `arm-none-eabi-gcc` version, namely, version `6.3.1`
> but you can do this by just doing `make arm_sdk_install`, and it should download it locally inside of `./tools` (so that it doesn't mess with your current stuff)

So now, if we want to build a default `NAZE` target, we can just do:

```
make NAZE
```

And then the `.bin` (which you can flash to the `stm32`) will appear in the `obj` directory:

```
❯ ls ./obj/
 betaflight_3.2.5_NAZE.bin   betaflight_3.2.5_NAZE.hex   main
```

The `.bin` will be the actual data that's going to sit within the flash of the microcontroller.

In our case, we're interested in the stm32 blue pill, which has info as such:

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

So basically, we're using every last drop of the flash space, because, if we check the size of our `.bin`:

```
.rwxr-xr-x k1mch1 k1mch1 126 KB Tue Dec 22 23:58:15 2026  betaflight_3.2.5_NAZE.bin
```

```
❯ stat -c '%n: %s bytes' ./obj/betaflight_3.2.5_NAZE.bin
./obj/betaflight_3.2.5_NAZE.bin: 128898 bytes
```

```
❯ arm-none-eabi-size ./obj/main/betaflight_NAZE.elf
   text    data     bss     dec     hex filename
 127358    1536   17056  145950   23a1e ./obj/main/betaflight_NAZE.elf
```

So we barely have anything left.

Now, I have a few questions that we need to answer:

- do we have to specify what kind of IMU we will use in the target? or does beta flight automatically recognizes it based on the typical I2C addresses?
- can we change the default I2C to I2C1 and free up I2C2 in order to use Serial 3 (because I2C2 and Serial 3 overlap)?
- for SPI stuff, like, an onboard flash chip, or sd-card reader for black box debugging, must we specify it in the flash chip as well?
- for the f1 chip, we're constraint on both flash size and also CPU utilization. Thus, will adding Serial 3 and black box be way too much for both constraints? Will removing other features help, such as unused radio receiver protocols, and so on?

Also, I realized that not all bluepills are made the same, that is, betaflight is only going to run on f1 boards that have 128KiB of flash. 

So actually, we'll make it a bit more general by compiling this to an `f401rct6` board, because there isn't a default target that quite uses the `f401` target.

Ok so i do have an f411 board, so I'm not going to have to do much changing on that one because there's already this `MATEKF411` target. But let's say that I have an `f401rct6`. Let's now try to compile to that board. Is that even possible?

Let's talk about how Betaflight can compile to different targets in the first place (and later we can generalize that to how one would be able to write embedded code that can be ran on multiple platform as well, such as Marlin, Iron OS, ELRS, Edge TX, for example). So Betaflight is actually a little bit more constraint, because we see that we needed `arm-none-eabi-gcc` and similar tools, meaning that its generality only extends to around the embedded arm stuff (I suppose you could make it work with the RP2040 too, although I'm not too sure). 

Essentially, I conjecture that there are functions and stuff that `arm-none-eabi-gcc` supports across all architectures, such as how you would do DMA. What differs however, would probably be the register addresses, and obviously stuff like how many GPIO there are, how many I2C peripherals there are and timers and all of this stuff. However, I see that, just from a quick glance at each target inside of the `src/main/target` directory, the `target.c` and `target.h` files already references macros to different registers I guess, which means that at some layer below it, someone must have already figured out what registers mapped to what GPIO or what timers right? So how does this work? Because if we were to compile to an unconventional target like an `f401rct6`, or perhaps a newly released chip, does Betaflight need to define what registers mapped to what alias? Or where does this mapping happen?

Ok so at the lowest layer, we have DMA. Now the compiler `arm-none-eabi-gcc` can convert DMA code into machine code without a problem, however, we must DMA correctly and meaningfully. Thus, there needs to be a layer on top, that maps registers to what the registers actually do. And apparently, for that layer, there are stuff for like the `f1` boards, `f405` boards, `f411` boards and so on. And what layer is that? I assume that it has something to do with the `F405_TARGETS    += $(TARGET)` line in the `target.mk` file. And since this is a make file, it's doing an even higher level "what files to include when compiling" than even the linker phase.

Ok, so that's where it is. The concept is called "platforms". That's the next categorization that we make. So at the lowest layer, we have DMA, however, we don't know what registers do what, or even what to do with those registers. At the layer above that, we have platforms, which now knows that addresses do what, and further more, what it should do with those addresses.

Now, let's see how this happens in actual Betaflight firmware.

When we compile, for example, `make MATEKF411`, or let's say, to be more specific, `make TARGET=MATEKF411`:

```
%% startup_stm32f411xe.s 
%% system_stm32f4xx.c 
%% accgyro_mpu.c 
%% adc_stm32f4xx.c 
%% bus_i2c_stm32f10x.c 
%% dma_stm32f4xx.c 
%% inverter.c 
%% light_ws2811strip_stdperiph.c 
%% pwm_output_dshot.c 
%% (size optimised) serial_uart_init.c 
%% serial_uart_stm32f4xx.c 
%% system_stm32f4xx.c 
%% timer_stm32f4xx.c 
%% accgyro_spi_mpu6500.c 
%% accgyro_mpu6500.c 
%% accgyro_spi_mpu6000.c 
%% barometer_bmp085.c 
%% barometer_bmp280.c 
%% barometer_ms5611.c 
%% max7456.c 
%% arm_mult_f32.c 
%% arm_rfft_fast_f32.c 
%% arm_rfft_fast_init_f32.c 
%% arm_cfft_f32.c 
%% arm_common_tables.c 
%% arm_cfft_radix8_f32.c 
%% arm_cmplx_mag_f32.c 
%% arm_bitreversal2.S 
%% arm_max_f32.c 
%% build_config.c 
%% debug.c 
%% target.c 
%% main.c 
%% version.c 
%% bitarray.c 
%% crc.c 
%% (speed optimised) encoding.c 
%% (speed optimised) filter.c 
%% huffman_table.c 
%% huffman.c 
%% (speed optimised) maths.c 
%% (speed optimised) typeconversion.c 
%% streambuf.c 
%% printf.c 
%% (size optimised) config_eeprom.c 
%% (size optimised) feature.c 
%% (size optimised) parameter_group.c 
%% (speed optimised) bus.c 
%% (size optimised) config_streamer.c 
%% (speed optimised) adc.c 
%% (speed optimised) buf_writer.c 
%% (size optimised) bus_i2c_config.c 
%% (speed optimised) bus_spi.c 
%% (speed optimised) exti.c 
%% bus_i2c_soft.c 
%% (size optimised) bus_spi_config.c 
%% (size optimised) bus_spi_pinconfig.c 
%% bus_i2c_busdev.c 
%% (speed optimised) io.c 
%% buttons.c 
%% display.c 
%% sound_beeper.c 
%% transponder_ir.c 
%% (speed optimised) timer.c 
%% (speed optimised) rcc.c 
%% transponder_ir_arcitimer.c 
%% (speed optimised) serial.c 
%% transponder_ir_erlt.c 
%% fc_dispatch.c 
%% config.c 
%% transponder_ir_ilap.c 
%% bus_spi_soft.c 
%% fc_msp.c 
%% (size optimised) serial_pinconfig.c 
%% light_led.c 
%% resource.c 
%% (speed optimised) serial_uart.c 
%% fc_hardfaults.c 
%% (speed optimised) runtime_config.c 
%% (speed optimised) fc_tasks.c 
%% fc_msp_box.c 
%% (size optimised) serial_uart_pinconfig.c 
%% beeper.c 
%% stack_check.c 
%% (speed optimised) serial.c 
%% (speed optimised) system.c 
%% voltage.c 
%% statusindicator.c 
%% controlrate_profile.c 
%% (size optimised) fc_init.c 
%% camera_control.c 
%% gyro_sync.c 
%% rcsplit.c 
%% (size optimised) msp_serial.c 
%% transponder_ir.c 
%% rx_nrf24l01.c 
%% pwm_esc_detect.c 
%% battery.c 
%% rx_spi.c 
%% serial_softserial.c 
%% (speed optimised) fc_rc.c 
%% rx_xn297.c 
%% (speed optimised) pwm_output.c 
%% (speed optimised) fc_core.c 
%% (speed optimised) rc_controls.c 
%% rx_pwm.c 
%% rc_modes.c 
%% (size optimised) cli.c 
%% (speed optimised) scheduler.c 
%% current.c 
%% rc_adjustments.c 
%% (size optimised) settings.c 
%% failsafe.c 
%% altitude.c 
%% (speed optimised) imu.c 
%% (speed optimised) mixer.c 
%% (speed optimised) pid.c 
%% (size optimised) serial_4way.c 
%% servos.c 
%% jetiexbus.c 
%% (size optimised) serial_4way_stk500v2.c 
%% (speed optimised) ibus.c 
%% msp.c 
%% nrf24_h8_3d.c 
%% nrf24_inav.c 
%% nrf24_syma.c 
%% nrf24_v202.c 
%% (speed optimised) acceleration.c 
%% compass.c 
%% (speed optimised) xbus.c 
%% (size optimised) serial_4way_avrootloader.c 
%% nrf24_cx10.c 
%% (speed optimised) boardalignment.c 
%% (speed optimised) gyroanalyse.c 
%% (speed optimised) gyro.c 
%% blackbox.c 
%% initialisation.c 
%% blackbox_encoding.c 
%% blackbox_io.c 
%% (size optimised) cms.c 
%% (size optimised) cms_menu_blackbox.c 
%% (size optimised) cms_menu_builtin.c 
%% (size optimised) cms_menu_imu.c 
%% (size optimised) cms_menu_ledstrip.c 
%% pwm.c 
%% (size optimised) cms_menu_misc.c 
%% (size optimised) cms_menu_osd.c 
%% (speed optimised) rx.c 
%% (size optimised) vtx_common.c 
%% navigation.c 
%% displayport_msp.c 
%% (speed optimised) displayport_max7456.c 
%% cms_menu_vtx_rtc6705.c 
%% (size optimised) dashboard.c 
%% cms_menu_vtx_smartaudio.c 
%% (speed optimised) rx_spi.c 
%% displayport_oled.c 
%% sonar.c 
%% gps.c 
%% (speed optimised) sbus.c 
%% cms_menu_vtx_tramp.c 
%% (speed optimised) spektrum.c 
%% telemetry.c 
%% crsf.c 
%% barometer.c 
%% srxl.c 
%% frsky.c 
%% (speed optimised) sumd.c 
%% hott.c 
%% mavlink.c 
%% msp_shared.c 
%% sumh.c 
%% smartport.c 
%% ibus.c 
%% esc_sensor.c 
%% (size optimised) vtx_string.c 
%% ltm.c 
%% (size optimised) vtx_rtc6705.c 
%% (speed optimised) light_ws2811strip.c 
%% (size optimised) vtx_smartaudio.c 
%% colorconversion.c 
%% (size optimised) vtx_tramp.c 
%% ibus_shared.c 
%% gps_conversion.c 
%% display_ug2864hsweg01.c 
%% (size optimised) vtx_control.c 
%% (size optimised) serial_escserial.c 
%% misc.c 
%% stm32f4xx_adc.c 
%% stm32f4xx_dfsdm.c 
%% stm32f4xx_dma2d.c 
%% sonar_hcsr04.c 
%% stm32f4xx_dma.c 
%% (speed optimised) crsf.c 
%% stm32f4xx_iwdg.c 
%% stm32f4xx_exti.c 
%% stm32f4xx_flash.c 
%% (speed optimised) osd.c 
%% stm32f4xx_pwr.c 
%% stm32f4xx_ltdc.c 
%% ledstrip.c 
%% stm32f4xx_rcc.c 
%% stm32f4xx_dac.c 
%% stm32f4xx_rng.c 
%% stm32f4xx_spi.c 
%% stm32f4xx_sdio.c 
%% stm32f4xx_syscfg.c 
%% stm32f4xx_tim.c 
%% stm32f4xx_usart.c 
%% stm32f4xx_dcmi.c 
%% usb_core.c 
%% stm32f4xx_wwdg.c 
%% usb_dcd_int.c 
%% usb_dcd.c 
%% usbd_core.c 
%% usbd_desc.c 
%% usbd_usr.c 
%% serial_usb_vcp.c 
%% usbd_req.c 
%% usbd_cdc_vcp.c 
%% usb_io.c 
%% stm32f4xx_i2c.c 
%% stm32f4xx_gpio.c 
%% usbd_cdc_core.c 
%% sdcard.c 
%% usbd_ioreq.c 
%% sdcard_standard.c 
%% stm32f4xx_it.c 
%% asyncfatfs.c 
%% fat_standard.c 
%% usb_bsp.c 
```

Ok i see, so we're the one defining TARGET, and then, now, we have included our TARGET into one of these `*_TARGET` platforms. But I have a question, is the `*_TARGET` mutually exclusive? Furthermore, I assume that by including ourselves inside of one of the platforms, the platform itself will provide some more details on what we actually want to do for our particular board right?

Yes, once you've grouped yourself into one of the platform (also, they're mutually exclusive), we get essentially say that how we configure some parts of our boards is the same across this particular platform.

This means that we automatically get:

- start up assembly (which is the `.s` we see at the top)
- registers and timers definitions
- GPIO, DMA, SPI, I2C, UART implementations
- clock initialisation

So basically, when it comes to easily compiling for a custom board, it would be best if the board is already included within one of the supported "platforms". So essentially, the cheapest option is to use an `f411` board. We can also use the `f1` chips, as long as it's 128KiB of flash.

Let's now get started with how one would be able to compile a custom flight controller board.

So let's start simple and because we can't easily compile to an `f401` chip because it doesn't directly belong to one of the "platforms" betaflight already implemented, we will use a typical `f1` chip with 128KiB of flash.

So let's start with the `target.mk` file because it's at the level of the build system, which performs some logic like "what files should I include to compile for this particular target?". This probably also directly influences the flash size.

```
F1_TARGETS  += $(TARGET)
FEATURES    = ONBOARDFLASH

TARGET_SRC = \
            drivers/accgyro/accgyro_adxl345.c \
            drivers/accgyro/accgyro_bma280.c \
            drivers/accgyro/accgyro_l3g4200d.c \
            drivers/accgyro/accgyro_mma845x.c \
            drivers/accgyro/accgyro_mpu.c \
            drivers/accgyro/accgyro_mpu3050.c \
            drivers/accgyro/accgyro_mpu6050.c \
            drivers/accgyro/accgyro_mpu6500.c \
            drivers/accgyro/accgyro_spi_mpu6500.c \
            drivers/barometer/barometer_bmp085.c \
            drivers/barometer/barometer_bmp280.c \
            drivers/barometer/barometer_ms5611.c \
            drivers/compass/compass_hmc5883l.c
```

Right now, this is what we have.

Also, notice that I think we can make a completely custom target, like `make TARGET=CUSTOMF1` if we just copy that directory and rename as `CUSTOMF1`, it should still work.

Yeah it still seems to work.

```
./tools/gcc-arm-none-eabi-6-2017-q2-update/bin/arm-none-eabi-size ./obj/main/betaflight_CUSTOMF1.elf
   text    data     bss     dec     hex filename
 127366    1536   17056  145958   23a26 ./obj/main/betaflight_CUSTOMF1.elf
```

So now we can begin editing which stuff we want to include, which I2C is our main I2C, etc.

First of all, maybe we can remove some of the drivers we are not actually using, such as the barometers, the magnetometer, and stuff like the MPU3050, adxl345, etc.

However, if I want to sucessfully compile it, I would probably need to remove some `#define` inside of both `target.h` and `target.c`.

Yeah I assume we have to remove some of this in `target.h`:

```
#define GYRO
#define USE_GYRO_MPU3050
#define USE_GYRO_MPU6050
#define USE_GYRO_MPU6500
#define USE_GYRO_SPI_MPU6500

#define GYRO_MPU3050_ALIGN      CW0_DEG
#define GYRO_MPU6050_ALIGN      CW0_DEG
#define GYRO_MPU6500_ALIGN      CW0_DEG

#define ACC
#define USE_ACC_ADXL345
#define USE_ACC_BMA280
#define USE_ACC_MMA8452
#define USE_ACC_MPU6050
#define USE_ACC_MPU6500
#define USE_ACC_SPI_MPU6500

#define ACC_ADXL345_ALIGN       CW270_DEG
#define ACC_MPU6050_ALIGN       CW0_DEG
#define ACC_MMA8452_ALIGN       CW90_DEG
#define ACC_BMA280_ALIGN        CW0_DEG
#define ACC_MPU6500_ALIGN       CW0_DEG

#define BARO
#define USE_BARO_MS5611 // needed for Flip32 board
#define USE_BARO_BMP280

```

We also want to remove soft serial and change the main I2C to I2C1 on pin `PB8` for SCL and pin `PB9` for SDA.

This should then free up pin PB11 and pin PB10 which can then be used for UART3. And then we would still have another UART1, which can be used for logging or something.

Let me try to trace up the definitions, especially for the I2C stuff.

Inside of `bus_i2c_stm32f10x.c`, I see something like this:

```
const i2cHardware_t i2cHardware[I2CDEV_COUNT] = {
#ifdef USE_I2C_DEVICE_1
    {
        .device = I2CDEV_1,
        .reg = I2C1,
        .sclPins = { DEFIO_TAG_E(PB6), DEFIO_TAG_E(PB8) },
        .sdaPins = { DEFIO_TAG_E(PB7), DEFIO_TAG_E(PB9) },
        .rcc = RCC_APB1(I2C1),
        .ev_irq = I2C1_EV_IRQn,
        .er_irq = I2C1_ER_IRQn,
    },
#endif
#ifdef USE_I2C_DEVICE_2
    {
        .device = I2CDEV_2,
        .reg = I2C2,
        .sclPins = { DEFIO_TAG_E(PB10), DEFIO_TAG_E(PF1) },
        .sdaPins = { DEFIO_TAG_E(PB11), DEFIO_TAG_E(PF0) },
        .rcc = RCC_APB1(I2C2),
        .ev_irq = I2C2_EV_IRQn,
        .er_irq = I2C2_ER_IRQn,
    },
#endif
#ifdef USE_I2C_DEVICE_3
    {
        .device = I2CDEV_3,
        .reg = I2C3,
        .sclPins = { DEFIO_TAG_E(PA8) },
        .sdaPins = { DEFIO_TAG_E(PC9) },
        .rcc = RCC_APB1(I2C3),
        .ev_irq = I2C3_EV_IRQn,
        .er_irq = I2C3_ER_IRQn,
    },
#endif
};
```

So I this `I2CDEV_1`, etc is defined somewhere earlier I think. Yet we still have to specify where the SDA and SCL pins are... Strange...

However, inside of `bus_i2c_config.c` I see:

```
#ifdef STM32F1
#ifndef I2C1_SCL
#define I2C1_SCL PB8
#endif
#ifndef I2C1_SDA
#define I2C1_SDA PB9
#endif
#ifndef I2C2_SCL
#define I2C2_SCL PB10
#endif
#ifndef I2C2_SDA
#define I2C2_SDA PB11
#endif
#endif // STM32F1
```

So we defined it here as well...

Yeah, I think this `I2CDEV_1` that gets referenced later is defined in `bus_i2c.h`.

```
typedef enum I2CDevice {
    I2CINVALID = -1,
    I2CDEV_1   = 0,
    I2CDEV_2,
    I2CDEV_3,
    I2CDEV_4,
} I2CDevice;

#if defined(STM32F1) || defined(STM32F3)
#define I2CDEV_COUNT 2
#elif defined(STM32F4)
#define I2CDEV_COUNT 3
#elif defined(STM32F7)
#define I2CDEV_COUNT 4
#else
#define I2CDEV_COUNT 4
#endif
```

And stuff like `I2CDEV_1` is just an enum to 1, etc.

So essentially, when configuring inside of `target.h`, we see references to `USE_I2C` and stuff.

```
#define USE_I2C
#define USE_I2C_DEVICE_2
#define I2C_DEVICE              (I2CDEV_2)

// #define SOFT_I2C // enable to test software i2c
// #define SOFT_I2C_PB1011 // If SOFT_I2C is enabled above, need to define pinout as well (I2C1 = PB67, I2C2 = PB1011)
// #define SOFT_I2C_PB67
```

So `I2CDEV_2` is defined inside of `bus_i2c.h`, meanwhile, `USE_I2C_DEVICE_2` has consequences in `bus_i2c_stm32f10x.c`. Inside of that file in particular, we see what it means to be an I2C device, that is, which pins are SDA, which pins are SCL, etc.

As such, I think if we want to use I2C 1 instead, I would just use:

```
#define USE_I2C
#define USE_I2C_DEVICE_1
#define I2C_DEVICE              (I2CDEV_1)
```

and we should now use `PB8` and `PB9` for our I2C.

So this actually seems to compile fine, although we would have to verify it by flashing it to a flight controller.

```
stm32flash -w firmware.bin -v -g 0x08000000 /dev/ttyUSB0
```

Now when we check:

```
resource BEEPER 1 A12
resource MOTOR 1 A08
resource MOTOR 2 A11
resource MOTOR 3 B06
resource MOTOR 4 B07
resource MOTOR 5 B08
resource MOTOR 6 B09
resource PPM 1 A00
resource PWM 1 A00
resource PWM 2 A01
resource PWM 3 A02
resource PWM 4 A03
resource PWM 5 A06
resource PWM 6 A07
resource PWM 7 B00
resource PWM 8 B01
resource LED_STRIP 1 A06
resource SERIAL_TX 1 A09
resource SERIAL_TX 2 A02
resource SERIAL_TX 11 A07
resource SERIAL_TX 12 B01
resource SERIAL_RX 1 A10
resource SERIAL_RX 2 A03
resource SERIAL_RX 11 A06
resource SERIAL_RX 12 B00
resource INVERTER 2 B02
resource I2C_SCL 1 B08
resource I2C_SDA 1 B09
resource LED 1 B03
resource LED 2 B04
resource SPI_SCK 2 B13
resource SPI_MISO 2 B14
resource SPI_MOSI 2 B15
resource ADC_BATT 1 A04
resource ADC_RSSI 1 A01
resource ADC_CURR 1 B01
resource ADC_EXT 1 A05
```

Notice that `I2C_SCL` is `PB8`, and `I2C_SDA` is `PB9`

However, right now, it doesn't seem to be working, so we'll need to see what's wrong later.
