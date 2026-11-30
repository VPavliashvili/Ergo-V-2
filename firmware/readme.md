# Ergo-V-2

Smaller and slightly refined version of [Ergo-V-1](https://github.com/VPavliashvili/Ergo-V-1), which on its part is derived from [Ergo-S-1](https://github.com/wizarddata/Ergo-S-1) from WizardKeyboards

![Ergo-V-2](../assets/assembled.jpg)

* 60 keys (30 per half) with Corne style thumb cluster
* Wired split keyboard based on qmk, halves are connected via TRRS (serial)
* Left half is master, so USB cable should always go into the left half

This directory is not a standalone firmware, copy it into your [qmk_firmware](https://github.com/qmk/qmk_firmware) clone as `keyboards/handwired/ergo_v_2`

    cp -r firmware <path to qmk_firmware>/keyboards/handwired/ergo_v_2

Make example for this keyboard (after setting up your build environment):

    make handwired/ergo_v_2:default

Flashing example for this keyboard:

    make handwired/ergo_v_2:default:flash

See the [build environment setup](https://docs.qmk.fm/#/getting_started_build_tools) and the [make instructions](https://docs.qmk.fm/#/getting_started_make_guide) for more information. Brand new to QMK? Start with our [Complete Newbs Guide](https://docs.qmk.fm/#/newbs).

## Bootloader

Enter the bootloader in 3 ways:

* **Bootmagic reset**: Hold down the key at (0,0) in the matrix and plug in the keyboard  
  On this keyboard (0,0) is the inner key of the top row, i.e. `5` on the left half
* **Physical reset button**: Briefly press the reset button on the case (or short RST and GND pins on the pro micro)
* **Keycode in layout**: Press the key mapped to `QK_BOOT` if it is available
