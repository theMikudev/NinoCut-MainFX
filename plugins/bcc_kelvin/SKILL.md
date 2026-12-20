---
name: mainfx-bcc-kelvin
description: mainfx-bcc-kelvin usage notes for the NinoCut MainFX suite.
---

# BCC+ Kelvin

Use `com.themikudev.mainfx.bcc_kelvin` for standardized Kelvin color-temperature shifts (warm/cool) with optional graduated masking.

- Temperature is the difference between `destination_kelvin` and `source_kelvin` (both 1000..40000 K, defaults 6500/6500 = neutral). Destination higher than Source cools/blues the image; Destination lower warms/reddens it. Docs example: `source_kelvin` 3200 → `destination_kelvin` 6500 turns the image blue.
- Color Group: `opacity` (0..100, default 100), `preserve_highlights` (default on; protects luma 0.65..1.0), `exposure_compensation` (-4..4 stops, multiplier 2^EV). Presets: `neutral_6500`, `warm_3200`, `cool_9000`, `tungsten_to_daylight`, `daylight_to_tungsten`, `soft_warm_4800`, `half_mix_cool`.
- Grad Group is off while `grad_enable` is false. When enabled set `grad_size` (1..100), `grad_type`, `grad_angle`, corner-pin vectors (`upper_left`, `upper_right`, `lower_right`, `lower_left`) and `nd_brightness` (0..4 stops darkening via 2^-ND). Presets: `gradient_cool_top`, `gradient_warm_strip`, `corner_pin_warm`, `rotated_cool`.
- `mix_with_original` (0..100, default 0 = full effect) blends back to the original. `view` = Grad (`gradient_view` preset) shows a diagnostic neutral-to-adjusted-white horizontal ramp.
- `gpu_rendering` is parity-only. Alpha is preserved and RGB is processed unpremultiplied. Blackbody RGB uses a clean-room fit; results are not pixel-identical to Continuum.
