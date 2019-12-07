You will need to consequently flash 2 files, softdevice and firmware (order does not matter):

* `s130_nrf51_2.0.1_softdevice.hex` from the [Nordic site](https://www.nordicsemi.com/search?query=s130) or from [nRF5x SDK 12.3.0](http://developer.nordicsemi.com/nRF5_SDK/nRF5_SDK_v12.x.x/nRF5_SDK_12.3.0_d7731ad.zip)
* `nrf51822_xxac.hex`, the latest .hex file from the [releases section](https://github.com/joric/bluetosis/releases)

It's enough to flash softdevice just once (it never changes and adresses do not overlap).

## SWD Programmers

You may use either ST-Link V2 or BluePill-based DIY Blackmagic programmer (the latter is more convenient)

### ST-LINK/V2

You can purchase the ST-LINK/V2 programmer for [$1.39](https://www.aliexpress.com/item/2022854051.html) on Aliexpress.

You will need the following software:

* [OpenOCD](http://www.freddiechopin.info/en/download/category/10-openocd-dev) - embedded debugger for Windows 10 ([openocd-0.10.0-dev-00247-g73b676c.7z](http://www.freddiechopin.info/en/download/category/10-openocd-dev?download=140%3Aopenocd-0.10.0-dev-00247-g73b676c))
* [Zadig](https://zadig.akeo.ie) - you will need to install libusb in order to run OpenOCD ([zadig-2.3.exe](https://zadig.akeo.ie/downloads/zadig-2.3.exe))

To flash nRF modules, connect ST-LINK/V2 to the module programming pins (SWCLK, SWDIO, GND, 3.3V - top to bottom, see [Hardware](https://github.com/joric/bluetosis/wiki/Hardware)) and run this batch:

```
@echo off
set path=C:\SDK\openocd-0.10.0-dev-00247-g73b676c\bin-x64;%path%
set file=%~dp0custom\iar\_build\nrf51822_xxac.hex
openocd -f interface/stlink-v2.cfg -f target/nrf51.cfg -c init ^
-c "reset halt" -c "flash write_image erase %file:\=/%" -c reset -c exit

```

### Blackmagic

The cheapest option for Blackmagic is Bluepill, [$1.58](https://www.aliexpress.com/item//32583160323.html) STM32 board (STM32F103C8T6). It creates two virtual ports via USB (GDB and UART for debugging) and does not use OpenOCD. You will also need [$0.98](https://www.aliexpress.com/item//32650897782.html) UART TTL Module to flash it.

* [Blackmagic](https://github.com/blacksphere/blackmagic) firmware (namely [blackmagic.bin](https://github.com/joric/bluetosis/releases/download/0.0.2/blackmagic.bin), built with `make PROBE_HOST=stlink`)
* [blackmagic_dfu.bin](https://github.com/joric/bluetosis/releases/download/0.0.2/blackmagic_dfu.bin) (blackmagic bootloader)
* [blackmagic.bin](https://github.com/joric/bluetosis/releases/download/0.0.2/blackmagic.bin) (stripped down to 57kb as written [here](https://primalcortex.wordpress.com/2017/06/13/building-a-black-magic-debug-probe/), only stm32f1 and nrf5x supported)

To flash the STM32 board, you will need an UART adapter. Set jumpers to bootloader mode (BOOT0 jumper=1, BOOT1 jumper=0), hook up UART (A9 - RX, A10 - TX). You can use either stm32loader with dfu-util or Demonstrator GUI (windows only).

### STM32Loader with dfu-util

* https://github.com/jsnyder/stm32loader
* https://sourceforge.net/projects/dfu-util/

```
stm32loader.py -p \\.\COM5  -e -w -v ../blackmagic_dfu.bin # considering COM5 is UART
dfu-util -d 1d50:6018,:6017 -s 0x08002000:leave -D blackmagic.bin # flash firmware
```
### Demonstrator GUI

* [STM32 Flash loader demonstrator](https://www.st.com/en/development-tools/flasher-stm32.html) (stock STM32 firmware flasher)

Flash blackmagic_dfu.bin at default offset with "Erase all" option then flash blackmagic.bin at 0x08002000 with "Erase necessary pages" option. The blackmagic.bin needs to be stripped to 64k as written [here](https://primalcortex.wordpress.com/2017/06/13/building-a-black-magic-debug-probe/), or you could try force selecting 128K device (doesn't always work). 

**WARNING** Apparently new Bluepill revisions have a problem with R3 resistor being 100K instead of 10K preventing BOOT0 mode. See [#13](https://github.com/joric/bluetosis/issues/13).

Then unplug UART adapter, set jumpers back, plug in USB and update USB drivers with libusb from Zadig.

### Flashing nRF firmware

* [arm-none-eabi-gdb](https://developer.arm.com/tools-and-software/open-source-software/gnu-toolchain/gnu-rm/downloads) (I use one from the gnu-rm toolchain)

To flash nRF module, hook it up to the STM32 board (A5 - SWCLK, B14 - SWDIO, GND - GND, 3.3V - VCC) and run this batch (considering COM5 is the first virtual port):

```
arm-none-eabi-gdb --quiet --batch -ex "target extended-remote \\.\COM5" ^
-ex "mon swdp_scan" -ex "att 1" –ex "load nrf51822_xxac.hex" –ex kill
```

## Debugging

Neither nRF51822 nor ST-Link V2 have SWO pin for printf
([there is no tracing hardware in the nRF51 series](https://devzone.nordicsemi.com/f/nordic-q-a/1875/nrf51822---debug-output-via-j-link-swo)),
so you have to use UART. You only need ONE pin to print debug messages.

It's pretty convenient to use Bluepill board with Blackmagic firmware both as a programmer and a debugger. It has built in UART (A2 - RX, A3 - TX - our debug pin) on the second virtual COM port and occupies only one physical USB. The best Windows serial monitor is probably Putty with enabled local echo (for keymap testing).

### GCC

This firmware implements small drop-in logger that initializes and runs local UART. It redirects printf output to a given TX pin and doesn't need much space (but you will be unable to see system messages).

There are no free broken out pins on Mitosis so you can just use pin 19 (bottom right key) as TX_PIN_NUMBER. Hook up a single UART RX pin at 115200 baud (currently pin 21, key S15 or S23, see [Hardware](https://github.com/joric/bluetosis/wiki/Hardware)).
You will also need common GND and VCC to make it work. It doesn't really interfere much with the keyboard keys so you can use any pin you want, just don't use the same pin for TX and RX to avoid feedback.

### IAR

In IAR you can try using `NRF_LOG_ENABLED` and `NRF_LOG_USES_UART` in `sdk-config.h`. Note that built in debugging has its own pin settings in `sdk-config.h` (not `custom_board.h`). Sadly it does not work with GCC (probably not enough memory on 16K QFAA nRF51 modules).

#### Flashing Bluepill board
![](https://i.imgur.com/sLyYM27.jpg)

#### Uploading firmware
![](https://i.imgur.com/Ikt8yZz.jpg)

#### Debugging firmware
![](https://i.imgur.com/KtkEpR9.jpg)

## References
* https://primalcortex.wordpress.com/2017/06/13/building-a-black-magic-debug-probe/
* https://habr.com/ru/post/406281/