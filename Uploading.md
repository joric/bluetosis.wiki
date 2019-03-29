You will need to consequently flash 2 files, softdevice and firmware (order does not matter):

* `s130_nrf51_2.0.1_softdevice.hex` from the [Nordic site](https://www.nordicsemi.com/search?query=s130) or from [nRF5x SDK 12.3.0](http://developer.nordicsemi.com/nRF5_SDK/nRF5_SDK_v12.x.x/nRF5_SDK_12.3.0_d7731ad.zip)
* `nrf51822_xxac.hex`, the latest .hex file from the [releases section](https://github.com/joric/bluetosis/releases)

It's enough to flash softdevice just once (it never changes and adresses do not overlap).

## SWD Programmers

You may use either ST-Link V2 or BluePill-based DIY programmer (the latter is cheaper and more convenient)

### ST-Link V2

You will need the following software:

* [OpenOCD](http://www.freddiechopin.info/en/download/category/10-openocd-dev) - embedded debugger for Windows 10 ([openocd-0.10.0-dev-00247-g73b676c.7z](http://www.freddiechopin.info/en/download/category/10-openocd-dev?download=140%3Aopenocd-0.10.0-dev-00247-g73b676c))
* [Zadig](https://zadig.akeo.ie) - you will need to install libusb in order to run OpenOCD ([zadig-2.3.exe](https://zadig.akeo.ie/downloads/zadig-2.3.exe))

To flash nRF modules, connect ST-LINK/V2 to the module programming pins (SWCLK, SWDIO, GND, 3.3V - top to bottom, refer to [Mitosis PCB](https://camo.githubusercontent.com/d7fc1af030ad82c822a3c2ffb642460ff1092581/68747470733a2f2f692e696d6775722e636f6d2f5444787558667a2e6a7067)) and run this batch (windows 10):

```
@echo off
set path=C:\SDK\openocd-0.10.0-dev-00247-g73b676c\bin-x64;%path%
set file=%~dp0custom\iar\_build\nrf51822_xxac.hex
openocd -f interface/stlink-v2.cfg -f target/nrf51.cfg -c init ^
-c "reset halt" -c "flash write_image erase %file:\=/%" -c reset -c exit

```

### BluePill (Preferred)

Use it if you want to cut expenses and get an advanced programmer. This is basically an [$1.80](https://www.aliexpress.com/item//32583160323.html) STM32 board (STM32F103C8T6)
that you can use as an ST-Link V2 replacement. It conveniently creates two virtual ports via USB (GDB and UART for debugging) no OpenOCD needed.

You will need the following software:

* [STM32 Flash loader demonstrator](https://www.st.com/en/development-tools/flasher-stm32.html) (stock STM32 firmware flasher)
* [Blackmagic](https://github.com/blacksphere/blackmagic) firmware (namely `blackmagic.bin`, built with `make PROBE_HOST=stlink`)
* [arm-none-eabi-gdb](https://developer.arm.com/tools-and-software/open-source-software/gnu-toolchain/gnu-rm/downloads) (I use one from the gnu-rm toolchain)

To flash the STM32 board, you will need an UART adapter. Set jumpers to bootloader mode (BOOT0 jumper=1, BOOT1 jumper=0), hook up UART adapter (A9 - RX, A10 - TX), open `blackmagic.bin` in Demonstrator GUI, force select 128K device, offset 0x08002000, hit Flash, unplug UART adapter, set jumpers back, plug in USB and update USB drivers with libusb from Zadig.

To flash nRF module, hook it up to the STM32 board (A5 - SWCLK, B14 - SWDIO, GND - GND, 3.3V - VCC) and run this batch (considering COM5 is the first virtual port):

```
arm-none-eabi-gdb --quiet --batch -ex "target extended-remote \\.\COM5" ^
-ex "mon swdp_scan" -ex "att 1" –ex "load nrf51822_xxac.hex" –ex kill
```