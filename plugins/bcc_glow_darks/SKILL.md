---
name: mainfx-bcc-glow-darks
description: mainfx-bcc-glow-darks usage notes for the NinoCut MainFX suite.
---

# BCC+ Glow Darks

Use `com.themikudev.mainfx.bcc_glow_darks` for clean-room BCC+ Glow Darks bloom: dark regions below a luminance matte emit a lifted, blurred glow that is Screen-blended over the source.

- Core look: `matte_position` / `matte_range` define the inverted luminance ramp (pixels below Position - Range glow fully; default 50 ± 20%); `blur_x`, `blur_y` set softness (sigma = value/2 px); `blur_gang` = true forces Blur Y to follow Blur X (turn off for streaked dark halos).
- Strength: `amount` (0..400%, default 100). Presets: `dark_bloom`, `deep_shadow_halo`, `ember_darks`, `soft_fog`, `crushed_dark_glow`, `anamorphic_dark_streak`.
- Color Correct Group (`hue`, `saturation`, `brightness`, `contrast`, `gamma`, `temperature`, `cyan_magenta`, `red`, `green`, `blue`) grades the dark glow only: negative temperature warms, positive cools; positive gamma lightens.
- `view` = Matte (`matte_view` preset) shows the blurred darkness matte; `mix_with_original` (0..100, default 0) blends back the original; `gpu_rendering` is parity-only.
- Alpha is preserved. Emission (`0.3 + 0.7 * source`), blur and grading formulas are clean-room approximations, not pixel-identical to Continuum.
