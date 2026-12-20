---
name: mainfx-bcc-relight
description: BCC+ ReLight (bcc_relight) usage notes for the NinoCut MainFX suite.
---

# BCC+ ReLight

Use `com.themikudev.mainfx.bcc_relight` — Adds a new light to a scene where none existed. A shaped light source (Position, Scale, Rotate, Aspect, Radius, Falloff Radius, Falloff, Invert, Opacity) is blended with a matte extracted from source color values (Extract On, Position, Range, Blur), optionally displaced by the source luminance gradient to fake light wrapping, softened by Blur, tinted by a Gel preset and Color, scaled by Brightness and combined with the image via Add, Screen or Subtract. Views: Output, Matte (light distribution) and Light (colored light).

## Quick use

- Presets: `soft_window`, `sunset_wrap`, `neon_kicker`, `moon_fill`, `hard_spot`, `subtract_shadow`, `invert_flare`, `light_view`.
- Params: `view`, `light_blend`, `brightness`, `displacement`, `blur`, `gels`, `color`, `ls_blend`, `opacity`, `aspect`, `radius`, `falloff_radius`, `falloff`, `invert`, `position`, `scale`, `rotate`, `matte_extract`, `matte_position`, `matte_range`, `matte_blur`, `gpu_rendering`.
- Output: `rgba8`, dimensions `same`, premultiplied RGBA; source alpha is preserved in Output, Matte and Light views.

## Notes

- Views: `view` = Output / Matte (light distribution, premultiplied gray) / Light (colored light premultiplied by source alpha).
- Light Group: `light_blend` Add/Screen/Subtract; `brightness` 0..4; `displacement` 0..100 (gradient light wrap, 36 px max, 0 skips taps); `blur` 0..100 (5-tap cross, radius blur*0.5 px); `gels` (None/Warm/Cool/Tungsten/Daylight/Moonlight/Red/Green/Blue/Magenta/Cyan); `color`.
- Light Source Group: `ls_blend` (Shape Only/Add/Subtract/Multiply/Screen/Difference/Darken/Lighten), `opacity` 0..100, `aspect` 0.1..10, `radius` 0..200, `falloff_radius` 0..200, `falloff` 0..100, `invert`. Transform: `position` vec2 (frame fractions), `scale` vec2, `rotate` degrees.
- Matte Group: `matte_extract` (Luminance/Hue/Saturation/Average/Red/Green/Blue/Cyan/Magenta/Yellow), `matte_position` 0..100, `matte_range` 0..100 (full-band half-width; default 50/100 = matte 1 everywhere), `matte_blur` 0..100 (band-edge widening approximation, 0 taps).
- Presets: soft_window, sunset_wrap, neon_kicker, moon_fill, hard_spot, subtract_shadow, invert_flare, light_view.
- Clean-room approximation: analytic ellipse light + 5-tap cross blur + gradient displacement; Crop/Corner Pin/Shear/Anchor/Filter menu and extra View sub-modes are omitted; `gpu_rendering` is compatibility-only.
