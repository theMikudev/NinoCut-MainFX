---
name: mainfx-bcc-florescent
description: mainfx-bcc-florescent usage notes for the NinoCut MainFX suite.
---

# BCC+ Florescent

Use `com.themikudev.mainfx.bcc_florescent` (official docs spelling: BCC+ Fluorescent) to remove the green cast of fluorescent lighting.

- `temperature` (default 0, range -100..100) raises red and blue channel gain together as it increases (gain = 1 + 0.45*T/100; up to 1.45x at +100) while green stays unchanged. Negative values lower red/blue for a creative green cast.
- `mix_with_original` (0..100, default 0 = full correction) blends back to the original source. Presets: `mild_correction`, `office_fluorescent`, `strong_green_cast`, `max_correction`, `half_mix`, `subtle_correction`, `creative_green_cast`.
- Neutral early-out at Temperature 0 or Mix 100. `gpu_rendering` is parity-only. Alpha is preserved and RGB is processed unpremultiplied. The gain curve is a clean-room approximation, not pixel-identical to Continuum.
