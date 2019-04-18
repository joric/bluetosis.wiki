Bluetosis uses proprietary Gazell protocol as a second channel, for backward compatiblity. There are a few split keyboards that successfully run Bluetooth HID and Bluetooth UART service concurrently. Most of them use Adafruit nRF52 library and simple sketches written and compiled in Arduino IDE.

## Arduino nRF5

There is [Arduino-nRF5 by Sandeep Mistry] that supports nRF51.
You could use [arduino-BLEPeripheral] library for sketches.
Works fine with BLE400 board ([Arduino IDE setup](https://i.imgur.com/8dfPZFm.jpg), [wiring](https://i.imgur.com/A9QIN2j.jpg)).
Sadly this library has [multiple issues](https://github.com/sandeepmistry/arduino-BLEPeripheral/issues/160) with Windows 10.

[Arduino-nRF5 by Sandeep Mistry]: https://github.com/sandeepmistry/arduino-nRF5
[arduino-BLEPeripheral]: https://github.com/sandeepmistry/arduino-BLEPeripheral

## Arduino nRF52

Note that Arduino nRF52 builds (usually based on [Bluefruit nRF52](https://www.adafruit.com/product/3406) boards)
are NOT compatible with the Mitosis keyboard (softdevice s132 and all the software is nRF52-only, Mitosis is nRF51-based).

* [Curves - my bluetooth split](https://redd.it/86asf6) by [/u/JKPro777](http://reddit.com/u/JKPro777)
* [Split Bluetooth Keyboard](https://redd.it/7fdrdz) by [/u/wezfurlong](https://www.reddit.com/u/wezfurlong) ([gist](https://gist.github.com/wez/b30683a4dfa329b86b9e0a2811a8c593))

## BlueMicro

This is a drop-in Pro Micro replacement that is compatible with Arduino nRF52 boards (it's NOT compatible with nRF51).
BlueMicro is open source, official repositories are [BlueMicro_BLE] (firmware) and [NRF52-Board] (hardware).

* [Iris gets the BLE treatment](https://redd.it/8rtvi7) by [/u/jpconstantineau](http://reddit.com/u/jpconstantineau)
* [Ergotravel 2](https://redd.it/8i2twe) by [/u/jpconstantineau](http://reddit.com/u/jpconstantineau)

[BlueMicro_BLE]: https://github.com/jpconstantineau/BlueMicro_BLE 
[NRF52-Board]: https://github.com/jpconstantineau/NRF52-Board

## nRFMicro

There is also nRF52840-based dual-mode board in development (nRF52840 provides hardware USB support). It's supposed to work either with an unmodified Adafruit bootloader and nRF5x QMK fork (QMK fork also could work with nRF51-based boards but it's very experimental).

* https://github.com/joric/nrfmicro
* https://github.com/joric/qmk_firmware/tree/nrf52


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