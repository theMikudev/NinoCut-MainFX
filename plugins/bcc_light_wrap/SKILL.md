---
name: mainfx-bcc-light-wrap
description: BCC+ Light Wrap (bcc_light_wrap) usage notes for the NinoCut MainFX suite.
---

# BCC+ Light Wrap

Use `com.themikudev.mainfx.bcc_light_wrap` - Reflects background or solid Wrap Color light around foreground edges. An 8-probe alpha ring at `width` px builds an inward edge band, `softness` blurs it (5-tap cross), `lightness` darkens/lifts the wrap color, and `blend_mode` composites the border onto the foreground. Views: Output, Wrap Only, Wrap on Black, Edge Map.

## Quick use

- Presets: `studio_soft`, `strong_wrap`, `warm_solid`, `cool_rim_add`, `subtle_lighten`, `edge_map_debug`, `wrap_only_preview`.
- Params: `view`, `wrap_source`, `wrap_color`, `width`, `softness`, `lightness`, `blend_mode`, `mix_with_original`, `gpu_rendering`.
- Inputs: `background` (background, optional; `--effect-input background=<image>`), `matte` (matte, optional; overrides source alpha for edge detection only). Output: `rgba8`, dimensions `same`, premultiplied RGBA.

## Notes

- Edge band: foreground alpha = `matte` input alpha if supplied else source alpha. With `width` w >= 0.5 px, probe 8 nearest alpha neighbors at (±w,0), (0,±w), (±w/sqrt2, ±w/sqrt2); raw weight = alpha * (1 - min probe alpha). `width` < 0.5 or alpha 0 gives no wrap. Deeper than `width` inside an opaque foreground there is no wrap.
- `softness` >= 0.5 blurs the band with a 5-tap bilinear cross (0.4 center + 0.15 per arm) at radius Softness*0.5 px; below 0.5 it is skipped. `view` = Edge Map shows the resulting weight as opaque grayscale.
- Wrap color: `wrap_source` = Solid Color uses `wrap_color`; Background Layer samples the `background` input RGB unpremultiplied (fallback `wrap_color` when no background input is connected). `lightness` negative multiplies by 1 + L (darker), positive lifts toward white by (1 - c)*L (lighter).
- `blend_mode` blends wrap color over foreground straight RGB: Screen, Add, Lighten, Overlay (foreground base), Soft Light (wrap as blend). Output = mix(fg, blended, weight) premultiplied by source alpha, mixed with original by `mix_with_original` (Output only), then composited over `background` if connected (else transparency). Wrap Only = wrap light layer `wrap_color*weight` over background/transparency; Wrap on Black = that layer over opaque black; Edge Map = weight grayscale.
- Clean-room approximation: alpha-ring edge band + compact cross blur; vendor internals are undocumented. `background`/`matte` inputs, blend option list, caps (width/softness 0..50 px) and defaults/presets are clean-room. `gpu_rendering` is compatibility-only. Fuel: 2 passes + shader, ≤ 8 edge probes + 5 blur taps + ≤ 8 shader taps per pixel, with early-outs for width 0/alpha 0/softness 0.
