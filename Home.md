Welcome to the bluetosis wiki!

People usually read uploading instructions first:

* [Uploading](https://github.com/joric/bluetosis/wiki/Uploading)

You can also select articles from the sidebar.

## Disclaimer

Security is still limited to hardcoded 32-bit Gazell channel numbers (0x01020304 and 0x05060708, please change them in the code).
[BlueMicro_BLE](https://github.com/jpconstantineau/BlueMicro_BLE) firmware uses 128-bit UUID and BLEUart instead of Gazell, but it does not support nRF51822.

Mitosis firmware runs on nRF51822 QFAA modules (YJ-14015) that have 16KB of RAM and QFAC modules (Core51822)
that have 32KB of RAM. I write and debug on YJ-14015 so it probably will work with the other cheap modules as well.

Battery life was not really tested but the keyboard turns completely off after a few minutes of inactivity
and wakes up on hardware interrupt (any key) so it should be fine.

This firmware does NOT support QMK. See [nRF52 QMK fork](https://github.com/sekigon-gonnoc/qmk_firmware/tree/nrf52) for nRF52-based keyboards ([my nRF51 fork](https://github.com/joric/qmk_firmware/commits/nrf52) is still in progress).

## Default Layout (Mitosis-BT)

* Press <kbd>Adjust</kbd> + <kbd>←</kbd> <kbd>↓</kbd> <kbd>↑</kbd> <kbd>→</kbd> to switch between three Bluetooth devices and a receiver
* Press <kbd>Fn</kbd> + <kbd>Adjust</kbd> + <kbd>←</kbd> <kbd>↓</kbd> <kbd>↑</kbd> <kbd>→</kbd> to reset three corresponding Bluetooth devices or erase all bonds

[![](https://kle-render.herokuapp.com/api/3f5dd1c848bb9a7a723161ad5e0c8e39?6)](http://www.keyboard-layout-editor.com/#/gists/3f5dd1c848bb9a7a723161ad5e0c8e39)

## References

* [My fork of the Mitosis repository (bonus documentation included)](https://github.com/joric/mitosis/tree/devel)
* [Mitosis bluetooth firmware for SDK 11 (now deprecated)](https://github.com/joric/mitosis/tree/devel/mitosis-bluetooth)
* [Reddit thread about Bluetosis](https://redd.it/91s4pu)
* [Reddit thread about nRF5x QMK fork](https://redd.it/ava64y)

