## Firmware

You will need to consequently flash two files (order does not matter and you may flash softdevice just once because it will never change):

* `s130_nrf51_2.0.1_softdevice.hex` from the [Nordic site](https://www.nordicsemi.com/search?query=s130) or from [nRF5x SDK 12.3.0](http://developer.nordicsemi.com/nRF5_SDK/nRF5_SDK_v12.x.x/nRF5_SDK_12.3.0_d7731ad.zip)
* `nrf51822_xxac.hex` or simply the latest .hex file from the [download section](https://github.com/joric/bluetosis/releases)

## SWD Programmers

You may use either ST-Link V2 or BluePill-based DIY programmer (the latter is cheaper and more convenient)

### ST-Link V2

To flash nRF modules, connect ST-LINK/V2 to the module programming pins (SWCLK, SWDIO, GND, 3.3V - top to bottom, refer to [Mitosis PCB](https://camo.githubusercontent.com/d7fc1af030ad82c822a3c2ffb642460ff1092581/68747470733a2f2f692e696d6775722e636f6d2f5444787558667a2e6a7067)) and run this batch (windows 10):

```
@echo off
set path=C:\SDK\openocd-0.10.0-dev-00247-g73b676c\bin-x64;%path%
set file=%~dp0custom\iar\_build\nrf51822_xxac.hex
openocd -f interface/stlink-v2.cfg -f target/nrf51.cfg ^
-c init -c "reset halt" -c "flash write_image erase %file:\=/%" -c reset -c exit

```

### BluePill

This is basically an [$1.80](https://www.aliexpress.com/item//32583160323.html) STM32 board (STM32F103C8T6)
that you can use as an ST-Link V2 replacement.
Use [Demonstrator GUI](https://www.st.com/en/development-tools/flasher-stm32.html)
from ST-LINK and UART adapter (A9 - RX, A10 - TX),
to flash the programmer firmware (Blackmagic) first (select 128K device, offset 0x08002000, hit Flash).
Then update USB drivers with zadig, hook up Mitosis board via SWD (A5 - SWCLK, B14 - SWDIO)
and upload production firmware like this (considering COM5 is the first virtual port):

```
arm-none-eabi-gdb --quiet --batch -ex "target extended-remote \\.\COM5" ^
-ex "mon swdp_scan" -ex "att 1" –ex "load nrf51822_xxac.hex" –ex kill
```

## Software

### Windows
* [OpenOCD](http://www.freddiechopin.info/en/download/category/10-openocd-dev) - embedded debugger for Windows 10 ([openocd-0.10.0-dev-00247-g73b676c.7z](http://www.freddiechopin.info/en/download/category/10-openocd-dev?download=140%3Aopenocd-0.10.0-dev-00247-g73b676c))
* [WinAVR](https://sourceforge.net/projects/winavr) - firmware tools for AVR MCU ([WinAVR-20100110-install.exe](https://sourceforge.net/projects/winavr/files/WinAVR/20100110/WinAVR-20100110-install.exe/download))
* [Zadig](https://zadig.akeo.ie) - you will need to install libusb in order to run OpenOCD ([zadig-2.3.exe](https://zadig.akeo.ie/downloads/zadig-2.3.exe))