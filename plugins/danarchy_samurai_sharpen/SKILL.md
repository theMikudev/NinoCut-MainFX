---
name: mainfx-danarchy-samurai-sharpen
description: Samurai Sharpen (danarchy_samurai_sharpen) usage notes for the NinoCut MainFX suite.
---

# Samurai Sharpen

Use `com.themikudev.mainfx.danarchy_samurai_sharpen` for edge-aware sharpening with separate dark/light halo opacity and shadow/highlight protection.

## Quick use

- Presets: `subtle_detail`, `portrait_skin`, `crisp_edges`, `clarity_large`, `halo_guard`, `show_edges`.
- Params: `amount` (0..300%, default 80), `radius` (0.5..4 px, default 1), `edge_mask_strength` (0..20, default 5), `show_sharpening`, `enable_shadow_mask`, `shadow_black_level`, `shadow_black_midpoint`, `shadow_white_midpoint`, `shadow_white_level`, `enable_highlight_mask`, `highlight_black_level`, `highlight_black_midpoint`, `highlight_white_midpoint`, `highlight_white_level`, `show_mask`, `blend_shadow_opacity`, `blend_highlight_opacity` (0..100%, default 100).
- Inputs: optional `mask` (matte; `--effect-input mask=mask.png`) whose Rec.709 luma replaces both built-in curves. Output: `rgba8`, dimensions `same`, premultiplied RGBA.

## Notes

- Kernel: 5 taps total (center + 4 nearest neighbors at `(±radius,0)`, `(0,±radius)` px). Neighbors are unpremultiplied by their own alpha; detail `delta_c = (amount/100) * (center_c - average4_c)`.
- Edge mask: `edge = hypot((luma_right - luma_left)*0.5, (luma_down - luma_up)*0.5)`. Strength <= 0.25 gives `em = 1`; otherwise `thr = strength*0.015`, `em = smoothstep(thr, thr+0.10, edge)`.
- Built-in masks: each enabled mask is `curve(L) = (bm>bl ? smoothstep(bl,bm,L) : step(bl,L)) * (wl>wm ? 1-smoothstep(wm,wl,L) : 1-step(wm,L))`, with Shadow defaults 0.06/0.16/0.80/0.98 and Highlight defaults 0.02/0.20/0.80/0.94; enabled curves multiply into `lm`. If no built-ins are enabled, `lm = 1`. With a connected `mask` input, `lm` = clamp(luma of its premultiplied RGB) and overrides both curves.
- Sharpening: `gain = em * lm`; each channel delta is scaled by `blend_highlight_opacity/100` when positive (bright halo) or `blend_shadow_opacity/100` when negative (dark halo). Output = `clamp(center + delta, 0, 1) * source_alpha`; alpha preserved.
- Views: `show_sharpening` outputs the edge mask as opaque grayscale and wins if both views are on; `show_mask` outputs the combined luminance/layer mask as opaque grayscale. Show Sharpening follows the Sharpen section (mask still gates real sharpening).
- Clean-room approximation: no published formulas. 5-tap nearest cross kernel, radius cap 0.5..4 px (large-radius clarity approximated at 4 px), luma-gradient edge curve, smoothstep inverted-U mask curves, signed-delta halo blend and all defaults/ranges/presets are original. Vendor diagonals/Gaussian blur/radius 15 behavior are not reproduced.
- Fuel: normal path ≤4 nearest neighbor taps + ≤1 mask input tap; no loops. Early-outs: amount 0, alpha 0, or zero mask skip all neighbor taps; Show Mask alone uses 0 extra taps; Show Sharpening uses 4 neighbor taps. Deterministic RGBA8, SDK 1.8.0.
