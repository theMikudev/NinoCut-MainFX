---
name: mainfx-blend
description: mainfx-blend usage notes for the NinoCut MainFX suite.
---

# Blend

Use `com.themikudev.mainfx.blend` (AE Blend) to blend the source layer with a second control image. The control layer is the required image input `blend_with`: pass `--effect-input blend_with=layer.png` (same dimensions as the source; inputs are sampled 1:1, never resized).

- `mode` (animatable, default Crossfade): Color Only, Tint Only, Darken Only, Lighten Only, Crossfade.
- `blend_with_original` 0..100% (default 0): effect strength; 100% = original unchanged. In Crossfade mode it is the crossfade position (0% = control layer, 50% = even crossfade, 100% = original).
- `if_layer_sizes_differ`: Center / Stretch To Fit, AE parity only; both sample blend_with 1:1 at native pixel size (no input-dimension query in DSL v3).
- Formulas: Color Only = SetLum(control, Lum(source)) weighted by control alpha on straight RGB (Lum = 0.3R+0.59G+0.11B, W3C ClipColor); Tint Only same but only where source is already colored (max-min > 0.0001); Darken Only = mix(s, min(s,t), ca); Lighten Only = mix(s, max(s,t), ca); Crossfade = premultiplied mix(src, ctrl, 1 - BWO/100).
- The four non-crossfade modes preserve source alpha; crossfade mixes alpha too.
- Presets: crossfade_50, crossfade_full, color_only, tint_only, darken_only, lighten_only, color_half.
- Animate `blend_with_original` 0..100 with ease keyframes for an animated crossfade or fading colorize.
