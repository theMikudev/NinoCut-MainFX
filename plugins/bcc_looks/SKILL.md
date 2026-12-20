---
name: mainfx-bcc-looks
description: BCC+ Looks (bcc_looks) usage notes for the NinoCut MainFX suite.
---

# BCC+ Looks

Use `com.themikudev.mainfx.bcc_looks` — Applies a clean-room look profile (saturation, S-curve contrast, gamma, lift, RGB cast) followed by optional B&W, source sharpen, highlight diffusion (separable 5-tap blur), flat filter color, graduated multi-stop gradient and a full color-correct stage, with View modes Output, Diffusion Matte and Grad. Optional matte input gates strength; alpha is preserved.

## Quick use

- Presets: `warm_portrait`, `cool_cinema`, `vintage_fade`, `golden_hour`, `noir_diffusion`, `tropical_punch`, `cross_process`.
- Params: `view`, `amount`, `look`, `black_and_white`, `filter_color`, `filter_opacity`, `grad`, `gradient_opacity`, `gradient_angle`, `gradient_position`, `gradient_width`, `diffusion_blend`, `diffusion_amount`, `diffusion_blur`, `diffusion_color`, `diffusion_position`, `diffusion_range`, `sharpen_amount`, `sharpen_radius`, `sharpen_threshold`, `hue`, `saturation`, `brightness`, `contrast`, `gamma`, `temperature`, `cyan_magenta`, `cc_red`, `cc_green`, `cc_blue`, `mix_with_original`, `gpu_rendering`.
- Input: `matte` (matte, optional).
- Output: `rgba8`, dimensions `same`, premultiplied RGBA; alpha is preserved.

## Notes

- Start from a preset: `warm_portrait`, `cool_cinema`, `vintage_fade`, `golden_hour`, `noir_diffusion`, `tropical_punch`, `cross_process`, or set `look` (Neutral, Warm Portrait, Cool Cinema, Vintage Fade, Golden Hour, Moonlight, Tropical Punch, Noir, Cross Process) directly.
- `amount` (0..100) scales the whole Output treatment; optional `matte` input (--effect-input matte=<image>) multiplies Amount for localized looks. `mix_with_original` blends back to source; alpha is preserved.
- Diffusion: `diffusion_blend` Add | Normal | Screen, `diffusion_amount`, `diffusion_blur`, `diffusion_color`, `diffusion_position`, `diffusion_range`. Disable with `diffusion_amount` 0.
- Filters: flat color filter via `filter_color` + `filter_opacity`; graduated ramp via `grad` + `gradient_opacity`, `gradient_angle` (90 = top->bottom), `gradient_position`, `gradient_width`.
- Sharpen: `sharpen_amount`, `sharpen_radius` (1..8 px), `sharpen_threshold`. Black and white: `black_and_white` (Enable). Color correct: `hue`, `saturation`, `brightness`, `contrast`, `gamma`, `temperature` (positive = cooler), `cyan_magenta` (positive = magenta), `cc_red`/`cc_green`/`cc_blue`.
- Views: `view` = Output | Diffusion Matte | Grad (views are not masked or scaled by Amount). Presets cover portrait, cinema, fade, golden, noir, tropical and cross-process use.
- Clean-room approximation: nine profile look tables, 5-tap diffusion, 4-neighbor sharpen, YIQ hue rotation and Normal-mix filter/gradient layers. Fuel: 3 passes + shader; sharpen taps only when enabled. `gpu_rendering` is compatibility-only.
