* Original Mitosis hardware and PCB repository: https://github.com/reversebias/mitosis-hardware
* Mitosis hardware, KiCad version: https://github.com/joric/mitosis-hardware/tree/joric_kicad

## Mitosis PCB

![Mitosis-PCB](https://i.imgur.com/TDxuXfz.jpg)

Unused pins:

* left pins: 11, 12, 20, 22, 25, LED pin 23
* right pins: 11, 12, 16, 18, 20, LED pin 17

Pins that may be used for side autodetection:

* left-only pins: 16 (L_S16), 18 (L_S22)
* right-only pins: 22 (R_S22), 25 (R_S16)

## Bill of Materials

* [ST-LINK/V2][stlink]: $2.54, had in stock (you can also use [$1.80](https://www.aliexpress.com/item//32583160323.html) STM32 board [instead](https://gojimmypi.blogspot.com/2017/07/BluePill-STM32F103-to-BlackMagic-Probe.html)).
* [YJ-14015][yj-ali]: nrf51822 modules, 3 pcs: $10.5 ($3.50 * 3), free shipping, need 2/3, so $7.
* [10 main PCB's][mitosis.zip] from [EasyEDA], $13.32 ($2 + $11.32 for trackable shipping), used 4/10, so $5.32.
* [3 receiver PCB's][receiver.zip] from [OshPark], $5.40, free shipping, used only 1/3, so $1.80.
* [Arduino Pro Micro](https://www.aliexpress.com/item/-/32648920631.html) from Aliexpress (price varies from $2.54 to $4), had in stock.
* [Si2302] mosfets: board survives reverse polarity for a while, you may just [short the pads](https://i.imgur.com/h1Mx8Yw.jpg).
* [ASMB-MTB1-0A3A2] from Aliexpress (or Cree CLVBA-FKA, or 3 single LEDs, very optional)
* [AMS1117]: 5v to 3v regulator, had in stock. You probably can use diodes for 2v drop.
* [1206 4.7k] resistor arrays, 2 pcs: had in stock (taken from an old motherboard).
* Switches and caps: most of you have more than you can handle.

### Total

* Keyboard: $12.32 ($7 + $5.32) and I got enough PCBs to build 3 and they can reuse receiver.
* Receiver: $7.84 ($3.50 + $1.80 + $2.54) firmware upgrade to ble and you wouldn't need it at all.

So, about $20 for a single keyboard.

## PCB Manufacturers

* https://oshpark.com - 3 purple receiver PCBs, $5.40, untracked, 21 days
* http://easyeda.com - 10 green PCBs for $2 + $11.32 shipping = $13.32, trackable, 10 days
* https://www.elecrow.com - 6 black PCBs for $4.90 + $6.42 shipping = $11.32, trackable, 36 days
* http://dirtypcbs.com - 10 black for $16.95 + $9.00 shipping = $25.95, untrackable, lost/refunded
* https://www.seeedstudio.com - 10 black PCBs for $4.90 + $16.50 shipping = $21.40 - untested
* https://jlcpcb.com - 10 black PCBs for $2 + $10.98 shipping = $12.98 - untested
* https://pcbs.io - $3.77 + free trackable shippling for 4 Pro Micro-sized PCBs - untested

## Mitosis clones

There are numerous Mitosis clones. Some of them use diode matrix, unsupported by this software.

* [Interphase](https://github.com/Durburz/interphase) (66 keys, diode matrix, voltage regulator, AAA battery) ([Reddit](https://redd.it/7ggeww))
* [Meiosis](https://redd.it/7uasay) (also [Telophase](https://redd.it/7ruihw), [Helicase](https://redd.it/7zfj19) and [Centromere](https://redd.it/8qkib4), no source files available) ([Site](https://southpawdesign.net))
* [Chimera](https://github.com/GlenPickle/Chimera) (also Chimera Ergo, Chimera Ortho, Chimera Ergo Mini and Chimera Ergo 42)
* [Kissboard](https://github.com/fhtagnn/kissboard) ([AdNW](http://adnw.de)-inspired layout, PCB's are not tested) ([Reddit](https://redd.it/8bauoz)) ([Album](https://imgur.com/a/A95FF))
* [Dichotomy](https://redd.it/7g54l8) (48-key Mitosis clone with digital encoders) ([Youtube](https://youtu.be/5jmmYbgtOgI)) ([Kickstarter](https://www.kickstarter.com/projects/1090732691/dichotomy-keyboard-and-mouse)) 
* [Trident](https://github.com/YCF/Trident) (Wireless Let's Split, module and battery placed between the switches) ([Reddit](https://redd.it/6um7eg)) ([Image](https://i.imgur.com/mCTgwu5.png))
* [Orthrus](https://github.com/bezmi/orthrus) (great 52-key Atreus/Mitosis crossover, KiCad project) ([Reddit](https://redd.it/8txry7)) 
* [Comet](https://github.com/satt99/comet46-hardware) (Comet46 - split 40% wireless keyboard) ([Gallery](https://imgur.com/a/vs1W5qB)) ([Firmware](https://github.com/satt99/comet46-firmware)) ([Reddit](https://redd.it/8ykwjj))
* [Redox Wireless](https://github.com/mattdibi/redox-keyboard/tree/master/redox-w) (Redox Wireless a.k.a. codename Ultron) ([Reddit](https://www.reddit.com/r/MechanicalKeyboards/comments/9jwg0u/redox_codename_ultron/))
* [Apoptosis](https://github.com/pseudoku/Apoptosis) (44-keys Mitosis clone with staggering stagger) ([Reddit](https://www.reddit.com/r/MechanicalKeyboards/comments/9y0xyo/a_small_oddball_family/)) ([Image](https://i.redd.it/uok64wt73zy11.jpg))
* [Jorian](https://github.com/joric/jorian) (44-key 16-column wireless split keyboard in a 100x100 mm PCB) ([Pictures](https://imgur.com/a/ox6qtGx))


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