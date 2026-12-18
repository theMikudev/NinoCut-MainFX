---
name: mainfx-bcc-brightness-contrast
description: mainfx-bcc-brightness-contrast usage notes for the NinoCut MainFX suite.
---

# BCC Brightness Contrast

Use `com.themikudev.mainfx.bcc_brightness_contrast` for clean-room brightness/contrast grading with channel selection.

- `brightness` (-100..100, default 0): additive offset = brightness/100; positive brightens, negative darkens.
- `contrast` (-100..100, default 0): gain = 1 + contrast/100 around mid-gray 0.5 (-100 flattens to gray, +100 doubles).
- `channels`: RGB (default), Red, Green, Blue, Red and Green, Red and Blue, Green and Blue, or Difference (outputs |filtered - source| per channel).
- `mix_with_original` (0..100, default 0): 0 = filtered, 100 = original; animate for fades.
- `use_matte` (default false): when true, the optional matte input restricts the effect (white = full effect, black = original) as a Pixel Chooser stand-in.
- Alpha is preserved; RGB is processed straight and re-premultiplied. Cost: 1 source tap (+4 nearest matte taps when use_matte is on).
- Presets: brighten, darken, high_contrast, low_contrast, red_boost, cool_pop, difference_view, half_mix.
