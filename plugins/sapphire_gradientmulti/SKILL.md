---
name: mainfx-sapphire-gradientmulti
description: mainfx-sapphire-gradientmulti usage notes for the NinoCut MainFX suite.
---

# GradientMulti

Use `com.themikudev.mainfx.sapphire_gradientmulti` (Sapphire 2027 GradientMulti, clean-room remake) to render a smooth multi-color field from up to six control points across the frame, optionally combined with the background layer.

- Field: `softness` (0.01..8, default 1) controls overall blend width (low = sharp color regions, high = smooth); `softness_falloff` (0..4, default 0) sharpens regions away from points.
- Points 1..6: `pointN_enable` (1-3 on by default, 4-6 off), `colorN` (defaults #ff0000, #00ff00, #0000ff, #ffffff, #ffff00, #00ffff), `pointN` (vec2 in centered normalized coords, center 0,0, edges ±1, x right, y down; defaults [-0.972,-0.719], [-0.972,0.701], [0.972,0.701], [0.972,-0.719], [-0.167,0], [0.167,0]), `softnessN` (0.1..8, default 1) and `sizeN` (0.1..8, default 1). Weight_i = 1 / ((1 + (d_i/(softness*softnessN*sizeN))^2)^2 * (1 + 2*softness_falloff*d_i)); colors are weight-normalized; zero enabled points give black.
- Combine: `combine` Grad Only (default) / Mult / Add / Screen / Difference / Overlay with background = current layer, brightened by `bg_brightness` (0..10, default 1) and interpreted per `input_opacity` (All Opaque / Normal default / As Premult).
- Output: `output_opacity` Copy From Input (default) or All Opaque; premultiplied RGBA8, same dimensions.
- Mask: enable `use_mask` and pass `--effect-input mask=<png>`; white = gradient result, black = source clip; `mask_use` Luma (default) or Alpha, `blur_mask` (0..100 px sigma, default 0.05), `invert_mask` (default false).
- Presets: `documented_defaults`, `soft_pastel_blend`, `sharp_color_regions`, `six_point_rainbow`, `sunset_screen`, `multiply_gels`, `overlay_duotone`, `masked_color_field` (needs mask input).
- Animate `softness`, `softness_falloff`, point positions, colors, per-point softness/size and `bg_brightness` with keyframes. Clean-room approximation: inverse-quartic distance weights instead of Sapphire's undocumented point blending; single shader pass, cheap.
