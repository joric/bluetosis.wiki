Neither nRF51822 nor ST-Link V2 have SWO pin for printf
([there is no tracing hardware in the nRF51 series](https://devzone.nordicsemi.com/f/nordic-q-a/1875/nrf51822---debug-output-via-j-link-swo)),
so you have to use UART. You only need ONE pin to print and read debug messages using UART (e.g. with Arduino IDE Serial Monitor).

## IAR

In IAR you can try using `NRF_LOG_ENABLED` and `NRF_LOG_USES_UART` in `sdk-config.h`. Note that built in debugging has its own pin settings in `sdk-config.h` (not the ones that are in the `custom_board.h`). Sadly it does not work with GCC (probably not enough RAM on 16K QFAA nRF51 modules).

## GCC

This firmware implements small drop-in logger that initializes and runs local UART. It redirects printf output to a given TX pin, which is pretty convenient and doesn't need much space (but you will be unable to see system messages).

There are no free broken out pins on Mitosis so you can just use pin 19 (bottom right key) as TX_PIN_NUMBER. Hook up a single UART RX pin at 115200 baud (currently pin 21, key S15 or S23, refer to [Mitosis PCB](https://camo.githubusercontent.com/d7fc1af030ad82c822a3c2ffb642460ff1092581/68747470733a2f2f692e696d6775722e636f6d2f5444787558667a2e6a7067)).
You will also need common GND and VCC to make it work. It doesn't really interfere much with the keyboard matrix so you can use any pin you want, just don't use the same pin for TX and RX to avoid feedback.

## Blackmagic

It's recommended to use Bluepill board with Blackmagic firmware as a programmer and a debugger. It has a built in UART (pin A3) on the second virtual COM port so it uses less wires and doesn't need another USB. The best Windows serial monitor is probably Putty with enabled local echo (for keymap testing).

Flashing Bluepill board | Uploading firmware | Debugging firmware
-|-|-
![](https://i.imgur.com/sLyYM27.jpg)|![](https://i.imgur.com/Ikt8yZz.jpg)|![](https://i.imgur.com/KtkEpR9.jpg)