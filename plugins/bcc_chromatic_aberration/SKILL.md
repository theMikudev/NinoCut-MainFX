---
name: mainfx-bcc-chromatic-aberration
description: mainfx-bcc-chromatic-aberration usage notes for the NinoCut MainFX suite.
---

# BCC+ Chromatic Aberration

Use `com.themikudev.mainfx.bcc_chromatic_aberration` to create or cancel colour fringing by sampling R, G and B with independent radial inverse maps (nearest, up to three taps per pixel). It is a clean-room BCC+ Chromatic Aberration (BCC Lens) effect; identity settings leave the source untouched with zero taps.

## Key parameters
- `red_cyan`, `green_magenta`, `blue_yellow` -100..100% (default 0): per-pair distortion. Positive pushes that pair's primary channel corners outward. Effective channel strength `k = (pair - 0.5*(other pairs)) * 0.004`; setting all three equal gives no net split.
- `anamorphic_squeeze` -100..100% (default 0): weights the radial metric x by `1 + 0.35*s`, y by `1 - 0.35*s` for elliptical/anamorphic fields; does nothing without pair strength.
- `curvature_x`, `curvature_y` -100..100% (default 0): shared odd-quadratic axis bends `k*u*|u|` (`k = value*0.004`).
- `center` vec2 [0.5,0.5]: optical centre in normalized coordinates.
- `preserve_alpha` bool (default true): keep source alpha; when false alpha follows the green tap.
- `mix_with_original` 0..100% (default 100): blend processed with source.
- `gpu_rendering` is a documented no-op for NinoCut WASM.

## Presets
`subtle_fringes`, `red_blue_split`, `green_magenta_pop`, `anamorphic_squeeze_fix`, `vintage_curved_corners`, `correct_lateral_ca`, `wide_corner_fringe`.

## Notes
- Single pass, no loops/passes/extra inputs. Channel coordinates are clamped to the frame and sampled nearest (filter 0, wrap 0).
- Clean-room approximation: single-term reciprocal radial law clamped at 0.2, shared odd-quadratic curvature, no per-group distortion tabs. Ranges/defaults/presets are clean-room starting points, not vendor values.
- Output is source-sized RGBA8 premultiplied; alpha is untouched unless `preserve_alpha` is false.
