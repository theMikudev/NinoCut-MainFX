---
name: mainfx-bcc-depth-of-field
description: mainfx-bcc-depth-of-field usage notes for the NinoCut MainFX suite.
---

# BCC+ Depth of Field

Use `com.themikudev.mainfx.bcc_depth_of_field` to blur only part of an image with depth-of-field defocus driven by a luminance matte band, a gradient ramp or an optional depth image.

## Key parameters
- `view`: Output (default) or Depth (grayscale depth map, white = defocused).
- `depth_source`: Matte (default; luminance band), Grad (gradient), Input (optional `depth` image input, falls back to source luminance).
- Matte Group: `matte_position` 0..100% (default 50), `matte_range` 0..100% (default 50; higher = more values in the band), `matte_blur` 0..100% (default 10), `matte_invert` (default false).
- Grad Group: `grad_enable` (default true; off = whole frame defocused), `grad_type` (Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip), `grad_size` 0..100% (default 50), `grad_angle` -180..180 deg.
- Effect controls: `blur_x`, `blur_y` 0..100 px (default 25) with `blur_gang` (default on). Defocus = 5-tap separable Gaussian (taps at -2..+2 sigma, nearest samples).
- `gpu_rendering`: documented no-op for NinoCut WASM.

## Optional input
- `depth` (role matte, not required): depth map used when `depth_source` = Input (nearest, rescaled to source size).

## Presets
`portrait_shallow`, `soft_background`, `gradient_tilt`, `anamorphic_bokeh`, `strip_defocus`, `deep_focus`, `depth_map_view`.

## Notes
- 3 passes total (2 blur passes + final shader), 5 nearest taps per pass, alpha preserved, RGBA8 source-sized output.
- Early-outs: copy in each blur pass when its sigma <= 0.25 px or both axes are 0; identity in Output view when both axes <= 0.25 px or depth weight <= 0.0001.
- All defaults, matte-band window, strip gradient math and sigma-spread kernel are clean-room approximations (see README.md).
