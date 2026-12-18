---
name: mainfx-cc-warpomatic
description: mainfx-cc-warpomatic usage notes for the NinoCut MainFX suite.
---

# CC WarpoMatic

Use `com.themikudev.mainfx.cc_warpomatic` for reactor-driven warp transitions: pass `--effect-input to=shotB.png` and animate `completion` 0..100. `reactor` selects Brightness, Contrast Differences, Brightness Differences or Local Differences; `smoothness` 0..100 blurs the reactor; `warp_amount` -100..100 sets distortion (negative reverses); `warp_direction` is Joint, Opposing or Twisting; `blend_span` 0..100 sets how long source and to cross-blend around 50% completion (small = sharp then abrupt). Presets: joint_half, opposing_quarter, twisting_half, contrast_snap, negative_warp, full. See README for formulas and approximations.
