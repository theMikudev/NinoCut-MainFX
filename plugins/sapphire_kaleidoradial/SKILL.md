---
name: mainfx-sapphire-kaleidoradial
description: mainfx-sapphire-kaleidoradial usage notes for the NinoCut MainFX suite.
---

# KaleidoRadial

Use com.themikudev.mainfx.sapphire_kaleidoradial for a conventional multi-mirror radial kaleidoscope: pie-slice source-wedge copies are mirror-reflected around the center. Clean-room remake of Boris FX Sapphire 2027 KaleidoRadial (Kaleidoscopes category). Output is premultiplied RGBA8, same dimensions.

## Key controls

- Transform: center (vec2 normalized offset from frame center in frame-width units, default [0,0]); z_dist (default 1, 0.001..64; larger = zoom out); slices (default 6, clamped 0.01..64; integers give full symmetry, fractional values leave one fractional slice); rotate (whole pattern, clockwise degrees); rotate_kaleido (mirrors only, clockwise degrees).
- Inside: rotate_inside (clockwise degrees, default 0); rotate_inside_speed (default 30 deg/s, added as speed*time); shift_inside (vec2 frame-width units, positive moves image right/down). Set rotate_inside_speed to 0 for static output.
- Kaleido: kaleido_amount (default 1; 0 = original source, 1 = full radial fold, saturates above 1); wrap (No, Tile, Reflect; default Reflect); filter (parity toggle, no-op: sampling is always nearest); opacity (All Opaque, Normal, As Premult; default Normal).
- Mask: pass --effect-input matte=mask.png AND set use_mask true (omitted optional inputs sample as zero). mask_use Luma/Alpha, blur_mask (default 0.05; single tap or fixed 5-tap cross), invert_mask. The matte scales warp amplitude (coordinate interpolation), matching the documented Radial behavior.

## Presets

- default_radial (documented defaults, 30 deg/s inside spin), static_six, twelve_mirrors, triangular_box (3 slices, 60 deg/s), spinning_infinity (24 slices, 90 deg/s), morph_radial (Kaleido Amount 0.5).

## Approximations and fuel

- Single-shader, single nearest source sample per pixel (input_* filter 0, one spatial tap); no passes. Filter is a no-op.
- Early-out when effective warp weight (Kaleido Amount * mask) is 0: no mapping or resampling; original pixel preserved except All Opaque alpha 1. With Wrap No, out-of-bounds coordinates become transparent black without channel reads.
- Optional matte adds at most 5 nearest spatial matte taps (single tap or fixed 5-tap cross approximation of Gaussian Blur Mask) only when use_mask is on.
- Geometry is a clean-room reconstruction: wedge width 2*pi/Slices, alternating mirror parity per wedge, pattern radius mapped directly to source wedge radius after Z Dist, positive rotations clockwise, Tile/Reflect via native sampler wrap.
- Normal and As Premult coincide on premultiplied RGBA8; All Opaque forces alpha 1. Crop, Mocha tracking/masks, motion blur, OCIO and preset UI are not implemented.
- Fuel stays linear in pixel count (one source tap plus a few trig/atan2/floor/mod ops; max 5 matte taps when enabled), HD-viable.
