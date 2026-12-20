---
name: mainfx-bcc-math-composite
description: mainfx-bcc-math-composite usage notes for the NinoCut MainFX suite.
---

# BCC+ Math Composite

Use `com.themikudev.mainfx.bcc_math_composite` for a clean-room BCC+ Math Composite: merges the source foreground with an optional background layer through one math blend mode. Optional input: `--effect-input background=<image>` (omitted = transparent black). Output rgba8, same dimensions.

## Key parameters
- `view`: Output / Foreground / Background (default Output). Views are blended by Mix with Original.
- `background_source`: Background Input / Transparent Black / Foreground (default Background Input).
- `blend`: Add / Subtract / Multiply / Screen / Difference / Darken / Lighten (default Add). Math is per channel on premultiplied RGBA: `op(background, foreground)`.
- `level` 0..200 (100), `black_clip` 0..100 (0): scale foreground RGB+alpha by `(level/100) * clamp((luma - black_clip/100)/(1 - black_clip/100), 0, 1)`.
- `channel`: RGB / Red / Green / Blue / Alpha / Luma (default RGB). Single channels blend only that channel (others copied from background); Luma blends Rec.709 luminance and shifts background RGB equally by the delta.
- `mix_with_original` 0..100 (0): 0 = composite, 100 = untouched source (early-out).
- `gpu_rendering`: parity no-op.

## Presets
`add_fire`, `screen_soft`, `multiply_shadow`, `subtract_burn`, `difference_match`, `darken_clean`, `lighten_max`, `luma_only_add`, `half_mix`.

## Notes
- One shader pass, no loops, at most 8 channel reads/pixel. Bounded fuel.
- Clean-room approximations: background/channel option lists, exact formulas and all defaults are MainFX choices; Multiply with a transparent foreground yields a transparent/black result. GPU Rendering, Mocha and Pixel Chooser omitted. Details in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_math_composite --effect-preset screen_soft --effect-input background=plate.png`.
