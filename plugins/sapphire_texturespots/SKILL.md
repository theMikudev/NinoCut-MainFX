---
name: mainfx-sapphire_texturespots
description: mainfx-sapphire_texturespots usage notes for the NinoCut MainFX suite.
---

# TextureSpots

Use `com.themikudev.mainfx.sapphire_texturespots` (catalog `fx-sapphire_texturespots`) for a clean-room remake of Boris FX Sapphire 2027 TextureSpots (Procedural Textures, S_TextureSpots).

## Controls

- Defaults: `frequency` 8, `radius` 1, `seed` 0.23, `rand_warp_amp` 0.2, `rand_warp_freq` 1, `shift` [0, 0], `warp_start` [0, 0], `warp_speed` [0.5, 0], `pre_scale_lights` 1, `pre_offset_darks` 0, `brightness1` 1, `color1` [1, 1, 1], `mid_color1_enable` off, `mid_color1` [0.7, 0.7, 0.7], `mid_color2_enable` off, `mid_color2` [0.5, 0.5, 0.5], `mid_color3_enable` off, `mid_color3` [0.2, 0.2, 0.2], `color0` [0, 0, 0], `offset0` 0, `scale_lights` 1, `offset_darks` 0, `hue_shift` 0, `saturation` 1, `invert` off, `bg_brightness` 1, `combine` Texture Only, `input_opacity` Normal, `output_opacity` Copy From Input, `use_mask` off, `mask_use` Luma, `blur_mask` 0.05, `invert_mask` off.
- 33 typed parameters across groups `Spots`, `Warp`, `Transform`, `Pre Tone`, `Colour Ramp`, `Tone`, `Composite`, `Alpha`, `Mask`.
- Optional inputs: `background` (image), `mask` (matte); output `rgba8`, same dimensions, premultiplied.
- Presets: `classic_spots`, `bokeh_dream`, `ink_splatter`, `gold_confetti`, `magenta_halftone`, `frozen_bubbles`.

## Clean-room algorithm

- **Coordinates**: frame-centred units with 1 = smaller frame dimension, shifted by Shift and multiplied by Frequency. The cell grid has one cell per spot.
- **Bubble warp**: when Rand Warp Amp > 0, two independent bounded 3-octave fBm fields (`fbm3`, z advancing slowly with time) are evaluated at `u * RandWarpFreq + WarpStartX + WarpSpeedX*time` and shifted for Y. Their zero-centred values displace the domain by `±RandWarpAmp` spot cells, so spots bubble and wiggle without seams. Amp 0 skips the warp entirely (early-out, no noise cost).
- **Spot field**: the warped domain is searched over the bounded 3x3 neighbouring cells. Each cell holds a hashed jittered centre (±0.36 cell) and a per-cell brightness hash (0.82..1.0). With `rad = 0.45 * Radius` (max 0.9 cell, jitter ±0.36 keeps all contributions inside 3x3), each spot has the smooth radial profile `1 - smoothstep(0.25, 1, dist/rad)`; overlapping spots combine with max. Radius 0 returns early with an empty field.
- **Tone**: the scalar goes through Pre Scale Lights, then Pre Offset Darks weighted by `1 - t`, then the five-stop ramp Color0 (0) -> Mid Color3 (0.25, optional) -> Mid Color2 (0.5, optional) -> Mid Color1 (0.75, optional) -> Color1 (1, × Brightness1); Color0 gets + Offset0. Grade then applies Scale Lights, Offset Darks weighted by `1 - luma`, a Rodrigues hue rotation around the neutral axis, and Saturation around Rec.709 luma. Invert flips the final texture RGB channels (1 - rgb).

## Limits and fuel

- Sapphire's exact spot kernel, warp noise and colour-ramp internals are not publicly specified; this port is a clean-room closed-form approximation driven by the documented controls.
- Clean-room bounds are clamped as declared in the manifest (Frequency 0.01..100, Radius 0..2, Rand Warp Amp 0..8, Rand Warp Freq 0.01..64, Shift/Warp Start ±100, Warp Speed ±64, Pre Offset ±8, colour scale/brightness 0..8, Offset0 ±4, Offset Darks -8..2, Saturation -2..8).
- No sampling loops are used. Only the spot grid search is a bounded 3x3 loop; spot centre hashing uses 3 `hash2` calls per neighbour. Warp noise is skipped when Amp is 0; spot search is skipped when Radius is 0. Optional mask blur uses three fixed 5-tap separable passes. Peak cost is about 6 fBm noise calls + 9 hashed neighbour checks per pixel, constant in resolution and time.

Per-pixel work: 2 × 3-octave fBm (warp) only when Rand Warp Amp > 0, 9 hashed cells only when Radius > 0, 9 max/smoothstep evaluations; deterministic fuel bounded under 1024 units/pixel.

- Clean-room numerical output is not bit-identical to Sapphire; no on-screen widgets or Mocha tracking controls exist in NinoCut. Presets apply named overrides on top of manifest defaults.
