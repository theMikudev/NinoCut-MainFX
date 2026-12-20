---
name: mainfx-sapphire-mathops
description: mainfx-sapphire-mathops usage notes for the NinoCut MainFX suite.
---

# MathOps

Use `com.themikudev.mainfx.sapphire_mathops` to combine Source A (implicit source) with an optional Source B clip using mathematical operations, optional mask gating and pre/post grading (clean-room Sapphire MathOps remake).

- **Inputs:** source = Source A. Optional `source_b` (Source B clip; omitted reads as transparent black/zeros). Optional `mask` = matte (white = effect result, black = original Source clip; Luma or Alpha via `mask_use`, 5-tap Gaussian blur via `blur_mask` * min(width,height) px, flip with `invert_mask`). Without `mask` the effect applies to the whole frame. Pass `--effect-input source_b=b.png` and/or `mask=m.png`.
- **Operation** (`operation`): Add (default), Subtract, Multiply, Divide, Screen, Average, Overlay, Minimum, Maximum, Difference, Xor, Xor Bits, And Bits, Or Bits, Mod, Round, Bounce. Operates per RGB channel on 0..1 working values (straight in Normal, stored in All Opaque / As Premult). Divide/Mod/Round/Bounce return 0 when B <= 1e-6. Xor = A+B-2AB; Xor/And/Or Bits quantize to 8-bit and run LSB-first.
- **Swap Inputs** (`swap_inputs`): exchanges Source A and Source B; A* parameters then apply to the original Source B and B* parameters to source.
- **Tone order:** each layer Saturation (around Rec.709 luma) -> Lights (scale) -> Darks (`c + darks*max(1-c,0)`), clamped 0..1; same order for `a_*`, `b_*` and `dest_*` (Result). Caps: lights 0..8, darks -8..8, saturation 0..8.
- **Opacity** (`opacity`): Normal (default; unpremultiply A/B, result alpha = A alpha, output premultiplied), All Opaque (alpha ignored, output alpha 1), As Premult (stored RGB already premultiplied, result keeps A alpha).
- **Presets:** `add_default`, `subtract_b`, `multiply_intersect`, `screen_union`, `difference_mix`, `divide_unpremult`, `xor_bits_dither`, `bounce_bands`, `swapped_mod`, `masked_lighten` (needs mask). Example: `--effect-plugin com.themikudev.mainfx.sapphire_mathops --effect-preset multiply_intersect --effect-input source_b=b.png`.
- **Limits / clean-room notes:** RGBA8 premultiplied output, same dimensions. 2 mask blur passes (5 taps each; skipped with no mask input, single read when blur_mask rounds to ~0) + shader = 3 passes. Sapphire internals are undocumented: Overlay treats A as source over backdrop B, Xor is continuous A+B-2AB, Bounce is a triangle wave of period 2B, mask auto-enables when the `mask` input is passed, alpha handling and tone order are NinoCut clean-room choices. Mocha/host preset UI are not included.
