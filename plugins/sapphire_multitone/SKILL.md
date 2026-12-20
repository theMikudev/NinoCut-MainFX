---
name: mainfx-sapphire-multitone
description: mainfx-sapphire-multitone usage notes for the NinoCut MainFX suite.
---

# MultiTone

Use `com.themikudev.mainfx.sapphire_multitone` (catalog `fx-sapphire-multitone`) for the clean-room Sapphire 2027 MultiTone effect: maps source brightness through up to eight colors (Color0 darkest .. Color7 brightest).

- Defaults: Color7 [1,1,1], Color6 [1,0.87,0.545], Color5 [1,0.71,0.173], Color4 [1,0.463,0], Color3 [0.89,0.25,0], Color2 [0.58,0,0], Color1 [0.3,0,0], Color0 [0,0,0]; Color1..Color6 Enable on; At Bright Color7 1, Color6 0.85, Color5 0.75, Color4 0.6, Color3 0.45, Color2 0.3, Color1 0.15, Color0 0; Softness 1; Mix With Source 0; Mask Use Luma, Blur Mask 0.05, Invert Mask off, NinoCut `use_mask` off.
- Formula: `Y = clamp(Rec.709 luma(S), 0, 1)`; active stops (Color0, Color7 always; Color1..Color6 only when enabled) are sorted ascending by At Bright per pixel; within the bracketing segment, `u = (Y - key_a)/(key_b - key_a)` and `w = ease(u, Softness)` with `ease(u, s) = 0.5 + 0.5*sign(2v-1)*|2v-1|^(1/s)`, `v = smoothstep(0,1,clamp(u,0,1))`. Result = `mix(color_a, color_b, w)`; final straight `mix(S, result, (1 - Mix With Source) * mask)`, re-premultiplied by source alpha.
- Optional mask: pass `--effect-input mask=<image.png>` and set `use_mask: true`. White = mapped result, black = source. Mask Use Luma = Rec.709 luma of stored RGB, Alpha = mask alpha. Blur Mask -> 3x3 bilinear Gaussian grid with sigma px = Blur Mask * 8; Invert Mask flips after blur.
- Caps: At Bright -8..8, Softness 0.001..100, Mix With Source 0..1, Blur Mask 0..4, colors 0..1. Output premultiplied RGBA8, same dimensions. Mocha/host UI/motion blur/OCIO not implemented.
- Presets: `default_fire_ramp`, `sunset_tritone`, `duotone_teal_orange`, `hard_posterize`, `pastel_rainbow`; `masked_luma_ramp` and `masked_alpha_ramp` need `--effect-input mask=...`.
- Clean-room math and approximations are documented in README.md. Single direct shader; no passes; mask taps skipped unless enabled and supplied.
