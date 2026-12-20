# BCC+ Composite

NinoCut MainFX effect `com.themikudev.mainfx.bcc_composite` (clean-room remake of **Boris FX Continuum 2027 -> BCC Key and Blend -> BCC+ Composite**). Implemented only from the public research notes in `research/parts/third_continuum.md` (function, controls table and modes). No vendor source code, binaries, presets or internal formulas were used; all formulas below are explicit NinoCut clean-room choices.

## Function (documented)

BCC+ Composite places a foreground over a background through a matte and can add drop shadows. Color Correct, Crop, Blur, Grain, Transform, Grow/Shrink/Blur matte tools, edge blending (color correction, blur, opacity on foreground edges), drop shadow and edge matte views are documented. The vendor page lists 105 controls in 9 groups with no formulas, defaults, ranges or mode lists. This plugin implements a deterministic subset described below.

## Clean-room model

### Inputs
- Implicit `source` = foreground (RGBA8 premultiplied). Straight RGB is recovered by dividing by source alpha (0 when alpha = 0).
- `background` (role background, optional, RGBA8 premultiplied): composited behind the foreground and shadow. When missing, the background is transparent black (premultiplied 0).
- `matte` (role matte, optional, RGBA8 premultiplied): used only when `matte_input = Matte Input`; sampled nearest at source pixel coordinates `(x, y)` and read through `matte_use` (Alpha/Red/Green/Blue raw channel, or Rec.709 Luminance of the raw RGB). Missing matte falls back to source alpha.

### Matte pipeline (passes `cx_matte` -> `cx_matte_blur` -> shrink/grow in shader)
1. Base matte `m0` = source alpha, or selected matte-input channel.
2. Invert: `m = invert_matte ? 1 - m0 : m0`.
3. Clips: `bl = black_clip/100`, `wh = white_clip/100`, `m = clamp((m - bl) / max(1e-4, 1 - bl - wh), 0, 1)`.
4. Matte Blur (`matte_blur` px): 5-tap cross blur, radius `r = max(1, matte_blur)`, weights centre 0.4 and four axial neighbours 0.15 (skipped entirely when 0).
5. Shrink/Grow (`shrink_grow` px, -10..10): 5-tap cross max filter (grow, positive) or min filter (shrink, negative) at radius `max(1, |value|)`, linearly mixed with strength `min(1, |value|)`. Final matte = `m_f`.

### Foreground Color Correct Group (straight RGB)
Hue (YIQ rotation: Y/I/Q -> rotate I,Q by hue radians -> RGB), then Saturation `c = lum + (c - lum) * (1 + sat/100)` with Rec.709 luma, then Brightness/Contrast `(c + brightness/200 - 0.5) * (1 + contrast/100) + 0.5`, then additive shifts: red `+temperature/1000 + cyan_magenta/1000 + red/200`, green `-cyan_magenta/1000 + green/200`, blue `-temperature/1000 + blue/200`; finally Gamma `pow(clamp(c), 1 / max(0.05, 1 + gamma/100))` (positive gamma lightens). All inputs clamped 0..1.

### Edge Group
- Edge matte `e`: 0 when `edge_size <= 0`; otherwise radius `r = max(1, edge_size)`, effective alpha `A = m_f * source_alpha`, and `e = clamp(max(A at centre and 4 axial taps) - min(the same 5 taps), 0, 1)` (band around alpha transitions).
- Inside the edge band only (skipped when `e <= 0.0001`): optional 5-tap cross blur of straight source color (radius `max(1, edge_blur)`, weighted straight-color average with accumulated alpha; skipped when 0), then edge color correct using edge_hue, edge_saturation, edge_brightness, edge_contrast, edge_gamma (same formulas as foreground). The graded/blurred edge color is mixed with the graded foreground by `e`.
- Edge Opacity `eo = edge_opacity/100`: edge alpha = `source_alpha * (1 - e * eo)` (foreground fades back to the background only in the edge matte).

### Drop Shadow Group
When `shadow_enable`: effective-alpha matte sampled shifted by `-shadow_offset` (so the shadow is displaced by `shadow_offset` pixels from the foreground); optional 5-tap cross blur at radius `max(1, shadow_blur)` (skipped when 0); `shadow_alpha = clamp(m,0,1) * shadow_opacity/100`. Shadow color (straight) over background: `h = shadow_color * shadow_alpha + bg_pm * (1 - shadow_alpha)`, `a_h = shadow_alpha + bg_a * (1 - shadow_alpha)`.

### Composite
`fg_alpha = m_f * source_alpha * (1 - e * eo) * opacity/100`. Premultiplied source-over over the shadowed background:
`rgb = fg_graded_or_edge * fg_alpha + h * (1 - fg_alpha)`, `a = fg_alpha + a_h * (1 - fg_alpha)`. Output clamped RGBA8 (premultiplied encoding).

### Views
- `Output`: final composite.
- `Matte`: `m_f` as opaque grayscale (no edge/shadow/composite work).
- `Edge Matte`: `e` as opaque grayscale.

## Documented controls not implemented (clean-room subset)
Mix Layer Geometrics (scale, position, tumble, spin, rotate, crop, blend, 3D filter modes), overall Blur group, Crop, Corner Pin (3D), Grain group, drop-shadow Transform group, edge Temperature/Cyan-Magenta/Red/Green/Blue/Blur X/Blur Y specifics, Preserve Alpha, PixelChooser/Mocha/Compare Mode and GPU Rendering selection. Edge group uses a single edge_blur radius instead of separate Blur X/Y.

## Defaults, presets, fuel
All defaults/ranges are NinoCut choices (vendor docs state none). Presets: `clean_comp`, `soft_matte_feather`, `drop_shadow`, `edge_warm_blend`, `edge_cool_fade`, `warm_grade`, `matte_view`, `edge_matte_view`, `inverted_soft_matte`.

Fuel: 2 full passes (base matte, matte blur) + shader. Per pixel: 1 matte pass tap, 1 or 5 blur-pass taps, plus only when enabled: 4 taps for shrink/grow, 4 taps for edge matte, 5 scene taps for edge blur, 5 taps for shadow. Early-outs skip Matte/Edge Matte views, edge processing when edge matte is 0, blur when 0 and shadow when disabled. Output RGBA8, same dimensions.
