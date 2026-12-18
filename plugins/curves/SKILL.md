---
name: mainfx-curves
description: mainfx-curves usage notes for the NinoCut MainFX suite.
---

# Curves

Use `com.themikudev.mainfx.curves` for tone remapping with master and per-channel curves (AE "Curves").

- Four curve params, each 2..16 ([x, y]) pairs with non-decreasing x: `master_curve` (applied to R, G, B first), then `red_curve`, `green_curve`, `blue_curve` (applied to the master output of each channel). Defaults are identity [[0,0],[1,1]].
- Points are interpolated piecewise-linearly; this is a 16-point maximum approximation of AE's 256-point curve editor.
- Presets: `identity`, `s_curve_contrast`, `film_fade`, `crush_blacks`, `warm_highlights`, `teal_orange_split`.
- Example: `--effect-params '{"master_curve":[[0,0],[0.25,0.18],[0.75,0.82],[1,1]]}'`.
- Curve parameters are not animatable/keyframable; alpha is preserved.
