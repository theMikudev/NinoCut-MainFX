---
name: mainfx-bcc-checker-wipe
description: mainfx-bcc-checker-wipe usage notes for the NinoCut MainFX suite.
---

# BCC Checker Wipe

Use `com.themikudev.mainfx.bcc_checker_wipe` for a clean-room BCC checkerboard wipe. Required input: `--effect-input to=<image>`. Output rgba8, same dimensions.

## Key parameters
- `completion` 0..100 (default 0; 0 = source, 100 = `to`, exact endpoints early-out); `tiles` int 2..64 (default 8, cells along the longer frame side); `center` vec2 [0.5,0.5]; `rotation` -360..360 degrees (default 0).
- `softness` 0..100% (default 15; threshold half-width `softness/100*0.25`); `stagger` 0..100% (default 25; 100 reveals whole alternating cells first for a pure midpoint checkerboard).
- Gradient: `gradient_on` (default false), `gradient_amount` 0..100%, `gradient_angle` -360..360 degrees. `mix_with_original` 0..100% (default 0).

## Presets
`classic_checker`, `half_staggered`, `soft_diag`, `fine_checker`, `quarter_center`, `full`.

## Notes
- Single pass, no loops/noise; up to 4 nearest `to` taps only where the mask is nonzero. 0/100 completion are raw source/to early-outs.
- Clean-room approximation: even cells open center-out (`th=(1-stagger)*d`), odd cells open border-in (`th=stagger+(1-stagger)*(1-d)`); Tiles/Center/Rotation/Softness/Stagger and secondary border/influence/texture groups are simplified or omitted as documented in README.md.
