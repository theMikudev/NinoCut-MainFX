---
name: mainfx-sapphire-zapfrom
description: mainfx-sapphire-zapfrom usage notes for the NinoCut MainFX suite.
---

# ZapFrom

Use `com.themikudev.mainfx.sapphire_zapfrom` for lightning bolts emitted outward from object edges over the background (main source).

- Inputs (both optional): `--effect-input from_object=<image>` (edges of this clip emit bolts; falls back to source edges) and `--effect-input matte=<image>` (white = full length, gray = shorter, black = none; `invert_matte`, `matte_use` Luma/Alpha, `blur_matte`).
- Edge extraction: `fromobj_use` Luma|Alpha, `threshold` 0..4 (0.5), `blur_fromobj` 0..4 (0.088; radius = v*0.25*min(W,H) px). `show` = "Edges" outputs the edge image instead of the lightning.
- Bolts: `surface_bolts` 1..28 (25; clean-room cap), `max_length` 0..4 (0.2; length = v*0.5*min(W,H) px), `vary_length` 0..1, `vary_spacing` 0..2, `bolt_width` 0..1 (0.07), `vary_width` 0..1, `end_pointiness` 0..1 (1 = pointed).
- Motion/shape: `wiggle_start`, `wiggle_speed`, `jitter_frames` (0 = same layout each frame), `rand_seed` (0.123), `wrinkle_amp` (1; 0 = straight), `curve_amp` (0.5), `branchiness` 0..10 (fork probability B/(B+1), max 1 fork), `branch_angle` 0..180 (65), `branch_length` 0..3 (0.5).
- Light/output: `glow_bright` (2), `glow_color` #8080ff, `glow_width` 0.224, `glow_width_red` 0.5 / `glow_width_grn` 1 / `glow_width_blue` 1.5, `zap_bright` (1), `zap_color` #ffffff, `start_offset` 0..1, `length` 0..1, `bg_brightness`, `combine` Screen|Add|Zap Only, `affect_alpha` (1), `atmosphere_amp/freq/detail/seed/speed`, `opacity` All Opaque|Normal|As Premult.
- Presets: default_result, dense_storm, short_sparks, thick_blue_bolts, partial_strike, dusty_atmosphere, zap_only_alpha, alpha_edges_pointed, gentle_glow.
- Limits: bounded 140-segment table; geometry is built once per frame at pixel (0,0); per-pixel scan has a radius reject; edge/glow/atmosphere are clean-room approximations (see README).
