---
name: mainfx-danarchy-light-wrap-fantastic
description: Light Wrap Fantastic (danarchy_light_wrap_fantastic) usage notes for the NinoCut MainFX suite.
---

# Light Wrap Fantastic

Use `com.themikudev.mainfx.danarchy_light_wrap_fantastic` to wrap background or solid-color light around keyed foreground alpha edges so cut-outs sit in their background.

## Quick use

- Presets: `soft_screen`, `warm_window`, `cool_rim_add`, `subtle_overlay`, `color_bleed`, `wrap_only_black`.
- Params: `render_mode` (Composite/Wrap), `wrap_backdrop` (Black/Background Color), `background_color`, `scale_background`, `size` (0..48 px, default 12), `background_blur` (0..32 px, default 0), `brightness` (0..300%, default 100), `blend_mode` (Soft Light, Overlay, Add, Multiply, Screen, Color), `mask_style` (None, Gradient, Layer), `mask_channel` (Luma, Alpha), `gradient_center`, `gradient_width` (1..200%), `gradient_angle` (-180..180°).
- Inputs: optional `background` (background; `--effect-input background=bg.png`) and optional `mask` (matte; `--effect-input mask=matte.png`). Output: `rgba8`, dimensions `same`, premultiplied RGBA.

## Notes

- Edge kernel: with `size >= 0.5`, four nearest alpha probes at `(±size,0)` and `(0,±size)` around each pixel; `weight = source_alpha * (1 - min_probe_alpha) * mask_factor`, clamped 0..1. `size < 0.5` early-outs to source (Composite) or the opaque backdrop (Wrap).
- Wrap color: when no `background` input is connected, `background_color` is used (0 background taps). With a background input, nearest sample a 5-tap cross (center 0.4 + four arms 0.15) at radius `max(size*0.25, background_blur*0.5)`, radius < 0.5 uses the center tap only; unpremultiply the gathered result by its alpha (transparent gathered background falls back to `background_color`). `scale_background` normalized-maps a differently sized background to comp coordinates. `brightness/100` multiplies wrap RGB (clamped 0..1).
- Composite mode: blend wrap color over foreground straight RGB via `blend_mode`: Soft Light `(1-2w)f²+2wf`; Overlay `f<0.5?2fw:1-2(1-f)(1-w)`; Add `f+w`; Multiply `f*w`; Screen `1-(1-f)(1-w)`; Color `ClipColor(w + Lum(f) - Lum(w))`. Then `out_straight = mix(f, blended, weight)`, premultiplied by source alpha; alpha is preserved. Background input is not composited underneath.
- Wrap mode: hides the foreground and outputs an opaque layer: `mix(backdrop, wrap_color, weight)` where backdrop is black (screen-ready `wrap_color*weight`) or `background_color` (selected by `wrap_backdrop`). Blend Mode is ignored in Wrap mode.
- Masking: Gradient computes `p = ((x+0.5)-cx*width)*cos(angle) + ((y+0.5)-cy*height)*sin(angle)`, `span = max(gradient_width/100 * max(width,height) * 0.5, 0.5)`, `mf = 1 - smoothstep(0, span, |p|)`. Layer uses the optional `mask` input: Luma = Rec.709 luma of premultiplied mask RGB, Alpha = mask alpha; if no mask input is connected, mf = 1.
- Clean-room approximation: public manual controls only; no published formulas. Edge probe ring (4 taps), 5-tap nearest background cross, symmetric gradient mask curve, backdrop control, caps/defaults/presets are original. After Effects Path masks are omitted (Mask Style None/Gradient/Layer). Nearest sampling only, no full Gaussian.
- Fuel: per pixel ≤4 edge alpha taps + ≤5 background tap sets (1 when radius < 0.5 or none without background input) + ≤1 Layer mask tap set; early-outs skip background work when size < 0.5, mask factor 0, or edge weight 0. No loops. Deterministic RGBA8, SDK 1.8.0.
