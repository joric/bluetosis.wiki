## Software

* [nRF5 SDK] - nRF51/52 toolchain (this version uses [SDK 12.3.0](http://developer.nordicsemi.com/nRF5_SDK/nRF5_SDK_v12.x.x/nRF5_SDK_12.3.0_d7731ad.zip))
* [IAR] - IDE that includes a C/C++ compiler (IAR 8.30 for ARM)
* [OpenOCD] - embedded debugger for Windows 10 ([openocd-0.10.0-dev-00247-g73b676c.7z])
* [WinAVR] - firmware tools for AVR MCU ([WinAVR-20100110-install.exe])
* [Zadig] - you will need to install libusb in order to run OpenOCD ([zadig-2.3.exe])

[Blackmagic]: https://github.com/blacksphere/blackmagic
[Bluepill]: https://www.aliexpress.com/item//32583160323.html
[mitosis-bt.hex]: https://raw.githubusercontent.com/joric/mitosis/devel/precompiled/mitosis-bt.hex
[ST-LINK/V2]: http://www.ebay.com/itm/331803020521
[OpenOCD]: http://www.freddiechopin.info/en/download/category/10-openocd-dev
[YJ-14015]: https://www.ebay.com/itm/282575577879
[Blackmagic]: https://gojimmypi.blogspot.com/2017/07/BluePill-STM32F103-to-BlackMagic-Probe.html
[nRF5 SDK 11]: https://developer.nordicsemi.com/nRF5_SDK/nRF5_SDK_v11.x.x/nRF5_SDK_11.0.0_89a8197.zip
[pinout]: https://i.imgur.com/apx8W8W.png
[RAM]: https://devzone.nordicsemi.com/b/blog/posts/rom-and-ram-management
[EasyEDA]: https://easyeda.com
[OshPark]: https://oshpark.com
[ASMB-MTB1-0A3A2]: https://www.aliexpress.com/item/-/32809898075.html
[Si2302]: https://www.aliexpress.com/item/-/32883659198.html
[mitosis.zip]: https://github.com/reversebias/mitosis-hardware/blob/master/gerbers/mitosis.zip
[receiver.zip]: https://github.com/reversebias/mitosis-hardware/blob/master/gerbers/receiver.zip
[stlink]: http://www.ebay.com/itm/331803020521
[yj-ali]: https://www.aliexpress.com/item/-/32832872640.html
[yj-ebay]: https://www.ebay.com/itm/282575577879
[IAR]: https://www.iar.com
[NRF5 SDK]: https://developer.nordicsemi.com/nRF5_SDK
[OpenOCD]: http://www.freddiechopin.info/en/download/category/10-openocd-dev
[WinAVR]: https://sourceforge.net/projects/winavr
[Zadig]: https://zadig.akeo.ie
[nRF5_SDK_11.0.0_89a8197.zip]: https://developer.nordicsemi.com/nRF5_SDK/nRF5_SDK_v11.x.x/nRF5_SDK_11.0.0_89a8197.zip
[openocd-0.10.0-dev-00247-g73b676c.7z]: http://www.freddiechopin.info/en/download/category/10-openocd-dev?download=140%3Aopenocd-0.10.0-dev-00247-g73b676c
[WinAVR-20100110-install.exe]: https://sourceforge.net/projects/winavr/files/WinAVR/20100110/WinAVR-20100110-install.exe/download
[zadig-2.3.exe]: https://zadig.akeo.ie/downloads/zadig-2.3.exe
[AMS1117]: https://www.aliexpress.com/item/-/32826077143.html
[1206 4.7k]: https://www.aliexpress.com/item/-/32853745131.html
[pinout-bmp]: https://i.imgur.com/KtkEpR9.jpg

## Uploading

You may use either ST-Link V2 or BluePill-based DIY programmer (the latter is cheaper and more convenient)

### ST-Link V2

To flash nRF modules, connect ST-LINK/V2 to the module programming pins (SWCLK, SWDIO, GND, 3.3V - top to bottom) and run this batch (windows 10):

```
@echo off
set path=C:\SDK\openocd-0.10.0-dev-00247-g73b676c\bin-x64;%path%
set file=%~dp0custom\iar\_build\nrf51822_xxac.hex
openocd -f interface/stlink-v2.cfg -f target/nrf51.cfg ^
-c init -c "reset halt" -c "flash write_image erase %file:\=/%" -c reset -c exit

```

### BluePill

This is basically an [$1.80][Bluepill] STM32 board (STM32F103C8T6)
that you can use as an ST-Link V2 replacement.
Use [Demonstrator GUI](https://www.st.com/en/development-tools/flasher-stm32.html) from ST-LINK and UART adapter (A9-RX, A10-TX),
to flash the programmer firmware ([Blackmagic]) first (select 128K device, offset 0x08002000, hit Flash).
Then update USB drivers with [zadig](https://zadig.akeo.ie/), hook up Mitosis board via SWD (A5 - SWCLK, B14 - SWDIO)
and upload production firmware like this (considering COM5 is the first virtual port):

```
arm-none-eabi-gdb --quiet --batch -ex "target extended-remote \\.\COM5" ^
-ex "mon swdp_scan" -ex "att 1" –ex "load nrf51822_xxac.hex" –ex kill
```

## Debugging

There is a built in `NRF_LOG` in Nordic SDK but it doesn't work with GCC (probably no memory).
I had to write a small drop-in replacement. In IAR you can try using `NRF_LOG_ENABLED`
and `NRF_LOG_USES_UART` in `sdk-config.h`.
Note that built in debugging has its own pin settings in `sdk-config.h`
(not the ones that are in the `custom_board.h`).

Neither nRF51822 nor ST-Link V2 have SWO pin for printf
([there is no tracing hardware in the nRF51 series](https://devzone.nordicsemi.com/f/nordic-q-a/1875/nrf51822---debug-output-via-j-link-swo)),
so I had to use UART. You only need ONE pin to print messages via UART (e.g. using Arduino IDE Serial Monitor).
There are no free broken out pins on the Mitosis so I've used pin 19 (bottom right key) as TX_PIN_NUMBER
and it worked.

Hook up a single UART RX pin at 115200 baud ([currently pin 21, key S15 or S23](https://i.imgur.com/apx8W8W.png)).
You will also need common GND and VCC to make it work. It doesn't really interfere much with the keyboard matrix so you can use any pin you want,
just don't use the same pin for TX and RX to avoid feedback.

You can also use [Blackmagic] probe for debugging. It is actually the best because it has a built in UART ([pin A3][pinout-bmp])
on the second virtual COM port so you won't need another USB.
I personally use [Bluepill] board with Blackmagic firmware as a programmer and a debugger and Putty with enabled local echo
as a serial monitor.

Flashing Bluepill board | Uploading firmware | Debugging firmware
-|-|-
![](https://i.imgur.com/sLyYM27.jpg)|![](https://i.imgur.com/Ikt8yZz.jpg)|![](https://i.imgur.com/KtkEpR9.jpg)