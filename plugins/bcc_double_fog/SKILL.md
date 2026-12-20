---
name: mainfx-bcc-double-fog
description: mainfx-bcc-double-fog usage notes for the NinoCut MainFX suite.
---

# BCC+ Double Fog

Use `com.themikudev.mainfx.bcc_double_fog` to give footage a soft hazy mist: radial distance fog from a vanishing point followed by a highlight bloom.

## Key parameters
- `view`: Output (default) or Matte (diagnostic fog distance matte: 0 at the vanishing point, Fog at full distance).
- Fog Group: `fog` 0..100% (default 40), `fog_color` (default #d6e0ea), `vanishing_point` vec2 (default [0.5, 0.5]), `fog_range` 0..100% (default 70; distance to full fog as % of center-to-corner).
- Bloom Group: `bloom` 0..100% (default 35), `bloom_radius` 0..100% (default 30; spacing = value/100 x 0.06 x min(width,height) px, capped 128 px), `bloom_threshold` 0..100% (default 55), `bloom_color` (default #ffffff).
- `mix_with_original` 0..100% (default 0 = full effect); `gpu_rendering` is parity-only.

## Presets
`neutral`, `light_mist`, `classic_double_fog`, `dense_fog`, `distant_vanishing_point`, `warm_sun_haze`, `cool_night_fog`, `subtle_bloom_only`, `off_center_fog`.

## Notes
- Single pass, source-sized RGBA8, alpha preserved; Fog 0 + Bloom 0 or mix 100 early-outs in Output view; bloom taps are skipped when Bloom is 0.
- 5-tap nearest cross bloom, closed-form radial fog; all non-View controls are clean-room (see README.md).
