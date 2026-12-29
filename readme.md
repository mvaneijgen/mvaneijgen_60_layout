# Handwired 60% keyboard

![My 68-key keyboard with grey front-printed keycaps, a red Escape key and dedicated arrows](images/mvaneijgen-60.webp)

I kept the full number row and dedicated arrows on this 68-key board. The four keys down the right edge control mute, play/pause, volume up and volume down.

[Build notes and photo](https://mvaneijgen.nl/keyboard/?board=sixty) · [QMK keymap](keymaps/default/keymap.c) · [Switch matrix](mvaneijgen_60_layout.h)

## Using the keymap

- Tap **F** to type `f`, or hold it for Shift. **J** works the same way on the right hand.
- Hold the key to the left of the spacebar for numbers and symbols. Hold the key to the right for navigation and media controls.
- Hold **Esc** and tap **Tab** to toggle gaming mode. This lets you hold movement keys like **A** and **D** without triggering home row modifiers.

## Building the firmware

The board uses a Pro Micro (ATmega32U4) and a 5 × 15 switch matrix.

This firmware uses legacy QMK headers and keycodes. With a compatible [QMK environment](https://docs.qmk.fm/newbs_getting_started), place this repository in `keyboards/mvaneijgen_60_layout` and run the [build command](https://docs.qmk.fm/getting_started_make_guide) from the QMK root directory.

```sh
make mvaneijgen_60_layout:default
```

Maintained by [Mitchel van Eijgen](https://github.com/mvaneijgen).
