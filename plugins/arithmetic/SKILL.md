---
name: mainfx-arithmetic
description: mainfx-arithmetic usage notes for the NinoCut MainFX suite.
---

# Arithmetic

Use `com.themikudev.mainfx.arithmetic` (AE Arithmetic) for per-pixel RGB channel math and logic. Alpha is unchanged; values are stored premultiplied RGB.

- `operator`: And, Or, Xor (8-bit bitwise), Add, Subtract, Multiply, Difference, Max, Min, Block Above, Block Below, Slice, Screen. Default Add.
- `red_value`, `green_value`, `blue_value`: 0..1 per-channel operand (default 0). `clip_result_values`: default true clamps to 0..1; false wraps out-of-range results modulo 1.
- Formulas: Add v+p, Subtract v-p, Multiply v*p, Difference |v-p|, Max/Min, Screen 1-(1-v)(1-p), Block Above (v>p?0:v), Block Below (v<p?0:v), Slice (v>p?1:0), And/Or/Xor bitwise on round(v*255) and round(p*255).
- Presets: add_quarter, multiply_half, screen_boost, difference_05, max_values, block_above_075, slice_mid, and_half.
- Example: `--effect-preset multiply_half` or `--effect-params '{"operator":"Add","red_value":0.2}'`. Default parameters are an identity.
