---
name: mainfx-bcc-non-additive-mix
description: mainfx-bcc-non-additive-mix usage notes for the NinoCut MainFX suite.
---

# BCC+ Non-Additive Mix

Use `com.themikudev.mainfx.bcc_non_additive_mix` for a clean-room BCC+ Non-Additive Mix: combines foreground (source) and background by relative luminance and a Mix percentage without summing the layers. Optional input: `--effect-input background=<image>` (omitted = transparent black). Output rgba8, same dimensions.

## Key parameters
- `view`: Output / Foreground / Background (default Output). Views are blended by Mix with Original.
- `background_source`: Background Input / Transparent Black / Foreground (default Background Input).
- `mix` 0..100 (50): mix level of the foreground. 0 = background only, 100 = foreground only. In between: `d = Lf/(Lf+Lb+1e-6)`, `w = t*(d+0.25) / (t*(d+0.25) + (1-t)*(1-d+0.25))`, `out = mix(background, foreground, w)` on premultiplied RGBA. Equal luminance gives a linear crossfade; the brighter layer takes over earlier, the darker later; never additive.
- `black_clip` 0..100 (0): luma-based foreground clip `clamp((luma - bc)/(1 - bc), 0, 1)`.
- `mix_with_original` 0..100 (0): 0 = mix result, 100 = untouched source (early-out).
- `gpu_rendering`: parity no-op.

## Presets
`smoke_fire_50`, `fire_dominant`, `plate_favor`, `full_lighten`, `clean_black_clip`, `half_original`.

## Notes
- One shader pass, no loops, at most 8 channel reads/pixel. Bounded fuel.
- Clean-room approximations: background option list, luminance-priority weight (0.25 softening constant) and defaults are MainFX choices; official formulas/defaults are unpublished. GPU Rendering and host controls omitted. Details in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_non_additive_mix --effect-preset smoke_fire_50 --effect-input background=plate.png`.
