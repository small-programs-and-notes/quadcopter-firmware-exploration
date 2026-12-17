In order to write the firmware back to the flight controller in case something goes wrong, here's how you would do it:

```
stm32flash -w backup.bin -v -g 0x0 /dev/ttyUSB0
```
