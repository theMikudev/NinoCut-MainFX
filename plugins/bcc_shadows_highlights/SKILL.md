---
name: mainfx-bcc-shadows-highlights
description: mainfx-bcc-shadows-highlights usage notes for the NinoCut MainFX suite.
---

# BCC+ Shadows/Highlights

Effect id `com.themikudev.mainfx.bcc_shadows_highlights`. Use to recover backlit shadow detail and tame washed-out highlights without flattening the whole image.

- `view`: Output, Shadows (grayscale shadow mask) or Highlights (grayscale highlight mask) - static enum useful for tuning Position/Range.
- Shadows group: `shadows` (lift 0..100%), `shadows_position` (default 25%), `shadows_range` (default 50%).
- Highlights group: `highlights` (darken 0..100%), `highlights_position` (default 75%), `highlights_range` (default 50%).
- `mix_with_original` 0..100% (0 = filtered, 100 = original).
- Optional `matte` input with `use_matte` (white = effect, black = original); applies to Output view only.
- `gpu_rendering` is a compatibility enum with no effect on f32 output.
- Presets: `neutral`, `backlight_rescue`, `tame_highlights`, `soft_contrast`, `gentle_lift`, `high_key_glow`, `protect_ends`, `shadow_mask_view`, `highlight_mask_view`.
- Animate `shadows`, `highlights`, positions/ranges or `mix_with_original` with keyframes. Single pass, no texture taps, gamma work early-outs at identity; clean-room gamma/mask formulas are in README.md.
