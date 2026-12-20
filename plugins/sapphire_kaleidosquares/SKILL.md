---
name: mainfx-sapphire-sapphire-kaleidosquares
description: mainfx-sapphire-sapphire-kaleidosquares usage notes for the NinoCut MainFX suite.
---

# KaleidoSquares

Use com.themikudev.mainfx.sapphire_kaleidosquares to reflect a source into an axis-aligned square mirror lattice. Clean-room remake of the documented Boris FX Sapphire 2027 KaleidoSquares (com.themikudev.mainfx.sapphire_kaleidosquares, Kaleidoscopes category). Output is premultiplied RGBA8, same dimensions.

## Key controls

- Transform: center (vec2 normalized offset from frame center in frame-width units, default [0,0]); z_dist (default 2, 0.001..64; larger = zoom out); rotate (mirrors only, clockwise degrees, default 0).
- Inside: inside_shift (vec2 frame-width units, positive moves image right/down, default [0,0]); inside_z_dist (default 1; larger = source zoomed out inside the mirrors); inside_rotate (clockwise degrees, default 0).
- Kaleido: kaleido_amount (default 1; 0 = original source, 1 = full mapping; values above 1 saturate); wrap_x and wrap_y (No, Tile, Reflect; defaults Reflect); filter (parity toggle, no-op: sampling is always nearest); opacity (All Opaque, Normal, As Premult; default Normal).
- Mask: pass --effect-input matte=mask.png AND set use_mask true (omitted optional inputs sample as zero). mask_use Luma/Alpha, blur_mask (default 0.05; single tap or fixed 5-tap cross), invert_mask. For this lattice effect the matte cross-fades original and mapped channels; white uses the result.

## Presets

- `default_squares` (documented defaults), `checker_mirror` (Rotate 45 turns the grid into a diamond checkerboard), `scaled_tiles` (Z Dist 3.2, Tile wrap), `offset_window` (off-center with Inside Shift/Inside Rotate), `half_distort` (Kaleido Amount 0.55), `borderless_blocks` (Z Dist 1.1, Tile/Tile).

## Approximations and fuel

- Single-shader, single nearest source sample per pixel (input_* filter 0, one spatial tap); no passes or buffers. The documented Filter toggle is accepted but ignored.
- Early-out when kaleido_amount is 0 or active matte weight is 0: mapping and source sampling are skipped.
- Optional matte adds at most 5 nearest spatial matte taps (center plus +/-sigma cross) when use_mask is on; this is an approximation of Gaussian Blur Mask.
- Normal and As Premult coincide on premultiplied RGBA8; All Opaque forces alpha 1.
- Geometry is a clean-room reconstruction (mirror fold and tile scale are not documented by Sapphire); Crop, Mocha tracking/masks, motion blur, OCIO and preset UI are not implemented.
- Tip: Squares at Rotate 45 look like a diamond checkerboard; for distinct diamonds with diagonal source cells use sapphire_kaleidodiamonds instead.
- Tip: Combine Center offset with Reflect wrap to slide the mirror origin across the plate without transparent borders.
