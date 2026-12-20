---
name: mainfx-universe-heatwave
description: mainfx-universe-heatwave usage notes for the NinoCut MainFX suite.
---

# Heatwave

Clean-room remake of Universe — Heatwave (catalog `fx-rg-universe-heatwave`, Distortions). Use `com.themikudev.mainfx.universe_heatwave` for self-animating heat-haze shimmer, desert/road mirage distortion, underwater wobble and localized refraction with optional blur.

## Key parameters
- Distortion: `wave_type` Default|Billowed|Ridged, `heat_intensity` 0..100 (10 subtle, 100 jiggling water), `flow_direction` degrees (90 = up), `flow_speed` 0..10, `blur_amount` 0..100.
- Distortion Settings: `heat_size` 1..500, `heat_detail_amount` 0..100, `heat_detail_scale` 0..400.
- Heat Blur Settings: `blur_size` 1..200 px, `blur_feather` 0..100, `blur_detail_amount`, `blur_detail_scale`, `blur_quality` 1..16 taps.
- Mask Options: `shape` Ellipse|Rectangle|Layer (Layer uses optional `mask` input), `invert`, `point_a`, `point_b`, `radius`, `feather_size` -1..1 (positive = larger mask, negative = smaller), `mask_channel` Alpha|Luminance, `mask_scale`, `mask_position`.
- Output: `output` Final Image|Distortion|Blur|Mask|Mask Overlay, `heat_bias` 0..100 (higher = subtler).

## Presets
`default`, `subtle_haze`, `strong_water`, `billowed_heat`, `ridged_ripple`, `wide_soft_blur`, `isolated_ellipse`, `inverse_edges`, `distortion_preview`, `blur_map_only`.

## Notes
- The animation is automatic (no keyframes needed): use `flow_speed` and `flow_direction` to steer it; set `flow_speed` 0 to freeze.
- For realistic haze on people use `heat_intensity` 5-15 with `heat_size` 60-100; for water-like wobble push intensity to 60-100.
- Localize with `shape` Ellipse/Rectangle and `feather_size` 0.1-0.4, or connect `--effect-input mask=<png>` with Shape = Layer.
- Use `output` Distortion / Blur / Mask to inspect each component; switch back to Final Image for delivery.
- Distortion is a single nearest lookup; blur adds disc taps only when Blur Amount > 0 and Blur Quality > 1. Defaults/formulas are clean-room approximations; see README.md.
