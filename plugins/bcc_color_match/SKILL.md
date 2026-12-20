---
name: mainfx-bcc-color-match
description: mainfx-bcc-color-match usage notes for the NinoCut MainFX suite.
---

# BCC Color Match

Use `com.themikudev.mainfx.bcc_color_match` to balance luma and color between clips with three-zone Shadow/Midtone/Highlight matching.

- Zone controls: `highlight_source`/`midtone_source`/`shadow_source` and matching `*_target` colors (defaults #c8c8c8, #808080, #303030, equal in pairs so defaults are neutral). `highlight_level`/`midtone_level`/`shadow_level` (0..100, default 0) shift luma toward target luma; `highlight_color`/`midtone_color`/`shadow_color` (0..100, default 0) shift chroma toward target chroma.
- `master_level` and `master_color` (0..100, default 100) scale all Level and Color amounts. `highlight_midtone_bias` and `midtone_shadow_bias` (0..100, default 50) move the zone crossovers (0.42 + 0.50*bias/100 and 0.08 + 0.50*bias/100, minimum 0.06 gap).
- `quality`: `Faster` (linear zone ramps, default) or `Smoother` (smoothstep). `view`: `Normal` (default), `Highlight`, `Midtone`, `Shadow` (grayscale masks) or `HMS Colorized` (blue shadows, green midtones, red-orange highlights). Diagnostic views ignore mix.
- `mix_with_original` (0..100, default 0) blends matched result toward source in Normal view. With Level 100 and Color 100, a zone shifts by `Ct - Cs`.
- Presets: `neutral`, `warm_match`, `cool_match`, `brighten_luma`, `luma_only`, `color_only`, `highlight_boost`, `full_match`, `half_mix_match`, `hms_view`.
- Example: `--effect-preset warm_match` or `--effect-params '{"highlight_target":"#ffe4c8","midtone_target":"#c79a80","highlight_level":60,"midtone_level":50,"midtone_color":40,"quality":"Smoother"}'`.
- Alpha is preserved and RGB is processed unpremultiplied. No second-clip sampling or extra inputs: target colors are parameters. Closed-form per-pixel math, zero texture taps; clean-room approximation, not pixel-identical to Continuum.
