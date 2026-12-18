---
name: mainfx-bcc-black-and-white
description: mainfx-bcc-black-and-white usage notes for the NinoCut MainFX suite.
---

# BCC+ Black and White

Use `com.themikudev.mainfx.bcc_black_and_white` (BCC+ Black and White, clean-room remake) to convert color footage to monochrome with simulated photographic filters and basic tone controls.

- `filter` (enum, non-animatable): Normal, Red, Green, Blue, Yellow, Orange. Red darkens blues/greens and lifts reds; Green favors foliage; Blue favors sky/shadows; Yellow is a mild all-round landscape filter; Orange is a warmer portrait/landscape filter.
- `brightness` (-100..100, default 0): additive offset of brightness/200; positive brightens.
- `contrast` (-100..100, default 0): scales around mid-gray by 1 + contrast/100; -100 gives flat gray, +100 doubles contrast.
- `gamma` (-100..100, default 0): exponent 2^(-gamma/100); positive lightens midtones, negative darkens, endpoints stay fixed.
- `mix_with_original` (0..100, default 0): 0 = full monochrome effect, 100 = original color; animate it to fade the effect in/out.
- `gpu_rendering` (Default, 16 Bit Float, 32 Bit Float, Disabled): parity no-op in NinoCut.

Presets: `neutral_bw`, `red_filter`, `green_filter`, `blue_filter`, `yellow_filter`, `orange_filter`, `dark_high_contrast`, `half_mix`. Preserve alpha automatically (output stays premultiplied). No extra inputs are declared.
