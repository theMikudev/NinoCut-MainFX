---
name: mainfx-strobe-light
description: mainfx-strobe-light usage notes for the NinoCut MainFX suite.
---

# Strobe Light

Use `com.themikudev.mainfx.strobe_light` for flashes, blinking and stutter effects. Schedule = `mod(time, strobe_period) < strobe_duration` gated by per-frame `hash3(frame+0.5, random_seed*0.731+2.17, 5.31) < random_strobe_probability`. `strobe` = Makes Layer Transparent or Operates On Color Only; color-only uses `strobe_operator` (Copy, Add, Subtract, Multiply, Screen, Lighten, Darken, Difference, Overlay, Hard Light, Soft Light, Color Dodge, Color Burn, Exclusion) with `strobe_color`. `blend_with_original` 0..100% mixes original on top. Presets: white_flash, transparent_blink, random_invert, red_screen_pulse, teal_copy_accent.
