---
name: mainfx-cc-color-offset
description: mainfx-cc-color-offset usage notes for the NinoCut MainFX suite.
---

# CC Color Offset

Use `com.themikudev.mainfx.cc_color_offset` for channel phase rotation effects. `red_phase`, `green_phase`, `blue_phase` are degrees (-720..720, periodic every 360): each straight channel becomes `s + 0.5*sin(radians(phase))`, so 0 = identity, 45 deg adds ~+0.354, 90 deg adds +0.5. `overflow` picks how out-of-range values are remapped: `Wrap` (fract), `Solarize` (triangular reflection) or `Polarize` (smooth sinusoidal reflection). Alpha is preserved. Presets: `warm_bias`, `cool_bias`, `solarize_shift`, `polarize_cycle`.
