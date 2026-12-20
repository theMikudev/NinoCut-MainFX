---
name: mainfx-bcc-reframer
description: BCC Reframer (bcc_reframer) usage notes for the NinoCut MainFX suite.
---

# BCC Reframer

Use `com.themikudev.mainfx.bcc_reframer` — Reframes footage inside the same frame size: the foreground is cropped (Crop Source Width/Height), rotated (Interpret Source), pre/post scaled and positioned, rotated and feathered at its edges, with optional compact blur and drop shadow. Behind it, a background fill is generated from the source or an alternate background input using Scale, Stretch or Mirror source options, BG transforms (scale master/X/Y, position, rotate) and BG effects (blur, mosaic, tint, brightness, contrast). FG is composited over BG with preserved source alpha.

## Quick use

- Presets: `portrait_landscape_fill`, `vertical_mirror`, `stretch_blur_fill`, `rotate_fill_180`, `tilted_card`, `mosaic_bg`, `rotated_vertical`, `hd_to_uhd_detail`.
- Params: `source_options`, `crop_source_width`, `crop_source_height`, `interpret_source`, `fg_scale_master_pre`, `fg_position_pre`, `fg_scale_master`, `fg_position_post`, `fg_rotate_post`, `fg_blend_edges`, `fg_blur`, `fg_drop_shadow`, `bg_scale_master`, `bg_scale_x`, `bg_scale_y`, `bg_position`, `bg_rotate`, `bg_blur`, `bg_mosaic`, `bg_tint`, `bg_brightness`, `bg_contrast`, `gpu_rendering`.
- Extra input: `background` (background, optional).
- Output: `rgba8`, dimensions `same`, premultiplied RGBA; output alpha is the premultiplied composite of foreground and background alpha.

## Notes

- Core workflow: crop the foreground (`crop_source_width` / `crop_source_height`, 0..45 % per side, default 0), optionally rotate it (`interpret_source` 0/90/-90/180), scale/position it with `fg_scale_master_pre` + `fg_position_pre` + `fg_scale_master` + `fg_position_post` + `fg_rotate_post`, then soften with `fg_blend_edges`, `fg_blur`, `fg_drop_shadow`.
- Background Setup: `source_options` = Scale (frame mapping; zoom with BG Scale Master), Stretch (stretched cropped rect), Mirror (mirrored tiling of FG region). Optional input `background` (--effect-input background=<image>) replaces the clip used for the fill.
- Background Transforms/Effects: `bg_scale_master`, `bg_scale_x`, `bg_scale_y`, `bg_position` (vec2 frame fractions), `bg_rotate`; `bg_blur` (5-tap cross, radius blur*0.5 px), `bg_mosaic` (block px), `bg_tint` (multiplicative, default white), `bg_brightness` (-100..100 % → gain 2^(v/50)), `bg_contrast` (0..200 %, around 0.5).
- All-neutral defaults are an exact pass-through (neutral early-out); output size is always the same as the source.
- Presets: portrait_landscape_fill, vertical_mirror, stretch_blur_fill, rotate_fill_180, tilted_card, mosaic_bg, rotated_vertical, hd_to_uhd_detail.
- Clean-room approximation: bilinear resampling, same-dimension recomposition, 5-tap cross blurs, fixed-offset drop shadow; omitted vendor controls (Resampling Quality, FG Sharpen/Color Correction, BG Sharpen/Glow/Halftone, Corner Pin) are documented in README. `gpu_rendering` is compatibility-only.
