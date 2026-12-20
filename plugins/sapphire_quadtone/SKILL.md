---
name: mainfx-sapphire-quadtone
description: mainfx-sapphire-quadtone usage notes for the NinoCut MainFX suite.
---

# QuadTone

Use `com.themikudev.mainfx.sapphire_quadtone` (catalog `fx-sapphire-quadtone`) for the clean-room Sapphire 2027 QuadTone effect: maps source brightness through four colors (Color0 darkest .. Color3 brightest).

- Defaults: Color3 [1,1,1], Color2 [0.66,0.66,0.66], Color1 [0.33,0.33,0.33], Color0 [0,0,0]; Softness 1; Softness 23/12/01 = 1; At Bright Color3 1, Color2 0.66, Color1 0.33, Color0 0; Mix With Source 0; Mask Use Luma, Blur Mask 0.05, Invert Mask off, NinoCut `use_mask` off.
- Formula: `Y = clamp(Rec.709 luma(S), 0, 1)`; stops sorted ascending by At Bright per pixel; bracket segment `u = (Y - key_a)/(key_b - key_a)`; effective softness = `max(Softness, 0.001) * scale` with scale = Softness01/12/23 for the original Color0-1/1-2/2-3 pairs (average of the three for non-adjacent pairs); `w = ease(u, s) = 0.5 + 0.5*sign(2v-1)*|2v-1|^(1/s)`, `v = smoothstep(0,1,clamp(u,0,1))`; result = `mix(color_a, color_b, w)`; final straight `mix(S, result, (1 - Mix With Source) * mask)`, re-premultiplied by source alpha.
- Optional mask: pass `--effect-input mask=<image.png>` and set `use_mask: true`. White = mapped result, black = source. Mask Use Luma = Rec.709 luma of stored RGB, Alpha = mask alpha. Blur Mask -> 3x3 bilinear Gaussian grid with sigma px = Blur Mask * 8; Invert Mask flips after blur.
- Caps: At Bright -8..8, Softness and Softness 01/12/23 0.001..100, Mix With Source 0..1, Blur Mask 0..4, colors 0..1. Output premultiplied RGBA8, same dimensions. Mocha/host UI/motion blur/OCIO not implemented.
- Presets: `default_grayscale`, `sepia_quad`, `teal_orange_quad`, `crisp_posterize`, `navy_cream_lift`; `masked_luma_quad` and `masked_alpha_inverted_quad` need `--effect-input mask=...`.
- Clean-room math and approximations are documented in README.md. Single direct shader; no passes; mask taps skipped unless enabled and supplied.
