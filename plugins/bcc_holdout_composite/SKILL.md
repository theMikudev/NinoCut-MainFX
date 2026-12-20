---
name: mainfx-bcc-holdout-composite
description: mainfx-bcc-holdout-composite usage notes for the NinoCut MainFX suite.
---

# BCC+ Holdout Composite

Use `com.themikudev.mainfx.bcc_holdout_composite` (clean-room BCC+ Holdout Composite) to composite alpha-less fire/smoke/explosion footage: build a luminance matte, hold out the background with a color, then blend Add/Screen/Lighten.

- **Input:** `background` (role background, optional, RGBA8 premultiplied). Supply `--effect-input background=bg.png`; missing background = transparent black (holdout appears over black).
- **Effect controls:** `view` (Output, Foreground, Background, Holdout, Matte), `blend` (Add default, Screen, Lighten), `level` 0..200% (default 100, scales foreground RGB+alpha), `foreground_black_clip` 0..100% (default 0, clips foreground luma and rescales).
- **Matte Group:** `black_clip` 0..100%, `white_clip` 0..100% (default 0): matte `m = clamp((lum - bl)/(1 - bl - wh), 0, 1)`, `lum` = Rec.709 luma of premultiplied foreground.
- **Holdout Group:** `holdout_color` (#000000), `holdout_opacity` 0..100% (100), `mix_with_original` 0..100% (0). Holdout: `held = bg*(1 - m*opacity) + color*m*opacity`, alpha `bg_a*(1 - m*opacity) + m*opacity`.
- **Blend:** Add `clamp(fg+held)`, Screen `1-(1-fg)(1-held)`, Lighten `max(fg,held)`, applied to premultiplied RGB and alpha; then mix with original.
- **Presets:** fire_add, smoke_screen, spark_lighten, hard_matte, soft_holdout_red, holdout_only_view, matte_view, half_mix, dim_screen_clip.
- **Clean-room limits:** vendor page lists controls without formulas/defaults; defaults above are NinoCut choices. GPU Rendering, host layer pickers and PixelChooser omitted.
- **Fuel:** single pass, zero loops, at most 8 taps/pixel (4 background + 4 source); early-out views. Output rgba8, same dimensions.
