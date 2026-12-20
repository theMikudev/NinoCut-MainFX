---
name: mainfx-bcc-vignette
description: mainfx-bcc-vignette usage notes for the NinoCut MainFX suite.
---

# BCC+ Vignette

Use `com.themikudev.mainfx.bcc_vignette` to darken/color the edges into a background color with a circular-to-square superellipse shape, optional rotation, aspect, distortion, defocus and blend modes.

## Key parameters
- `view`: Output (default) or Shape (diagnostic matte: white = clear source center, black = full vignette; ignores color/opacity/mix).
- `color` (default #000000), `opacity` 0..100% (default 80).
- Shape: `position` vec2 (default [0.5,0.5]), `roundness` 0..100% (100 = circle, 0 = square), `size` 0..100% (default 55), `aspect_ratio` -100..100 (negative wider, positive taller), `rotation` -180..180°, `distortion` 0..100%, `distortion_size` 0..100%, `randomize` 0..100%.
- Softness/Defocus: `softness_x`/`softness_y` (default 35) with `softness_gang` (default on), `blur_x`/`blur_y` (default 10) with `blur_gang` (default on). Blur adds extra defocus ramp reach; Softness sets edge feather.
- `blend_mode`: Normal, Multiply, Screen, Overlay, Soft Light, Hard Light, Darken, Lighten, Add. `mix_with_original` 0..100%.
- `gpu_rendering` is a documented no-op for NinoCut WASM.

## Presets
`classic_film`, `soft_feather`, `rectangular_frame`, `oval_widescreen`, `warm_brown`, `off_center_spot`, `defocus_dream`, `distorted_grunge`, `shape_matte`.

## Notes
- Single pass, source-sized RGBA8, alpha preserved; opacity 0 or mix 100 early-outs in Output view.
- Superellipse shape, distortion noise, blend formulas and all undocumented defaults are clean-room choices (see README.md).
