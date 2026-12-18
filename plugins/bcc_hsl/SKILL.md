---
name: mainfx-bcc-hsl
description: mainfx-bcc-hsl usage notes for the NinoCut MainFX suite.
---

# BCC HSL

Clean-room NinoCut remake of Boris FX Continuum "BCC HSL" (effect id `com.themikudev.mainfx.bcc_hsl`, category BCC Color and Tone).

- Adjust hue around the color wheel with `hue` (float degrees, -180..180) plus `hue_fine` (integer degrees, -180..180); total shift = hue + hue_fine.
- `saturation` (0..200%, default 100) scales color intensity: 0 = grayscale, 100 = unchanged, 200 = maximum saturation.
- `lightness` (-100..100%, default 0) pushes the working-space lightness/brightness toward white (+) or black (-).
- `color_space` picks the working model: HSL (default), Legacy (= HSL), HSV, HSI, HSP or HSLuma.
- `mix` (0..100%, default 100) blends the original source back in (Mix with Original).
- Presets: `vivid`, `desaturate_50`, `monochrome`, `warm_cycle`, `cool_shift`, `hsv_boost`, `hsi_lift`, `luma_darken`.
- Example: `--effect-preset vivid` or `--effect-params '{"color_space":"HSV","hue":20,"saturation":130,"lightness":5}'`.
- Alpha is preserved unchanged; RGB is processed straight and re-premultiplied. Per-pixel closed-form, no extra inputs.
