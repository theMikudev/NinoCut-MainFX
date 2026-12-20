---
name: mainfx-rowbyte-separate-rgb
description: mainfx-rowbyte-separate-rgb usage notes for the NinoCut MainFX suite.
---

# Rowbyte Separate RGB

Use `com.themikudev.mainfx.rowbyte_separate_rgb` to move, scale, rotate, blur, fade and radially distort Red, Green and Blue channels independently.

- Per-channel controls (prefix `red_`, `green_`, `blue_`): `_offset` (vec2 px, clamped ±1024, positive right/down), `_scale` (1..400%, default 100), `_rotation` (-180..180 deg clockwise, default 0), `_blend_original` (0..100%, default 0), `_blur` (0..64 px, sigma=Blur/2, default 0), `_opacity` (0..100%, default 100), `_distort` (-100..100%, positive barrel / negative pincushion, default 0), `_distort_center` (vec2 0..1, default [0.5,0.5]).
- Identity = all offsets [0,0], scale 100, rotation 0, blend 0, blur 0, opacity 100, distort 0.
- Presets: `subtle_chromatic_aberration`, `prism_rotation`, `dreamy_channel_blur`, `lens_distortion_split`, `rgb_offset_pop`, `faded_green`, `zoom_and_rotate_channels`.
- Output: premultiplied RGBA8 source-sized; alpha is source alpha, edges clamp (no auto border growth). For classic RGB split use `subtle_chromatic_aberration` or animate `red_offset`/`blue_offset`; for prism looks combine `_rotation` and `_distort`.
- Fuel: single shader loop over 3 channels; 1 bilinear tap/channel at Blur 0, up to 5 bilinear taps/channel (cross kernel) with blur, max 15 taps/pixel, no passes. No CLI renders were run in this wave.
- Clean-room approximation of Rowbyte Separate RGB; defaults/ranges/formulas are explicit NinoCut definitions.
