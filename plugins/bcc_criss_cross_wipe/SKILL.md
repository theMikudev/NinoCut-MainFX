---
name: mainfx-bcc-criss-cross-wipe
description: mainfx-bcc-criss-cross-wipe usage notes for the NinoCut MainFX suite.
---

# BCC Criss-Cross Wipe

Use `com.themikudev.mainfx.bcc_criss_cross_wipe` for a clean-room BCC cross-hatched grid wipe built from two orthogonal multi-stripe fields. Required input: `--effect-input to=<image>`. Output rgba8, same dimensions.

## Key parameters
- `completion` 0..100 (default 0; 0 = source, 100 = `to`, exact endpoints early-out); `stripe_count` int 1..64 (default 8); `stripe_width` 1..100% (default 50); `stripe_offset` -100..100% (default 0); `manual_separation` 0..99% (default 0); `rotation` -360..360 degrees; `edge_softness` 0..100% (default 8).
- Stripes Groups: `randomize` "Off"|"Position"|"Width"|"Position and Width" (default "Off"), `random_amount` 0..100% (default 25), `seed` int 0..9999, `morph_rate` 0..10 (default 0 = static; stepped random state at `floor(time*rate*4)`).
- Gradient: `gradient_on` (default false), `gradient_amount` 0..100%, `gradient_angle` -360..360 degrees. `mix_with_original` 0..100% (default 0).

## Presets
`grid_half`, `diagonal_weave`, `random_stripes`, `soft_gradient_cross`, `wide_cross`, `full`.

## Notes
- Single pass, no loops; direct arithmetic, optional up to 4 hash2 calls, up to 4 nearest `to` taps only where mask is nonzero. 0/100 completion are raw source/to early-outs.
- Clean-room approximation: each stripe set opens centerline-to-edge in the first half and fills gaps in the second half; the two sets combine by `min` threshold (union). Coherent randomization modes, borders, influence, texture and post/blend controls are omitted or approximated as documented in README.md.
