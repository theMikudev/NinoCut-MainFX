---
name: mainfx-sapphire-sapphire-kaleidooct
description: mainfx-sapphire-sapphire-kaleidooct usage notes for the NinoCut MainFX suite.
---

# KaleidoOct

Use com.themikudev.mainfx.sapphire_kaleidooct to reflect a source into nested octagons built from 16 mirrored right-triangle wedges. Clean-room remake of the documented Boris FX Sapphire 2027 KaleidoOct (com.themikudev.mainfx.sapphire_kaleidooct, Kaleidoscopes category). Output is premultiplied RGBA8, same dimensions.

## Key controls

- Transform: center (vec2 normalized offset from frame center in frame-width units, default [0,0]); z_dist (default 2, 0.001..64; larger = zoom out); rotate (mirrors only, clockwise degrees, default 0).
- Inside: inside_shift (vec2 frame-width units, positive moves image right/down, default [0,0]); inside_z_dist (default 1; larger = source zoomed out inside the mirrors); inside_rotate (clockwise degrees, default 0).
- Kaleido: kaleido_amount (default 1; 0 = original source, 1 = full mapping; values above 1 saturate); wrap_x and wrap_y (No, Tile, Reflect; defaults Reflect); filter (parity toggle, no-op: sampling is always nearest); opacity (All Opaque, Normal, As Premult; default Normal).
- Mask: pass --effect-input matte=mask.png AND set use_mask true (omitted optional inputs sample as zero). mask_use Luma/Alpha, blur_mask (default 0.05; single tap or fixed 5-tap cross), invert_mask. For this lattice effect the matte cross-fades original and mapped channels; white uses the result.

## Presets

- `default_octagon` (documented defaults), `nested_octagons` (larger inner shell, Rotate 11.25), `mandala_rings` (Z Dist 3, Rotate 22.5, Tile wrap), `offset_crystal` (Center/Inside Shift/Inside Rotate), `turquoise_morph` (Kaleido Amount 0.5), `black_tiles` (No/No wrap).

## Approximations and fuel

- Single-shader, single nearest source sample per pixel (input_* filter 0, one spatial tap); no passes or buffers. The documented Filter toggle is accepted but ignored.
- Early-out when kaleido_amount is 0 or active matte weight is 0: mapping and source sampling are skipped.
- Optional matte adds at most 5 nearest spatial matte taps (center plus +/-sigma cross) when use_mask is on; this is an approximation of Gaussian Blur Mask.
- Normal and As Premult coincide on premultiplied RGBA8; All Opaque forces alpha 1.
- Geometry is a clean-room reconstruction (mirror fold and tile scale are not documented by Sapphire); Crop, Mocha tracking/masks, motion blur, OCIO and preset UI are not implemented.
- Tip: At Z Dist 1 the inner octagon fills the frame height; increase Z Dist to 2-4 for denser nested octagonal rings.
- Tip: Rotate 22.5 aligns a right-triangle wedge with the horizontal axis; Rotate 11.25 offsets the octagon halves for a less symmetrical pattern.
