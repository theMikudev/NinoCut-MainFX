---
name: mainfx-bcc-radial-tint
description: mainfx-bcc-radial-tint usage notes for the NinoCut MainFX suite.
---

# BCC+ Radial Tint

Clean-room remake of Boris FX Continuum 2027 BCC+ Radial Tint (BCC Grads and Tints).

- Tints the source with four quadrant colors (Color 1 top left, Color 2 top right, Color 3 bottom right, Color 4 bottom left) that graduate radially from `radial_position` with `radial_size`, `radial_rotation` and `radial_aspect`.
- `tint_mode`: Normal (default, color multiply), Tint (replaces hue/saturation, keeps luma), Hue (replaces hue only), Lighten (max with color), Darken (min with color).
- `spot_radius` / `spot_falloff_radius` / `spot_falloff` / `spot_invert` limit where color is added; the default radius 150% covers the full frame.
- `preserve_highlights` protects source luma above 0.75; `exposure_compensation` (100 = neutral) is a linear gain on the tinted result; `mix_with_original` blends back to source.
- `view` set to Gradient or Spot outputs opaque diagnostic mattes; use it to check gradient falloff and spot placement.
- Presets: `warm_cool` (default look), `golden_hour`, `cyber_duotone` (Tint mode), `hue_wash` (Hue mode), `spotlight`, `vignette_tint` (inverted spot), `gradient_preview`.
- Alpha is preserved in Output view; RGB math runs on straight color with Rec.709 luma. No extra inputs required.
