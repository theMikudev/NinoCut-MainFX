---
name: mainfx-sapphire-zapto
description: mainfx-sapphire-zapto usage notes for the NinoCut MainFX suite.
---

# ZapTo

Use `com.themikudev.mainfx.sapphire_zapto` for forked lightning bolts running from a Start point to object edges in ToObject, composited over the background (main source).

- Inputs (both optional): `--effect-input to_object=<image>` (edges attract the lightning; falls back to source edges) and `--effect-input mask=<image>` (white = edges used, gray = scaled down, black = not used; `invert_matte`, `matte_use` Luma/Alpha, `blur_matte` 0.05).
- Targets: `start` vec2 [0,0] (offset from frame center in 0.5*min(W,H) units), `surface_points` 1..24 (10; cap), `bolts` 1..8 (1; trunks = min(P*B, 24)), `max_dist` 0..20 (2; radius = v*0.5*min(W,H) px), `threshold` 0..4 (0.5), `blur_toobj` 0..4 (0.0224), `toobj_use` Luma|Alpha, `show` Result|Edges.
- Bolts: `bolt_width` 0..1 (0.07), `vary_width` 0..1, `end_pointiness` 0..1 (0.25; taper near the target), `wiggle_start`, `wiggle_speed`, `jitter_frames` (0 = same layout each frame), `rand_seed` 0.123, `wrinkle_amp` (1; 0 = straight), `branchiness` 0..20 (fork probability B/(B+2), max 1 fork per trunk), `branch_angle` 0..180 (65), `branch_length` 0..3 (0.5).
- Light/output: `glow_bright` (2), `glow_color` #8080ff, `glow_width` 0.224, `glow_width_red` 0.5 / `glow_width_grn` 1 / `glow_width_blue` 1.5, `zap_bright` (1), `zap_color` #ffffff, `start_offset` 0..1, `length` 0..1, `bg_brightness`, `combine` Screen|Add|Zap Only, `affect_alpha` (1), `atmosphere_amp/freq/detail/seed/speed`, `opacity` All Opaque|Normal|As Premult.
- Presets: default_result, twin_bolts, corner_strike, thick_blue_glow, partial_strike, short_range, dusty_atmosphere, zap_only_alpha, gentle_straight_glow.
- Limits: targets searched on 5 discrete radii per ray (24 rays max) in a pass that runs only at pixel (0,0); bounded 140-segment table; per-pixel scan has a radius reject; clean-room approximations documented in README.
