**Bluetosis firmware does NOT use QMK and does NOT support QMK features.**

A separate QMK fork implementing nRF5x platform (GCC-only) is here (still in progress):

* https://github.com/joric/qmk_firmware/commits/nrf52

As soon as it runs on 16K QFAA nRF51 modules, Bluetosis will be deprecated.

QMK firwmare has massive incompatibility issues with ICCARM (IAR) that can't be fixed with preprocessor.
So it's either a fully-GCC setup (armgcc and maybe uVision Keil) or patching QMK
(changes are small but I don't know if they ever get merged to the upstream).
I've patched and compiled QMK for ICCARM but couldn't get correct keycodes so far.

### IAR incompatibility issues in QMK

* Excessive and unnecessary binary literals (e.g. `0b011` is C++14 only), should use hex or decimals
* GCC-specific switch case ranges (`case A ... Z`, ), should use `if` and `else`
* GCC-specific `__attribute__` keyword, e.g. `__attribute__ ((weak))`, should use `__WEAK` define
* Inplace initializations (`#define MACRO(...) ({static const macro_t __m[]; PROGMEM={__VA_ARGS__}; &__m[0]})`)

#### Patching QMK for IAR

* add `#ifdef __ICCARM__` for IAR-specific code
* add `__attribute__(x)=`  to the preprocessor directives, use `__weak` or whatever instead
* add dummy Atmel-specific variables and functions `PORTF`, `PORTD`, etc.

### QMK embedding guide

If you want to run TMK core on nRF51 you can try embedding it into your bluetooth firmware.

* add `QMK_KEYBOARD_H="your_hardware_name.h"` to the preprocessor directives
* add `#include "keyboard.h"`, add QMK paths (quantum/, tmk_core/common/, etc.)
* implement `timer_read32()` if it's incompatible (e.g. use `app_timer_cnt_get` for nrf5x)
* implement `matrix_row_t matrix_get_row(uint8_t row)` callback (just read from array)
* implement host driver callbacks, add `host_set_driver(&driver)` to the init sequence
* add `keyboard_task()` to the main loop

See this GCC-only TMK core-based project for example (all API calls are precisely the same):

* https://github.com/Lotlab/nrf51822-keyboard