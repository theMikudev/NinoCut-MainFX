---
name: mainfx-bcc-matte-cleanup
description: BCC Matte Cleanup (bcc_matte_cleanup) usage notes for the NinoCut MainFX suite.
---

# BCC Matte Cleanup

Use `com.themikudev.mainfx.bcc_matte_cleanup` - Repairs an imperfect matte (source alpha or optional `matte` input alpha): local Spread/Gain-aware Black/White level remap, bounded Choke (positive expands opaque, negative contracts), post-level Blend blur, Region of Interest gate, Composite/Show Matte views and Mix with Original.

## Quick use

- Presets: `light_cleanup`, `fill_holes`, `shrink_fringe`, `hard_threshold_matte`, `edge_boost`, `soft_feather`, `roi_cleanup_inspect`.
- Params: `output`, `blend`, `choke`, `black`, `white`, `spread`, `gain`, `region_of_interest_top_left`, `region_of_interest_bot_right`, `mix_with_original`.
- Input: `matte` (matte, optional; `--effect-input matte=<image>`). Output: `rgba8`, dimensions `same`, premultiplied RGBA.

## Notes

- `black`/`white` are alpha thresholds in percent (default 0 / 100). `spread` (px) samples 5 nearest matte taps at ±spread for local min/max; `gain` weights local adaptation `w = (gain/100)*clamp(2*(max-min), 0, 1)`, so Black/White heighten on edges as Gain rises and stay global on flat areas. `spread` < 0.5 = global levels only.
- `choke` is signed in pixels (-20..20): positive EXPANDS opaque areas (max), negative CONTRACTS them (min). 3 bilinear taps/axis for |choke| < 2, else 5 taps spaced |choke|/2; < 0.5 skips. Applied after levels, before Blend.
- `blend` (0..20 px) is a post-level separable 3-tap bilinear blur (0.25/0.5/0.25) at step max(0.5, blend*0.5); < 0.25 skips.
- Region of Interest is a hard normalized 0..1 rectangle; outside it the original input matte is kept. `output` = Show Matte writes opaque grayscale (ignores `mix_with_original`); Composite premultiplies source RGB by the matte and mixes toward the original source by `mix_with_original`/100.
- Clean-room approximation: explicit local-min/max level model and compact morphology/blur, not vendor internals; defaults/bounds/presets are clean-room. Fuel: 6 passes + shader, ≤ ~25 taps/px worst case, early-outs skip unused stages.
