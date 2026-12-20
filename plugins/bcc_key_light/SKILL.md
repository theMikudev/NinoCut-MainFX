---
name: mainfx-bcc-key-light
description: BCC+ Key Light (bcc_key_light) usage notes for the NinoCut MainFX suite.
---

# BCC+ Key Light

Use `com.themikudev.mainfx.bcc_key_light` — Relights RGBA8 footage from image luminance. Neighboring source luminances form a pseudo-normal relief; a directional light (Angle) or positional light (Point, optional Invert with radial falloff) computes a delta that darkens unlit sides and brightens lit sides tinted by light_color. Optional matte input limits the relighting. Preserves alpha.

## Quick use

- Presets: `parallel_default`, `warm_side_key`, `upper_left_soft`, `point_spotlight`, `invert_vanishing`, `cool_fill_mix`.
- Params: `light_type`, `strength`, `angle`, `point`, `invert`, `relief`, `falloff`, `light_color`, `mix_with_original`, `gpu_rendering`.
- Input: `matte` (matte, optional).
- Output: `rgba8`, dimensions `same`, premultiplied RGBA; alpha is preserved.

## Notes

- Use for relighting footage from image content: `light_type` = Parallel (directional from `angle`: 0 right, 45 upper right, 90 top, 135 upper left, 180 left) or Point (source at `point` XY frame fractions).
- `strength` (0..4) scales the lighting delta (0 = pass-through); `relief` sets luminance pseudo-normal steepness; `falloff` tightens Point radial falloff; `invert` reverses Point direction and radial envelope (fades into the vanishing point).
- `light_color` tints only positive key illumination; unlit sides still darken. Optional `matte` input (--effect-input matte=<image>) limits relighting to bright matte areas.
- Presets: `parallel_default`, `warm_side_key`, `upper_left_soft`, `point_spotlight`, `invert_vanishing`, `cool_fill_mix`.
- Flat untextured areas only see the subtle Parallel directional gradient (0.22) or Point radial envelope (0.5); edges and texture get the normal-based shading. `mix_with_original` blends back to source; alpha is preserved.
- Clean-room approximation: luminance 4-neighbor pseudo-normal relight, not a vendor algorithm; `gpu_rendering` is compatibility-only.
