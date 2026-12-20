---
name: mainfx-bcc-streaks
description: BCC+ Streaks (bcc_streaks) usage notes for the NinoCut MainFX suite.
---

# BCC+ Streaks

Use `com.themikudev.mainfx.bcc_streaks` — Extracts highlight light through a soft luminance gate (Position, Range, optional matte input), softens it with Matte Blur, smears it horizontally and vertically with compact 5-tap normalized Gaussian profiles, tints by Color, scales by Brightness and blends the streaks onto the image with Add or Screen. View=Matte shows the highlight gate.

## Quick use

- Presets: `anamorphic_blue`, `star_filter`, `soft_window_streak`, `vertical_flare`, `hard_add_streaks`, `matte_preview`.
- Params: `view`, `blend`, `brightness`, `horizontal_streaks`, `vertical_streaks`, `color`, `matte_position`, `matte_range`, `matte_blur`, `gpu_rendering`.
- Extra input: `matte` (matte, optional).
- Output: `rgba8`, dimensions `same`, premultiplied RGBA; source alpha is preserved (transparent pixels return unchanged).

## Notes

- `view` = Output or Matte (highlight gate after Matte Blur, premultiplied gray).
- Streaks group: `blend` Add/Screen; `brightness` 0..4; `horizontal_streaks` / `vertical_streaks` are half-lengths in pixels (0..400, <0.5 disables that axis); `color` tints streak light.
- Matte group: `matte_position` (center of highlight ramp, 0..100), `matte_range` (ramp width, 0..100), `matte_blur` (5-tap cross matte blur radius = blur*0.5 px, 0 skips).
- Optional `matte` input (--effect-input matte=<image>) gates the highlight matte to bright matte areas.
- Presets: anamorphic_blue, star_filter, soft_window_streak, vertical_flare, hard_add_streaks, matte_preview.
- Clean-room approximation: 5-tap normalized Gaussian streak profiles per axis on a highlight light pass; thin point highlights may bead at very long lengths. `gpu_rendering` is compatibility-only.
