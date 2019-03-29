Neither nRF51822 nor ST-Link V2 have SWO pin for printf
([there is no tracing hardware in the nRF51 series](https://devzone.nordicsemi.com/f/nordic-q-a/1875/nrf51822---debug-output-via-j-link-swo)),
so you have to use UART. You only need ONE pin to print messages via UART (e.g. using Arduino IDE Serial Monitor).

## IAR

There is a built in `NRF_LOG` in Nordic SDK. In IAR you can try using `NRF_LOG_ENABLED`
and `NRF_LOG_USES_UART` in `sdk-config.h`. Note that built in debugging has its own pin settings in `sdk-config.h`
(not the ones that are in the `custom_board.h`).

## GCC

Note that built in `NRF_LOG` does not work with GCC (probably no memory on nRF51). I had to write a small drop-in replacement that initializes and runs local UART. It will redirect printf output to a given TX pin but you will be unable to see system messages.

There are no free broken out pins on the Mitosis so I've used pin 19 (bottom right key) as TX_PIN_NUMBER
and it worked.

Hook up a single UART RX pin at 115200 baud ([currently pin 21, key S15 or S23](https://i.imgur.com/apx8W8W.png)).
You will also need common GND and VCC to make it work. It doesn't really interfere much with the keyboard matrix so you can use any pin you want, just don't use the same pin for TX and RX to avoid feedback.

## Blackmagic

You can also use [Blackmagic] probe for debugging. It is actually the best because it has a built in UART ([pin A3][pinout-bmp]) on the second virtual COM port so you won't need another USB.
I personally use [Bluepill] board with Blackmagic firmware as a programmer and a debugger and Putty with enabled local echo as a serial monitor.

Flashing Bluepill board | Uploading firmware | Debugging firmware
-|-|-
![](https://i.imgur.com/sLyYM27.jpg)|![](https://i.imgur.com/Ikt8yZz.jpg)|![](https://i.imgur.com/KtkEpR9.jpg)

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
