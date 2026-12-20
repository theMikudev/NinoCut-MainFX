# GradientMulti

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_gradientmulti` (vendor Boris FX Sapphire 2027, category Gradients, Grid & Shape, plug-in identifier `S_GradientMulti`). Clean-room remake implemented only from public documentation and paraphrased research notes (`research/parts/third_sapphire.md`, Boris FX Sapphire AE documentation for GradientMulti). No Boris FX source code, binaries, presets or assets were copied or used.

## Behavior

Creates a smooth multi-color gradient across the frame using up to six control points and can optionally combine it with a background clip (the current layer). Documented controls: Softness, Softness Falloff, per point 1..6 Enable / Color / Point / Softness / Size, Combine (Grad Only, Mult, Add, Screen, Difference, Overlay), Bg Brightness, Input Opacity, Output Opacity, Mask Use, Blur Mask, Invert Mask.

## Clean-room math and approximations

The official documentation lists the controls, defaults and modes but not the multi-point color-field formula. The following math is exact for this plugin and chosen clean-room:

1. **Coordinates**: centered normalized layer coordinates `nx = ((x+0.5)/width - 0.5)*2`, `ny = ((y+0.5)/height - 0.5)*2` (center 0,0; edges -1/+1; x right, y down), matching the documented default point positions near ±0.972/±0.72 and the NinoCut Gradient family.
2. **Point weights**: for each enabled point i, `d_i = hypot(nx - point_i.x, ny - point_i.y)`, `radius_i = softness * softness_i * size_i`, `t_i = min(d_i / max(radius_i, 1e-4), 1000)`, `w_i = 1 / ((1 + t_i^2)^2 * (1 + 2 * softness_falloff * d_i))`. Weights are normalized: `gradient = sum(w_i * color_i) / sum(w_i)`; with no enabled point the gradient is black. Small global Softness (or small per-point Softness/Size) makes each point dominate only near itself (sharp, more defined regions); larger Softness blends colors smoothly. Softness Falloff steepens the decay with distance for more defined regions near the frame edges (per-point `d_i` is the clean-room proxy for "distance from the control points").
3. **Background combine** (`combine`): background = straight source color under Input Opacity Normal (unpremultiplied), channel values under As Premult, and channel values with alpha 1 under All Opaque; scaled by `bg_brightness` and clamped. Grad Only returns the gradient; Mult = bg*grad; Add = bg+grad; Screen = bg+grad-bg*grad; Difference = |bg-grad|; Overlay = bg<0.5 ? 2*bg*grad : 1-2*(1-bg)*(1-grad). Result is clamped to 0..1.
4. **Mask** (when `use_mask` is on): coverage = Luma (Rec.709 of straight RGB) or Alpha from the optional `mask` input, pre-blurred by a separable 5-tap Gaussian with sigma `blur_mask` px (only when sigma > 0.0501; otherwise copied 1:1), optionally inverted; result = `mix(straight source color, combined result, coverage)`.
5. **Output opacity**: Copy From Input uses the layer alpha as resolved by Input Opacity; All Opaque outputs alpha 1. RGB is multiplied by that alpha for premultiplied RGBA8 output.

## Parameters

See `marketplace.json` for types, defaults, bounds, labels, groups and descriptions. Groups: Gradient (`softness`, `softness_falloff`), Point 1..Point 6 (`pointN_enable`, `colorN`, `pointN`, `softnessN`, `sizeN`), Combine (`combine`, `bg_brightness`), Output (`input_opacity`, `output_opacity`), Mask (`mask_use`, `blur_mask`, `invert_mask`, `use_mask`).

## Inputs and output

- Optional `mask` (role matte) via `--effect-input mask=<png>`, evaluated only when `use_mask` is on.
- Output: single `rgba8`, dimensions `same`, premultiplied RGBA.

## Presets

`documented_defaults`, `soft_pastel_blend`, `sharp_color_regions`, `six_point_rainbow`, `sunset_screen`, `multiply_gels`, `overlay_duotone`, `masked_color_field`.

## Performance and fuel

Two rgba32f mask-prefilter passes (each 5 bilinear taps only when `use_mask` is on and `blur_mask > 0.0501`, otherwise one tap) plus a single shader pass that evaluates at most six points with one `sqrt` and a handful of divides each. No noise, no loops over points beyond unrolled branches, no state. Built with SDK 1.8.0; not render-verified in this authoring pass.
